# Linux Troubleshooting Reference Guide — Ubuntu Focus

Prepared for Associate Linux Support Engineer interview prep. Emphasis on the two skills the Canonical posting names explicitly: collecting logs and stack traces, and fine-tuning by editing configuration files.

---

## 1. The Core Method (works for everything)

1. **Define the actual symptom** — "server is slow" is not a symptom; "sshd connections hang for 30s then fail" is. Get the exact command, expected vs. actual result.
2. **Check what changed** — recent updates (`/var/log/apt/history.log`), config edits, new hardware, disk growth/shrink. Most breakage follows a change.
3. **Reproduce reliably** — intermittent bugs need logging and patience; if you can't reproduce, watch the logs in real time while the reporter acts.
4. **One change at a time** — never bundle fixes. If you change three things and it works, you've learned nothing and possibly introduced new problems.
5. **Check logs BEFORE theorizing** — the machine usually tells you the answer. Resist guessing.
6. **Escape hatches before risky changes** — open a second SSH session, test config before restart, keep a live console (physical/iLO/IPMI/cloud serial) for boot and network changes.
7. **Fix, verify, then document** — verify with the *original reporter*, not just your own test. Then write the knowledge-base article while it's fresh. This loop is literally Canonical's job description.
8. **Know your baseline** — normal CPU, memory, load, disk latency, log noise levels. You can't spot "abnormal" without knowing normal.

---

## 2. Collecting Logs (the posting's first phrase)

### systemd journal — your primary tool on modern Ubuntu

```bash
journalctl                          # full journal, all boots, paginated
journalctl -b                       # current boot only
journalctl -b -1                    # PREVIOUS boot — critical for reboots/crashes
journalctl -p err -b                # errors and worse, this boot
journalctl -u nginx.service         # one unit's logs, all history
journalctl -u ssh -f                # follow live (tail -f equivalent)
journalctl --since "2026-12-27 09:00" --until "2026-12-27 11:00"
journalctl _PID=1234                # all output from one process
journalctl --disk-usage             # journal size on disk
```

Key concept to be able to explain: **persistent vs. volatile journal**. Older Ubuntu defaulted to storing the journal in `/run` (RAM) so logs vanished on reboot. Check `/etc/systemd/journald.conf` — `Storage=persistent` (or `/var/log/journal` existing) keeps boots. When `-b -1` shows nothing, this is why — a great interview talking point.

### Classic text logs — still everywhere

| File | What lives there |
|---|---|
| `/var/log/syslog` | General system messages |
| `/var/log/kern.log` | Kernel messages |
| `/var/log/auth.log` | SSH logins, sudo, auth failures |
| `/var/log/apt/history.log` | Which packages changed, and when — your "what changed" log |
| `/var/log/dpkg.log` | Fine-grained package actions |
| `/var/log/dmesg` | Early-boot kernel ring buffer snapshot |
| `/var/log/cups/`, `/var/log/nginx/`, etc. | Application-specific logs |

`dmesg -T` renders timestamps human-readable; `dmesg -w` follows live — indispensable for plugging in hardware or diagnosing kernel noise in real time.

### Gathering a support bundle (be ready to describe your process)

- `ubuntu-bug <package>` / Apport collects crash data into `/var/crash/`.
- `sos report` (from the `sos` package) produces a comprehensive diagnostic archive — widely used in enterprise support, worth knowing by name.
- Manual bundle: relevant `journalctl` excerpt + versions (`lsb_release -a`, `uname -a`, package versions with `dpkg -l | grep ...`) + repro steps + exact error text. **Ask users to paste command output verbatim, never screenshots of text** — and never retype their error from memory.

### The kernel side

- `dmesg` — I/O errors, USB enumeration, OOM kills, segfaults.
- `journalctl -k -b -1` — kernel messages from the boot that died.
- Kernel oops/panic: stack trace appears in dmesg/journal; on systems with `kdump-tools` configured, a full vmcore lands in `/var/crash/` for post-mortem analysis with `crash`.

---

## 3. Stack Traces and Crash Analysis (the posting's scarier phrase)

Decompose it into three situations:

### Userspace segfault
1. Find the event: `journalctl _COMM=<prog> -p err` or grep dmesg for `segfault`.
2. Dmesg's segfault line gives the faulting library and offset — the first clue is often "which .so".
3. With `systemd-coredump` installed, cores are captured (respecting `/proc/sys/kernel/core_pattern` and limits) and inspectable via `coredumpctl list` / `coredumpctl gdb <pid>` — run `bt` (backtrace) in gdb, ideally with debug symbols (`apt install <pkg>-dbgsym` from ddebs.ubuntu.com).
4. If the app is still failing live: `strace -f -p <pid>` (syscalls) or `ltrace` (library calls) shows exactly where it's stuck. `strace -f -e trace=openat <cmd>` instantly reveals "which file is it failing to find".

### Process hangs (no crash)
- `strace -p <pid>` shows the syscall it's blocked in — a process waiting on `futex` vs. `read` vs. `poll` points to very different causes.
- `gdb -p <pid>` + `thread apply all bt` — which threads are alive, which are deadlocked.
- `cat /proc/<pid>/stack` for kernel-side blocking, `/proc/<pid>/status` and `/proc/<pid>/fd` for state and open files.

### Kernel panics / boot failures
- Panic message in journal of the surviving boot, or on console.
- Decode an oops address: the `Modules linked in` section plus `addr2line -e <vmlinux-with-debug-syms> <address>` maps an address to a source line.
- Be honest in interviews about depth: "I can capture, correlate and escalate a stack trace with symbols; I wouldn't claim kernel-bisecting experience yet" beats pretending — Canonical expects juniors to know how to *collect* and *route* traces, not to write drivers.

---

## 4. Fine-Tuning via Configuration Files (the posting's second phrase)

This is where support engineers earn their keep. Habits that separate professionals:

### Validate before you restart — never before you check
Every major daemon ships a config checker:

```bash
nginx -t                    # or: nginx -t -c /path/to/conf
apache2ctl configtest
sshd -t                     # /usr/sbin/sshd -t — catches typos BEFORE you lose SSH
named-checkconf             # BIND
smbd --testparm             # hmm — actually: testparm for Samba
dpkg-vendor --is ubuntu ... # niche, ignore
visudo -c                   # syntax-check ALL sudoers files
```

Explain why this matters: `nginx -t && systemctl reload nginx` chained with `&&` means a broken config never takes down a running service. A restart on a bad config *does* take the old healthy instance down with it. Reload where supported; restart only when necessary.

### Always leave yourself a way back
- Keep the original: `sudo cp file file.bak.$(date +%F)` before editing.
- Version-control `/etc` with **etckeeper** (Git-backed) — instant answers to "what changed on this box last week".
- For remote SSH changes: keep your session open, open a *second* terminal, test the new login **before** closing the first. Changing sshd's port or auth config on a box you're SSH'd into is the classic career lesson.

### Ubuntu-specific config landscape (know what owns what)
- **Netplan** (`/etc/netplan/*.yaml`) — canonical network config; `netplan try` applies with automatic rollback if you lose connectivity. A superb safety feature — mention it by name.
- **systemd-resolved** (`/etc/systemd/resolved.conf`, stub resolver at 127.0.0.53) — the usual suspect in "DNS stopped working"; check with `resolvectl status`, `resolvectl query example.com`.
- **UFW** (`ufw status verbose`) frontend over nftables.
- Overrides beat edits: drop-in files (e.g. `/etc/systemd/system/foo.service.d/override.conf`, created via `systemctl edit foo`) survive package upgrades, whereas hand-edited unit files get clobbered. Same principle for sysctl in `/etc/sysctl.d/`.
- `update-alternatives`, `dpkg-divert`, conffile prompts during `apt` upgrades — know that `.dpkg-dist`/`.dpkg-old` files mean a config conflict happened during an upgrade.

### Performance fine-tuning vocabulary
- Sysctl knobs: `vm.swappiness`, `net.core.somaxconn`, `net.ipv4.tcp_max_syn_backlog`, file-descriptor limits (`nofile` in systemd `LimitNOFILE=` / `/etc/security/limits.conf`).
- The honest position for an associate role: know *what these do* and where they're set, admit you haven't tuned them at fleet scale, and show you'd measure before and after (`vmstat`, `iostat -x`, `sar`, `pidstat`) rather than cargo-cult values from a blog.

---

## 5. Layer-by-Layer Fault Isolation

Work top-down or bottom-up, but isolate. For "can't reach the server":

1. `ping <host>` → ICMP reachable? `mtr <host>` → where do hops die? (MTU issues show as pings fine, big packets dropped: `ping -M do -s 1472 <host>`.)
2. Port open? `ss -tlnp | grep 22` on the server; `nc -zv <host> 22` from the client.
3. Service actually running? `systemctl status ssh`.
4. Firewall? `sudo ufw status`, `sudo nft list ruleset`.
5. Name resolution? `resolvectl query <host>` — IP vs. DNS failure are different bug classes.
6. Still nothing → console access, `journalctl -u ssh -f` while connecting.

### The everyday command toolkit (be fluent, fast)

- **Processes/resources**: `top`/`htop`, `ps auxf`, `free -h`, `vmstat 1`, `iostat -xz 1`, `uptime` (load average vs. core count).
- **Memory pressure**: OOM killer leaves fingerprints — `journalctl -k | grep -i "out of memory"` or `dmesg | grep -i oom`. The tell: process "just disappeared" with no log of its own.
- **Disk**: `df -h` AND `df -i` (inode exhaustion looks identical to disk-full and defeats the naive fix), `du -xh --max-depth=1 /`, `smartctl -a /dev/sda`.
- **Network**: `ip a`, `ip r`, `ip link` (check for `LOWER_UP`), `ss -tunlp`, `ethtool eth0`, `tcpdump -ni <iface> host <ip> and port 22`.
- **Users/pems**: `getent passwd <user>`, `id`, `namei -l /path` (walks permission bits per directory component — solves "permission denied but ls says fine"), `ls -la`, ACLs with `getfacl`.
- **Services**: `systemctl status/list-units --failed`, `systemd-analyze blame` (slow boots), `systemd-analyze critical-chain <unit>`.
- **Deep dives**: `strace`, `lsof` (who has the file/port open — un-deleted-but-open files explain "I deleted the log but disk didn't shrink"), `find /proc/*/fd -lname '(deleted)'`.

---

## 6. Package & Update Troubleshooting

- `/var/log/apt/history.log` answers "what changed" in half of update-related tickets.
- Broken half-installs: `sudo apt -f install`, `sudo dpkg --configure -a`.
- Find what holds a package: `apt-mark showhold`.
- Bad PPAs / pinning conflicts: `apt policy <pkg>` shows candidate vs. installed and which repo wins.
- Unattended-upgrades: check `/var/log/unattended-upgrades/` before blaming the admin.

---

## 7. Recovery Situations (expect at least one question)

- **Boot fails**: GRUB `e`-edit to add `systemd.unit=rescue.target` (or `emergency.target`); from there, remount rw (`mount -o remount,rw /`), inspect, fix, reboot.
- **Root password / locked out**: cloud-init metadata or console access depending on environment — describe the escalation path, not a magic trick.
- **Full disk on `/`**: don't rm blindly in `/var/log` — stop the writer first (e.g. `systemctl stop rsyslog` or journal vacuum `journalctl --vacuum-size=100M`), free space, then investigate the growth (`du`).
- **fsck**: `systemd-fsck` runs at boot; force with `touch /forcefsck`-era methods are dated — on systemd systems use `fsck.mode=force` on the kernel cmdline or `fsck -y /dev/sdXN` from rescue media for ext4.

---

## 8. Interview Positioning

Say these things explicitly when given a troubleshooting scenario:

1. "First I'd establish exactly what the user ran and the exact output" — everyone loves verbatim evidence over hearsay.
2. "Then I'd check logs before theorizing" — then name the exact journalctl command you'd run for their scenario.
3. "Before restarting a service I validate the config, and before changing SSH/network config I keep a fallback session."
4. "After verifying the fix with the reporter, I'd write the KB article" — mirrors their posting nearly word for word.

And the honest-gap line if pushed beyond your depth: "I'd collect the trace, correlate the versions and timeline, attempt the standard fixes, and time-box before escalating with a complete evidence package — senior engineers shouldn't get a 'it's broken' ticket from me, they should get a case file."

That sentence — escalate with a *case file*, not a shrug — is the actual job.

---

## 9. Practice Plan (weekend-sized)

1. Spin up an Ubuntu VM (or WSL2/multipass container host) and deliberately break things: set `Storage=auto` with no `/var/log/journal` and observe logs vanish; break a netplan yaml and recover with `netplan try`; typo an sshd_config, run `sshd -t`, feel the save.
2. Force each failure class once: fill a disk, exhaust inodes in a loopback image, trigger an OOM (small vm.swappiness stress or `stress-ng`), segfault a tiny C or Python program and walk it through coredumpctl/gdb.
3. For each: narrate the log command you'd run first. Speed of *first command* is what interviewers grade.
4. Write one KB article from your practice — submit-ready proof of the habit they hire for.
