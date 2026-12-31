# Stack Trace Practice Exercises

Sixteen exercises in five progressive tiers, each with full solutions at the end.
All logs and code are synthetic practice material, invented for training — none are from real incidents.

**How to use them:** attempt each exercise in writing before checking the solution. The skill being trained is not knowing commands — it's the *order* you reach for them and what you conclude from limited evidence.

---

## Tier 1 — Reading traces (warm-up)

### Exercise 1 — Read a Python traceback

A teammate sends you this output and says "the backup tool is broken, I think it's the NAS again."

```
Traceback (most recent call last):
  File "backup.py", line 88, in <module>
    run_backup(cfg)
  File "backup.py", line 54, in run_backup
    manifest = build_manifest(src)
  File "backup.py", line 23, in build_manifest
    size = os.path.getsize(entry)
  File "/usr/lib/python3.10/genericpath.py", line 50, in getsize
    return os.stat(filename).st_size
FileNotFoundError: [Errno 2] No such file or directory: '/mnt/nas/old_project'
```

1. Which direction is this trace printed (innermost frame first or last)?
2. What is the exception and what does it actually mean operationally?
3. Which frame is Python's standard library, not the team's code?
4. The teammate blames the NAS. Given only this trace, is that confirmed, plausible, or unsupported? What single follow-up would you run to discriminate between the two most likely causes?

### Exercise 2 — Vocabulary match

Match each term to its definition:

1. frame  
2. IP (instruction pointer)  
3. SP (stack pointer)  
4. symbolication  
5. `#0` in a gdb backtrace  
6. core dump  

Definitions:

a. The machine address of the instruction currently executing — the exact point of a fault.  
b. Converting raw memory addresses back into function names and source lines, using debug symbols matched to the exact binary build.  
c. One function's entry on the call stack: its locals, arguments, and return address.  
d. A file capturing a process's full memory state at the moment of death, so it can be examined post-mortem in a debugger.  
e. The innermost frame — the function where execution stopped or crashed.  
f. Register pointing at the current position in the stack — near the top of the address space on x86-64 Linux.

---

## Tier 2 — Interpreting evidence

### Exercise 3 — Decode the segfault line

Reference table (x86-64 page-fault error code, 3 bits):

- bit 0 = 0: page not present · bit 0 = 1: protection violation  
- bit 1 = 0: read · bit 1 = 1: write  
- bit 2 = 0: kernel mode · bit 2 = 1: user mode  

Decode each line: what did the process attempt, and what is your leading hypothesis for each?

```
A) app[3312]: segfault at 0            ip 000055ad3c71e4a1 sp 00007ffc29fbc0a0 error 4 in app[55ad3c710000+12000]
B) app[4488]: segfault at 7f1c2a0ff000 ip 000055ad3c72000f sp 00007ffc29fbba10 error 6 in app[55ad3c710000+12000]
C) app[5201]: segfault at 32           ip 000055ad3c7213c0 sp 00007ffc29fbbef0 error 4 in app[55ad3c710000+12000]
```

Bonus: what does address `32` in line C suggest about the code shape, given that a C struct's fields sit at fixed offsets?

### Exercise 4 — Find the real bug (Python)

Code:

```python
def average_readings(readings):        # line 10
    total = 0
    for r in readings:
        total += r.value
    return total / len(readings)       # line 14

def load_day(sensor_log):              # line 17
    rows = parse(sensor_log)
    return average_readings(rows)      # line 19

result = load_day(open("day.log"))     # line 22  (main)
```

Traceback:

```
Traceback (most recent call last):
  File "sensor_report.py", line 22, in <module>
    result = load_day(open("day.log"))
  File "sensor_report.py", line 19, in load_day
    return average_readings(rows)
  File "sensor_report.py", line 14, in average_readings
    return total / len(readings)
ZeroDivisionError: division by zero
```

1. Which line actually raised, and which line "caused" it?
2. The crash frame is innocent in a sense — explain why.
3. `parse()` returned an empty list silently. Name two distinct hypotheses for why, and one log line or command you'd check for each.

### Exercise 5 — Trace the pointer (C)

Code:

```c
struct record { char name[32]; int rank; };        /* name at offset 0, rank at offset 32 */

void print_rank(struct record *r) {                /* http.c line 88 */
    printf("%s: %d\n", r->name, r->rank);
}

void handle_record(long id) {                      /* http.c line 151 */
    struct record *r = db_lookup(id);              /* documented: returns NULL if id unknown */
    print_rank(r);
}
```

Log excerpt:

```
srv1 kernel: apiserver[8814]: segfault at 0 ip 0000560f1a2b0d44 sp 00007ffd41c2b040 error 4 in apiserver[560f1a2a0000+15000]
```

Backtrace from the core:

```
(gdb) bt
#0  0x0000560f1a2b0d44 in print_rank (r=0x0) at http.c:88
#1  0x0000560f1a2b1100 in handle_record (id=7734) at http.c:152
#2  0x0000560f1a2b1400 in main () at apiserver.c:210
```

1. Which access faulted, and which field was being read?
2. Why is the faulting address `0` and not `32`?
3. Which function should have guarded against this, and what's the one-line fix?
4. The error code is `4`. Confirm the reading of that code matches your answer to #1.

---

## Tier 3 — Workflow under pressure

### Exercise 6 — Symbolication drill

Your `gdb` session on a core dump shows:

```
(gdb) bt
#0  0x000055ad3c71e4a1 in ?? ()
#1  0x000055ad3c720010 in ?? ()
#2  0x000055ad3c71f2a0 in ?? ()
```

You have the core file, and `/usr/bin/webmetrics` is installed on the machine from Ubuntu's repository.

1. What do the `??` frames most likely mean (two common causes)?
2. Write the ordered checklist you'd follow to get real names, including how to make sure you symbolicate against the *right* build.
3. Why is symbolicating against a *different build of the same version number* dangerous — what specifically goes wrong?

### Exercise 7 — Order the response

Put these actions into the order you'd actually perform them, and justify the placement of at least two pairs:

1. Restart the service to "clear" the problem  
2. Capture `journalctl -u webmetrics --since yesterday`  
3. Snapshot installed package versions (`dpkg -l`)  
4. Open and keep a second SSH session before touching sshd config  
5. Reproduce the failure in a way you can repeat on demand  
6. Check `/var/log/apt/history.log` for what changed this week  
7. Form one hypothesis and change exactly one thing  
8. Write the knowledge-base article after verification  

### Exercise 8 — Spot the deadlock

Two threads from `thread apply all bt` (addresses shortened for readability):

```
Thread 2 (LWP 4312 "webmetrics:work"):
#0  pthread_mutex_lock (mutex=0x5569f2c04040) at pthread_mutex_lock.c:67
#1  cache_put (key=..., val=..., cache_lock=0x5569f2c04040) at cache.c:201
#2  worker_loop (arg=0x5569f2c031a0) at worker.c:88

Thread 5 (LWP 4319 "webmetrics:work"):
#0  pthread_mutex_lock (mutex=0x5569f2c04120) at pthread_mutex_lock.c:67
#1  db_fetch (query=..., db_lock=0x5569f2c04120) at db.c:77
#2  cache_put (key=..., val=..., cache_lock=0x5569f2c04040) at cache.c:214
```

Reading hint: a thread blocked *inside* `pthread_mutex_lock` is waiting for a lock someone else holds. Whatever function it is currently executing (frame #1) took its own lock *before* making the call in frame #2.

1. Which two mutexes are involved, by address?
2. Explain the cycle: which lock does each thread hold, and which is it waiting for?
3. What is the general name for this bug class, and what is the standard fix?
4. Why would a trace of Thread 2 *alone* have been insufficient?

---

## Tier 4 — Synthesis (interview-grade)

### Exercise 9 — Build the case file

From `journalctl -u webmetrics` on a production box:

```
Dec 29 09:14:02 srv1 systemd[1]: webmetrics.service: Main process exited, code=dumped, status=11/SEGV
Dec 29 09:14:02 srv1 systemd[1]: webmetrics.service: Failed with result 'core-dump'.
Dec 29 09:14:03 srv1 systemd[1]: webmetrics.service: Scheduled restart job, restart counter is at 14.
Dec 29 09:14:12 srv1 kernel: webmetrics[3312]: segfault at 0 ip 000055ad3c71e4a1 sp 00007ffc29fbc0a0 error 4 in webmetrics[55ad3c710000+12000]
Dec 29 09:14:12 srv1 systemd-coredump[3319]: Process 3312 (webmetrics) of user 999 dumped core.
```

1. What does `status=11` mean, and what does restart counter 14 tell you about the failure mode?
2. List exactly what you'd collect before touching anything, in capture order.
3. Write your ranked hypotheses (at least two) with the evidence for and against each.
4. Draft the escalation note (5–8 lines) you'd hand a senior engineer. It must contain: what happens, evidence gathered, hypotheses, what you ruled out, and the one thing you'd try next.

### Exercise 10 — Classify the failure (challenge)

Three anonymous incidents. Classify each as: **NULL/invalid pointer dereference**, **stack exhaustion**, or **OOM kill** — and name the discriminating evidence and your immediate next step for each.

```
A) kernel: Out of memory: Killed process 4311 (reportgen) total-vm:8123404kB, anon-rss:7811200kB
   systemd[1]: reportgen.service: Main process exited, code=killed, status=9/KILL

B) kernel: reportgen[4401]: segfault at 7ffd2e3a1000 ip 0000559f1c30e200 sp 00007ffd2e3a1008 error 6
   gdb core: bt shows ~40,000 frames of parse_json_value nested inside itself

C) kernel: reportgen[4510]: segfault at 0 ip 0000559f1c301d44 sp 00007ffd2e3b1f40 error 4
```

Note one of these produces *no stack trace at all* in the traditional sense — say which, and why that matters for what you collect.

---

## Tier 5 — Geography drills

Every drill in this tier gives you one or more kernel segfault lines, sometimes backed by a memory-map excerpt or a gdb observation. Your job is not to name the bug — it's to place the fault in the address space, keep only the hypotheses that survive the geometry, and name the next probe.

### The Geography Method (five steps)

1. **Fix your anchors.** From the log line alone you have exactly two trustworthy anchors: the binary's `[base+size]` and the stack pointer. Everything else — "55xx means heap," "7fxx means libraries" — is a *prior*, not evidence. Use those shapes to generate hypotheses; use the anchors to confirm or kill them.
2. **Place the faulting address.** Measure its distance and direction from each anchor: inside the binary's own range? within a page of SP? in the mmap wilderness between them? Also note the address *shape*: page-aligned (a mapping boundary), tiny (NULL + small offset), or mid-range with struct-like offsets.
3. **Cross-check against the error code.** The bits say read/write and mapped/protected. Any story that contradicts a bit is dead, no matter how plausible it sounds.
4. **Get ground-truth maps.** Live process: `cat /proc/<pid>/maps` or `pmap -x <pid>`. After death: load the core in gdb and run `info proc mappings`; `eu-unstrip -n --core=core` lists which files the process had mapped; `readelf -lW <binary>` shows the binary's own segment permissions. Maps convert "unknown address" into "named region with permissions."
5. **Rank hypotheses by base rate, then discriminate.** One probe per hypothesis. Discard freely — geography's whole value is that it kills wrong stories cheaply.

### The x86-64 Linux address map (typical, randomized by ASLR)

| Region | Typical neighborhood | Direction | Notes |
|---|---|---|---|
| NULL guard hole | `0x0` – `0xFFFF` | — | first page deliberately unmapped; tiny addresses land here |
| PIE binary (text, rodata, data) | `0x55xx…/0x56xx…` | — | this is the `in binary[base+size]` anchor |
| Heap (brk + arenas) | just above the binary's data segment | grows **up** | small and medium mallocs |
| Shared libraries, file `mmap`s, JIT anon mappings | `0x7fxx…` | — | the "wilderness" between heap and stack |
| Stack | `0x7ffx…` (highest user addresses) | grows **down** | SP anchor; guard page sits below the mapped extent |

Caveats worth internalizing: static binaries sit at fixed low addresses; extra threads get their stacks in the mmap region, not at 0x7ff; and ASLR shifts everything per-boot. The anchors from the log line itself always beat the cheat-sheet.

### Probe commands

| Situation | Command |
|---|---|
| Live process, where is this address | `cat /proc/<pid>/maps` · `pmap -x <pid>` |
| From a core, full map | gdb: `info proc mappings` |
| Which file/section owns an address | gdb: `info symbol <addr>` · `eu-unstrip -n --core=core` |
| Binary's own segments and permissions | `readelf -lW <binary>` |
| Inspect bytes at an address | gdb: `x/16xb <addr>` (if gdb says "cannot access memory," that page is unmapped — evidence in itself) |

---

### Exercise 11 — Anchor training

Classify the faulting address region, name the leading hypothesis, and — just as important — name one hypothesis each line *kills*.

```
a) parser[2201]: segfault at 0000000000000028 ip 00005568a2f1b1c0 sp 00007ffd6c3a2e10 error 4 in parser[5568a2f10000+a000]
b) worker[3311]: segfault at 00007f1c9b7ff000 ip 00005568a2f1c44f sp 00007ffd6c3a2e10 error 6 in worker[5568a2f10000+a000]
c) daemon[4410]: segfault at 00005568a2f1a3c0 ip 00005568a2f1a3c0 sp 00007ffd6c3a2e20 error 20 in daemon[5568a2f10000+a000]
```

Note the extended error-code key for line c: bit 4 (= +16) is set when the faulting access was an **instruction fetch**.

### Exercise 12 — Maps-guided decode

`info proc mappings` from the core of `indexer` (thread SP at death: `7ffd91a2bd90`):

```
5568a2f10000-5568a2f19000 r--p  /usr/bin/indexer
5568a2f19000-5568a2f20000 r-xp  /usr/bin/indexer
5568a2f20000-5568a2f24000 r--p  /usr/bin/indexer
5568a2f24000-5568a2f26000 rw-p  /usr/bin/indexer
5568a2f26000-5568a2f5c000 rw-p  [heap]
7f2c1a0fc000-7f2c1a0ff000 r--p  /var/lib/indexer/catalog.idx
7f2c1a100000-7f2c1a2c0000 r-xp  /usr/lib/x86_64-linux-gnu/libc.so.6
7ffd91a0c000-7ffd91a2d000 rw-p  [stack]
```

Kernel line:

```
indexer[812]: segfault at 00007f2c1a0ff010 ip 00005568a2f1b6a0 sp 00007ffd91a2bd90 error 6 in indexer[5568a2f10000+a000]
```

1. Name the region the faulting address belongs to, and what it is *just past*.
2. The mapping it belongs to is read-only. If the program had written *inside* its bounds, what error code would the kernel have reported — and why is the reported code different?
3. Construct the single bug story consistent with address + error code + mapping permissions. What is the smallest correct fix, and what should the code have used instead of writing in place?

### Exercise 13 — Same error code, different bug families

Two different servers, same application build, both crash with error 4. From each server's map snapshot:

Server A: heap is `5568a2f26000-5568a2f5c000`, libc at `7f2c1a100000`.

```
A) app[2210]: segfault at 0000000000000030 ip 00005568a2f1b880 sp 00007ffd6c3a2e40 error 4 in app[5568a2f10000+a000]
B) app[3180]: segfault at 00005568a2f5c000 ip 00005568a2f1b880 sp 00007ffd6c3a2e40 error 4 in app[5568a2f10000+a000]
```

1. Decode both. Same instruction address, same error code — why are these *different* bug families?
2. For each, name the next single probe.
3. Which of the two would you expect to reproduce deterministically, and why does the other one smell like a corruption bug?

### Exercise 14 — Stack or wild write?

Two candidate readings of one incident. The evidence:

```
cli[5150]: segfault at 00007ffc3a7e6fff ip 00005568a2f1c190 sp 00007ffc3a7e7008 error 6 in cli[5568a2f10000+a000]
gdb: bt depth = 8,742 frames, all eval_expr nested inside itself
```

A colleague proposes: "huge single stack frame (a giant `alloca`) jumped clean over the guard page — that's why we should raise the stack limit."

1. Compute the geography: where is the faulting address relative to SP, in pages?
2. Does the evidence support the colleague's theory? What would a jumped-over-guard alloca look like instead (two discriminators)?
3. What actually happened here, and what is the fix class for it?

### Exercise 15 — The blame trap

```
proxy[7121]: segfault at 00005568a2f5c000 ip 00007f2c1a14b0d0 error 4 in libc.so.6[7f2c1a100000+1c0000]
gdb: frame #0: strlen () at ../string/strlen.c
     frame #1: 0x00005568a2f1b930 in log_event (msg=0x5568a2f5bfd0) at proxy.c:301
```

A junior on the team opens a bug against glibc: "strlen crashes, we need a newer libc."

1. Why is the `in` field naming libc here, and what does that field actually track?
2. Where does the faulting *data* address live (use the map facts from Exercise 12's layout — heap ended at `...5c000`)? Construct the bug story.
3. Which two gdb probes confirm it, and what do you say to the junior?

### Exercise 16 — Capstone: the executed page

```
jit-worker[8814]: segfault at 00007f2c1b400000 ip 00007f2c1b400000 error 21
gdb core: info proc mappings → 7f2c1b400000-7f2c1b420000 rw-p (anonymous, no file)
```

Background: this product legitimately contains a JIT engine that generates machine code at runtime.

1. Decode error 21 bit by bit (remember the instruction-fetch bit). What did the CPU attempt?
2. What does `ip == faulting address` tell you about *when* the fault happened?
3. Give two competing stories consistent with the evidence — one benign-engineering, one alarming — and one discriminator probe for each.
4. Write the three-line escalation note.

---

---

# Solutions

### Exercise 1

1. Innermost frame **last** — the `Traceback (most recent call last):` header means the exception line is the bottom; execution flowed top-to-bottom down the frames.
2. `FileNotFoundError` — Python called `os.stat()` on `/mnt/nas/old_project` and the kernel replied ENOENT: that path does not currently exist.
3. The `genericpath.py` frame — that's stdlib's `os.path.getsize` implementation.
4. **Plausible but unconfirmed.** ENOENT has at least two mundane causes that aren't NAS failure: the directory was deleted/renamed, or it's a dangling path (unmounted mount point shows as an empty dir, but a nonexistent entry gives ENOENT; a broken symlink also gives ENOENT). Discriminator: `ls -la /mnt/nas/old_project` and `mount | grep nas` — or simply `ls` the *parent* to see whether the entry vanished vs. the whole mount dropped. Also check whether the manifest build listed the entry moments before (a race: file deleted between listing and stat).

### Exercise 2

1→c, 2→a, 3→f, 4→b, 5→e, 6→d.

### Exercise 3

**A)** error 4 = `100` = user, read, page-not-present; address `0`. User-space code dereferenced a NULL pointer for a read. Leading hypothesis: uninitialized or NULL-returned pointer used without a check.

**B)** error 6 = `110` = user, **write**, page **not present**. Note carefully: bit 0 is 0 here, so the page wasn't mapped at all — this is *not* a protection violation. The faulting address `7f1c2a0ff000` is page-aligned and lies far outside the binary's mapping, so the process wrote to memory where no mapping exists. Leading hypotheses: a write through a wild/bogus pointer — e.g., a buffer overflow walking off the end of a mapped region — or a write into freed-and-unmapped heap. A stack-exhaustion guard hit is also an error-6 pattern (the stack's growth limit was exceeded, so the next page is unmapped), but the SP here (`7ffc29fbba10`) is nowhere near the faulting address, so stack overflow is ruled out for *this* line. Important contrast: writing to a string literal or other read-only data would be error **7** (present-but-protected), not 6.

**C)** error 4 again, but address `32`. That's not NULL — it's NULL **plus 32**: the code read a struct field at offset 32 through a NULL base pointer. In the Exercise 5 struct, offset 32 is exactly `rank`. So the shape is `ptr->rank` with `ptr == NULL` — the pointer was never checked after the lookup that produced it.

### Exercise 4

1. Line 14 raised (`total / len(readings)`); line 19 is the caller that fed it the fatal argument.
2. The crash frame is arithmetic that is *correctly implemented for any non-empty list*. The exception is truthful ("you divided by zero") but the *cause* is upstream: `rows` was empty. The trace locates the wound, not the assailant.
3. Hypotheses: (a) `day.log` was empty or header-only, so `parse` legitimately produced zero rows; (b) `parse` swallowed exceptions row-by-row and returned `[]` on total parse failure — silent degradation. Checks: `wc -l day.log` / inspect first lines for format drift after a producer change; and read `parse()` for `try/except: continue` patterns; add a log line for "parsed 0 rows" as the smallest permanent fix.

### Exercise 5

1. The faulting access is reading a field through `r` in `print_rank` (frame #0, `http.c:88`).
2. `printf`'s first variadic access is `r->name`, and `name` sits at **offset 0** in the struct — reading `((char*)NULL)[0]` faults at address `0` before `rank` (offset 32) is ever touched.
3. `handle_record` — `db_lookup` is *documented* to return NULL for unknown ids and the result is passed unchecked. One-line fix: `if (!r) return;` (or log-and-return-an-error) before `print_rank(r)`.
4. Yes — error `4` = user, read, page-not-present: consistent with dereferencing address 0 in user mode.

### Exercise 6

1. Either (a) debug symbols are simply not installed, or (b) the binary you loaded into gdb does not match the build that produced the core — gdb can't map addresses because the symbol table doesn't correspond.
2. Checklist, in order: (i) identify the exact build that crashed: `file core` or `eu-unstrip -n --core core` prints the GNU build-id; (ii) compare against the installed binary's build-id (`file /usr/bin/webmetrics` shows its build-id too) — mismatch means find the right package version; (iii) confirm the exact package version (`dpkg -l webmetrics`) and pull the matching `*-dbgsym` package from Ubuntu's ddebs archive for *that* version; (iv) `gdb /usr/bin/webmetrics core`, `bt` — frames now resolve; (v) for a specific address, `addr2line -fipe /usr/bin/webmetrics 0x000055ad3c71e4a1`.
3. Same version number, different build (patched downstream, rebuilt from slightly different source, or stripped differently) still shifts code addresses. You get *plausible-looking* function names attached to the wrong lines — confidently wrong output is worse than `??`, because it poisons the whole analysis downstream.

### Exercise 7

Correct order: **2, 6, 3, 5, 7, 8** — and action 1 (restart) and action 4 (second SSH session) are conditional, not sequence steps.

Justifications for the pairs:

- **2 before 6/3:** logs degrade and rotate; capture the timeline first. But before *anything* interpretive: **6 and 3** freeze "what changed" — the environment may keep changing while you investigate.
- **5 before 7:** you must be able to reproduce before you test a hypothesis, otherwise you can't tell your fix worked from the problem being intermittent.
- **Restart (1) last-if-ever:** if the failure leaves forensics (a core, journal state), restarting destroys evidence; restart only to restore service after capture, or when the SLA demands it — and say so in the ticket.
- **4** belongs *only* when the change involves sshd/network config; it's a precondition for that class of change, not a step in every incident.
- **8 last**, and only after verification *with the original reporter* — that's what makes it a knowledge-base article instead of a guess.

### Exercise 8

1. Mutex `0x5569f2c04040` (the cache lock) and mutex `0x5569f2c04120` (the db lock).
2. Thread 2: inside `cache_put` at cache.c:201, waiting to acquire the **cache lock (…040)** — and per the hint, `worker_loop` → its call chain indicates it already holds the **db lock (…120)** from an earlier acquisition. Thread 5: inside `cache_put` at cache.c:214 (so it holds the **cache lock (…040)** around the db call) and is now waiting to acquire the **db lock (…120)** in `db_fetch`. Each holds what the other needs: a cycle — classic **lock-order inversion**.
3. Bug class: deadlock via inconsistent lock acquisition order. Standard fix: impose a global lock ordering (always db → cache, or vice versa) or restructure so no function holds one lock while acquiring the other (e.g., drop the cache lock before the db call, re-validate after).
4. Alone, Thread 2 just looks like "waiting on a busy lock" — routine contention. Deadlocks are only *visible* as a relationship between two or more threads; you need both sides of the cycle to prove nobody will ever proceed.

### Exercise 9

1. `status=11` = killed by **signal 11, SIGSEGV**. Restart counter 14 = systemd has restarted it ~14 times in a burst: this is a **crash loop**, not a one-off — deterministic trigger, likely data- or timing-dependent rather than cosmic-ray-random.
2. Capture order: (i) this journal excerpt (already have it); (ii) `coredumpctl list` → note pid/timestamp; (iii) `coredumpctl info 3312` and the executable + build-id; (iv) `dpkg -l webmetrics` and matching library versions; (v) `/var/log/apt/history.log` — what updated this week; (vi) the service's config (and `git diff`/etckeeper history if tracked); (vii) only then: `coredumpctl gdb` → `bt full` (with dbgsym installed), `thread apply all bt`.
3. Ranked hypotheses — (1) **Recent update introduced or exposed a NULL-deref**: error 4 at address 0, crash loops deterministically; check apt history for a `webmetrics` or library upgrade on/before first crash. Evidence for: segfault-at-0 signature; against: none until you check the timeline. (2) **Config/data-driven NULL**: a config key or a record in processed data is missing, `lookup()` returns NULL, unchecked use. Evidence for: restart counter implies trigger recurs every run; against: need to know when it started relative to config/data changes. (3) Least likely given address 0: memory corruption (usually faults at garbage addresses, not 0).
4. Model escalation note:

> `webmetrics` on srv1 is in a crash loop (14 restarts since ~09:00), SIGSEGV every start; core dumps retained. Segfault at address 0, error 4 (user read of NULL) at ip …e4a1, frames symbolicated with webmetrics-dbgsym 1.4.2-0ubuntu1: crash is in `load_config()` → `get_setting("listen_port")` returning NULL, dereferenced unchecked at config.c:112 (full `bt full` attached). Package updated 1.4.1→1.4.2 on Dec 28 21:14 (apt history attached); no config changes this week; ran fine for 40 days on 1.4.1. Ruled out: disk full, config edits, OOM (no oom-killer entries). Next step: pin back to 1.4.1 and confirm loop stops — regression against 1.4.2, upstreamed with the core + trace.

Check the note contains: phenomenon + frequency, symbolicated trace with file:line, version evidence, ruled-out list, and a single proposed next action. That's the case file.

### Exercise 10

**A) OOM kill.** Discriminators: kernel OOM-killer message with RSS near total-vm, and `status=9/KILL` (SIGKILL — no fault, no segfault, no stack trace). Immediate next steps: memory trend data (`systemd-coredump` won't help; check sar/Grafana graphs), cgroup limit config, and what allocation grew — memory leak vs. legitimate workload growth.

**B) Stack exhaustion.** Discriminators: error 6 (write to an **unmapped** page — the guard zone past the end of the stack: recursion pushed past the growth limit, so the next page simply has no mapping), faulting address ≈ the recorded SP (it died writing just past its own stack), and the smoking gun: ~40,000 nested frames of `parse_json_value` — unbounded recursion on deeply nested input. Next step: find the recursion's termination condition; add a depth cap; confirm against the specific input that triggered it (likely a crafted/hostile or malformed document).

**C) NULL/invalid pointer dereference.** Discriminator: address 0 with error 4. Next step: symbolicate the ip, find the unchecked call, fix the guard — same shape as Exercise 5.

**The no-trace incident is A.** An OOM kill is a *signal*, not a fault: the kernel shoots the process; there is no faulting instruction, hence no segfault record and no core from the fault itself. That matters for collection: you gather *resource telemetry* (memory trends, cgroup limits, sibling logs), not `gdb` output — reaching for a debugger on an OOM kill wastes the window you should spend on graphs.

### Exercise 11

**a)** Address `0x28` = 40: NULL-plus-offset — a read of a field at offset 40 (or 32 + 8) through a NULL base pointer, i.e., an unchecked lookup return once again. Kills: any "heap corruption" story — a real heap address is never 40.

**b)** Address `7f1c9b7ff000` is page-aligned, deep in the `7f` wilderness (mmap/libraries region), and utterly distant from SP at `7ffd…` — the process wrote into a hole between mappings. Leading hypotheses: wild-pointer write, or overflow walking off the end of an mmap'd buffer. Kills: **stack overflow** — with SP eight million miles (well, terabytes) away from the fault, the process wasn't anywhere near its own stack limit when it died.

**c)** Here `ip == faulting address`: the CPU faulted *while fetching the very instruction it was about to execute*, from inside the binary's own range, with error 20 = `10100` = bit 0 (P=0: page not present), bit 2 (user), bit 4 (instruction fetch). That is an execution of code from an address with **no mapping** — the signature of a corrupted function pointer, smashed vtable, or hijacked return address, not a data dereference. Kills: "bad config value caused a NULL deref" — this isn't a data access at all; someone jumped somewhere executable code cannot be. Next probe: symbolicate the *previous* frame (the caller who jumped), and examine what value was loaded into the call target.

### Exercise 12

1. `…ff010` falls in the `7f2c…` band and sits 16 bytes past the end of the `catalog.idx` mapping (`…fc000–…ff000`). It belongs to *nothing* — it's the first hole after a file mapping.
2. Inside the mapping, a write would violate the mapping's `r--p` permissions: page present, protection violation → error **7**. The observed **6** means the write landed *past* the end, on an unmapped page. The pair (address just past end + code 6) is internally consistent and highly informative.
3. The bug story: the program memory-maps `catalog.idx` read-only (correct for reading) but then *writes into it* — a memoization/cache patch-up, most likely. It got away with writes up to the last byte, then walked off the cliff. Smallest fix: stop writing to the mapping (copy what needs mutating into heap memory, or remap `PROT_READ|PROT_WRITE` if the file is genuinely meant to be updated — which then needs the file opened for writing and a strategy for `msync`). The deeper lesson for the fixer: the code confused "mmap as convenient array" with "mmap as writable scratch," and the permissions bits caught it — which is exactly what they're for.

### Exercise 13

1. Same ip means the same instruction faulted in both crashes; same error code means both were user-mode reads of unmapped pages. But the *addresses* live in different regions: **A** at `0x30` is NULL-plus-offset — the unchecked-pointer family. **B** at `5568a2f5c000` is exactly the first byte after the heap's end — a read that marched off the end of the heap mapping, i.e., a buffer overrun reading past the last allocation. Region membership, not the error code, separates the families.
2. **A's** probe: symbolicate the ip (same address as B, so do it once) and inspect the preceding frame for an unchecked lookup. **B's** probe: in the core, ask what the code was touching at `frame 0` with `info registers` — the base pointer being indexed — then find the allocation whose end it crossed; on a debug build, rebuild with ASan and rerun the same input (ASan turns silent overruns into loud, attributed reports).
3. **A reproduces deterministically** — NULL is NULL on every run, on every machine. **B** smells like corruption: overruns often survive dozens of runs (the neighboring page happens to be mapped or the read terminates early) and then fire when allocation patterns shift — crash timing varies with heap layout, load, and even environment size. A crash whose *existence* depends on the heap's mood is a corruption bug until proven otherwise.

### Exercise 14

1. SP is `…e7008`; the faulting address `…e6fff` is nine bytes *below* SP — inside the page immediately beneath the current frame. That page is the stack's guard. The program tried to grow the stack into the one page reserved to catch exactly that.
2. The colleague's theory is not supported. A giant `alloca` that jumps the guard looks like: (i) a **shallow** backtrace (one huge frame, not 8,742 of them), and (ii) a faulting address **far below** SP — by at least the size of the oversized allocation (megabytes, not nine bytes). This evidence shows the opposite: extremely deep recursion advancing the stack a few dozen bytes at a time until it kissed the guard.
3. What happened: unbounded recursion in `eval_expr` — 8,742 frames of it — exhausted the stack. Fix class: bound the recursion (depth cap, explicit stack for expression evaluation, or iterative rewrite), not raising the limit. Raising the stack limit would only delay the crash and enlarge every other process's address-space footprint — treating the symptom by making the cliff farther away while leaving the car's steering broken.

### Exercise 15

1. The `in` field follows the **instruction pointer's** mapping — it names the code that was *executing*, which here is `strlen` inside libc. It says nothing about who owns the *data* being processed. The bug-triage reflex "crash inside library X → blame library X" fails precisely here: library code runs on our behalf with our pointers.
2. The faulting data address `5568a2f5c000` is the first unmapped byte past the heap's end (Exercise 12's layout: heap ended at `…5c000`). `msg` points at `…bfd0`, near the end of the heap; `strlen` scanned forward through the buffer and never found a NUL terminator, running off the end of the last heap page into the hole. Story: an unterminated string — a `memcpy`/`strncpy` that didn't reserve the terminator, or a length-vs-sizeoff-by-one — handed to a library function that trusts its contract.
3. Probes: (i) `frame 0` then `info registers rdi` — confirming the string pointer passed to `strlen` is `0x5568a2f5bfd0`; (ii) `x/48bx 0x5568a2f5bfd0` — showing bytes with no `00` before the mapping ends. To the junior: "glibc did exactly what its documentation promises for exactly the input we gave it. The bug is ours: `log_event` passes an unterminated buffer. Reopen this against proxy.c:301." Framing matters — the case file against the *right* component is what keeps vendor relationships and your credibility intact.

### Exercise 16

1. Error 21 = `10101`... carefully: bit 0 = 1 (protection violation — the page **is** mapped), bit 1 = 0 (not a data write; combined with bit 4 this is an execution), bit 2 = 1 (user mode), bit 4 = 16 (**instruction fetch**). Total: 1 + 4 + 16 = 21. The CPU attempted to **execute an instruction from a mapped, non-executable page** — an NX violation, the hardware enforcing W^X.
2. `ip == faulting address` means the processor died *at the moment of transfer*: it jumped to that address and faulted fetching the first byte of "code." Nothing at the target executed — so whatever put the jump target there never got to run a single instruction.
3. Competing stories: **(a) benign-engineering:** the in-house JIT emitted code into an anonymous `rw-p` page and forgot the `mprotect(..., PROT_READ|PROT_EXEC)` step before transferring control — a W^X lifecycle bug where the page never gets its execute bit. Discriminator: correlate the JIT compile path — does the code path that maps the region ever call `mprotect`? A code read plus a breakpoint/watch on the mapping settles it; also check `auditd`/SELinux logs, since `execmem` denials show a distinctive avc message when policy blocks the promote-to-exec. **(b) alarming:** control-flow hijack — an attacker or memory corruption redirected execution into a *data* page (shellcode staging). Discriminators: the jump *into* the mapping should have no legitimate caller — examine the previous frame or the return-address chain: a legit JIT dispatch goes through a known trampoline; a hijack arrives from somewhere the code never calls. Also check whether the mapping's contents look like generated code (plausible prologue bytes) or like injected blobs; and whether this box faces untrusted input.
4. Model note:

> `jit-worker` SIGSEGVs at first JIT dispatch: error 21 (user instruction fetch from NX page), ip == faulting address `7f2c1b400000`, mapping is anonymous `rw-p` — code executing a never-promoted JIT page. Ruled out: data deref (error bits say fetch), OOM, config. Hypotheses: (1) missing `mprotect(PROT_EXEC)` after code emission — probing emit path; (2) control-flow hijack into data — probing caller chain; leaning (1) since JIT is a legit feature, but keeping (2) open pending caller-chain check. Core + symbols attached.

---

# Self-assessment rubric

You're interview-ready on stack traces when you can, unprompted and without notes:

- State the reading direction for Python, gdb, and Java traces
- Decode `segfault at X error N` including the 4/6/7 distinction
- Explain why address ~0 with a nonzero offset implies an unchecked lookup return
- Produce the ordered capture checklist before any "fix" attempt
- Name lock-order inversion from two threads' traces
- Distinguish SIGSEGV from SIGKILL/OOM and change your collection strategy accordingly
- Place any faulting address into the right region using only anchors from the log itself
- Separate stack-overflow geography from wild-pointer writes when both show error 6
- Explain why the `in` field tracks the ip and not the data — and never blame a library for a caller's bad pointer
- Decode the instruction-fetch codes (20 = fetch from unmapped, 21 = fetch from NX page) and generate two hypotheses for each
- Close every incident with a case file: evidence, hypotheses, ruled-outs, one next action

If any bullet fails, revisit its tier's exercise — not the whole set.
