#quick_reference #macos 

This file is currently unformatted as I migrate from MS OneNote to Obsidian. I will fix this slowly over time. This is honestly just a living document and scratchpad I kept adding to while working as a primary Mac administrator
# QR Table

|                                                                      |                                                                                                                                                                                      |                                                          |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------- |
| CLI Command                                                          | What it Does                                                                                                                                                                         | Examples (If relevant flags or arguments)                |
| `sudo mdutil -E /Volumes/DriveName`                                  | Force Spotlight to reindex volume                                                                                                                                                    |                                                          |
| `caffeinate`                                                         | Keep Mac from sleeping, can specify time duration                                                                                                                                    | `caffeinate -t xx`                                       |
| `uptime`                                                             | Check time since last boot/reboot                                                                                                                                                    |                                                          |
| `find . -maxdepth 1 -mindepth 1 -type d -exec du -hs {} \;`          | ‘find’ will list all the directories (-type d) in the current folder (-mindepth 1 -maxdepth 1) and execute du on them                                                                |                                                          |
| `du -h \| grep G`                                                    |                                                                                                                                                                                      |                                                          |
| `ls <dir> \| wc -l`                                                  | Counts files in directory, outputs number of files                                                                                                                                   | `ls ~/Documents \| wc -l`                                |
| `mdfind -onlyin </path/to/directory> "kMDItemKind == '<file type>'"` | mdfind performs a spotlight search on the specified directory, must change the <file type> first                                                                                     | `mdfind -onlyin /users/USERNAME "kMDItemKind == '.olm'"` |
| `ls *<file extension>`                                               | Searches current directory for specified file type                                                                                                                                   | ls *.olm                                                 |
| `shasum -a 256`                                                      | Check hash on file, can use to compare against hash of transferred file to verify integrity                                                                                          |                                                          |
| `rsync -azP --bwlimit=10240 <source> <destination>`                  | RSync with archive mode, compression mode, human readable Progress                                                                                                                   |                                                          |
| `zip -r -X archive_name.zip folder_to_compress`                      | Compress directory to .zip, while excluding hidden system files/directories                                                                                                          |                                                          |
| `pwpolicy getaccountpolicies -u <user shortname>`                    | Will show if user account is locked<br>If the account is disabled it will return "Error: Credential verification failed because account is disabled."                                | `pwpolicy getaccountpolicies -u USERNAME`                |
| `dmesg`                                                              | Displays the system control messages from the kernel ring buffer. This buffer stores all messages since the last system boot or the most recent ones, if the buffer has been filled. |                                                          |
| `ioreg -l -w0 \| grep Capacity`                                      | Show current battery condition, cycles, max charge, etc                                                                                                                              |                                                          |
| `pmset -g batt`                                                      | Show current power status; charging, power source, power %                                                                                                                           |                                                          |
| `softwareupdate -l                                                   | Check for pending Apple Software Updates (useful if none showing in JAMF)                                                                                                            |                                                          |



# Quick Notes

## Uncommon locations to back up

Sticky Notes
	Data location: /Users/[username]/Library/Containers/com.apple.Stickies/Data/Library/Stickies


**Using SCP to copy data from old to new devices**
*This is not recommended as a primary data transfer method, and should only be used to copy specific files that the data migration script does not capture

To copy a file from B to A while logged into B:

- scp /path/to/file username@a:/path/to/destination
- example: scp /users/USERNAME/Downloads/file.txt USERNAME@123.123.123.123:/tmp/folder

To copy a file from B to A while logged into A:

- scp username@b:/path/to/file /path/to/destination
- example: scp  USERNAME@123.123.123.123:/tmp/file.txt /users/USERNAME/Downloads

You can add the -r flag to this to copy the contents of a directory

- Example:
- scp /var/log USERNAME@123.123.123.123:/Users/USERNAME/Documents/Logs/Username

Mounting Network Drives

- In Finder, either hit Command+K to bring up “Connect to Server” or click Go > Connect to Server
- Enter the path of the network drive you’re trying to map (e.g. smb://192.168.1.300/shared/Files) and click Connect
- Enter your login details and password then click OK to mount the network drive

Auto-mounting Network Drives

Once you've set up a networked drive or device, you can have your Mac attach to it each time you log in. Here's how.

- From the Mac you want to mount a networked drive, start System Preferences.
- Select Users &Groups.
- Click Login Items.
- Click +.
- Navigate to your networked Server.
- Highlight the share you'd like to have automatically mount.
- Click Add.

Identify a process identifier (PID)

`ps -e | grep [process name]`
	ex: ps -e | grep outlook

Kill vs. Killall

`kill [pid]`
	ex: kill 2338

`killall -[flag] [process name]`
	ex: killall -9 skype

Running a command on a remote device via SSH

`ssh user1@server1 command1`

 `ssh user1@server1 'command2'`

# pipe #

 `ssh user1@server1 'command1 | command2'`

# multiple commands (must enclose in quotes #

 `ssh admin@box1 "command1; command2; command3"`
## Setting System time and date

Set network time server service on/off

- Command: `systemsetup -setusingnetworktime on`

Result: Turns the network time server service on or off.

Set timezone

Command: `systemsetup -settimezone timezone`

- example: `systemsetup -settimezone America/Denver` or `systemsetup -settimezone America/New York`

Result: Sets the timezone based on argument. Using the `-listtimezones` argument will list country codes to use in setting the correct timezone to match your needs.

Set current date/time

Command: `date MMDDhhhhYY`
	Example: `date 0931245920`
	Result: Adjusts the current date as specified manually, to be entered in 24 hour time

Set current time - might be outdated
`systemsetup -settime hh:mm:ss`
Result: Adjusts the current time as specified manually.

Get current system time zone: 
`sudo systemsetup -gettimezone`

List all time zones
`sudo systemsetup -listtimezones`


# Network Troubleshooting

Changes are per network adapter, be sure to hit 'Apply' when done

System Preferences \ Network \ Advanced \ TCP/IP

Configure IPV4: Using DHCP

IPV6 set to OFF

System Preferences \ Network \ Advanced \ Proxy

Bypass Proxy settings for these hosts & domains

- *.local, 169.254/16,

System Preferences \ Network \ Advanced \ DNS


## Proxy Settings

On Linux and MacOS, define the standard environment variables as follows. These commands will apply to the current session only. To make this permanent, add these commands to your standard startup file (e.g. $HOME/.bashrc or $HOME/.zshrc).

`export HTTP_PROXY="http://proxy_address:port/"`

`export https_proxy="https://proxy_address:port/"`

`export NO_PROXY=localhost,".domain1.com",".domain2.com",".domain3.com",`

Reset DNS

`sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder`

# FileVault related issues
## Wiping a Mac without the Recovery Key

[https://derflounder.wordpress.com/2020/04/07/erasing-a-filevault-encrypted-t2-equipped-mac/](https://derflounder.wordpress.com/2020/04/07/erasing-a-filevault-encrypted-t2-equipped-mac/)


Check Status: sudo fdesetup status

## Box Users drive fills up with Cache Files

- Navigate to /Users/[Username]Library/Application Support/Box/Box/Cache
- Select all
- Delete all content from the cached folder. Do NOT manipulate or edit files from this folder as this will result in errors.
- After it is cleared, restart your computer


# Disk Issues

Verify Permissions
`diskutil verifyPermissions /`

Repair Permissions
`diskutil repairPermissions /`

Launch Terminal from your Dock, Utilities folder, or via an app launcher like Alfred. Once launched, type or paste in the following command.
`diskutil verifyVolume [drive name]`

So, for your main hard drive, you could type or paste in something like:
`diskutil verifyVolume /`

Or, if you have an external drive attached, you can type or paste in the following:
`diskutil verifyvolume /Volumes/[drive name]/`

So for an external drive named “BackupStuff” you would enter:
`diskutil verifyvolume /Volumes/BackupStuff/`

If you see no messages, then you can assume that diskutil hasn’t found any errors, and you can move on. If, however, you get an error like “The volume Macintosh HD was found corrupt and needs to be repaired,” then you can repair the drive using diskutil as well.

To repair the drive, you can issue the following command into Terminal:
`diskutil repairvolume /`

Or, for that external drive as above:
`diskutil repairvolume /Volumes/BackupStuff/`

You can try booting from OS X recovery by holding CMD + R at the time of startup. Once booted from OS X recovery, select Terminal from the utilities and then at the unix prompt enter:

- `diskutil list`
- then press return and look for the disk identifier and enter the following command with the disk identifier:
- `sudo diskutil unmountDisk /dev/`(enter here disk identifier name)
- Press return and enter your admin password if prompted. This should unmount all volumes of the physical drive.
- If still the above method didn't work, then the last option is to force the entire disk to unmount.
- For that using the terminal application again, enter the following command: sudo diskutil unmount force /dev/(enter here disk identifier name)
- Then press return and enter the admin password if prompted. This will definetely unmount the entire disk and all its related volume.

To get a list of available software updates, type the following command:
`softwareupdate -l`

You will see a list of available updates. You can then install all available software updates with the following command:
`sudo softwareupdate -iva`

The use of sudo is required to get superuser privileges to actually install the updates. You can also install only the recommended updates with:
`sudo softwareupdate -irv`

Or you can just install specific software updates by specifying the shorthand package name from the previous list, like so:
`sudo softwareupdate -i iPhoneConfigurationUtility-3.2`

If there are any updates you want to ignore, you can do so with the -–ignore flag, for example:
`sudo softwareupdate --ignore iWeb3.0.2-3.0.2`

If you want to see all the available command line shortcuts for Software Update, just type:
`softwareupdate -h`

This is really useful for remotely updating Macs, setting up automated updates via a bash script, or if you just want to geek out.

### Using LS better

Using a wildcard to search for a file, with all acceptable suffixes in brackets following condition. Following example will search for any file with file name includes 2013, 2014, or 2015
`ls *201[345]`

Using d to specify ls should treat input as directory
`ls -ld /etc`

Running a command with an & after it will cause that command to run in the background

Process will be assigned a Job ID and a PID

Jobs will show running jobs

gedit &

Output: [1] 2419

Jobs

Output: [1]+   Running      gedit &

Viewing and comparing file contents

"more" show contents of file but stop after first full screen of information

"less" performs a similar function, but up and down arrow keys allow you to scroll

"diff" command will show the differences between two different files

Visual indicators of differences, arrow indicators, only different lines are displayed

`diff 2021_Sales 2022_Sales`

`Ifconfig en0`

`Ifconfig wlan0 | grep inet | -v inet6`

`ln -s`

Finding files

`find . -type f -print | wc -l`

### Groups

`Chgrp [group name]` [dir to associate with group/]

`chmod g+w `[dir to apply read/write properties to]

In this case, the +w is adding write permissions


## Recovering FV partitions

Method 1

What we need:

- APFS Volume ID
- UUID of the Personal Recovery User
- FV2 Personal Recovery Key

Run diskutil apfs list

Connect the disk

Compare output for the disk you want to unlock, it should be near the bottom you should see:

Mount Point: Not Mounted and FileVault: Yes (Locked)

![[Pasted image 20261230195805.png]]

Using the above example, we are going to write disk4s5 as the Volume ID

Use the Volume ID to run diskutil apfs listUsers /dev/apfs_volume_id_here

You should see output like below, we want to grab the UUID

![[Pasted image 20261230195805 1.png]]

Insert the Volume ID and the UUID into this command to unlock the drive

`diskutil apfs unlockVolume /dev/disk_volume_ID_here -user personal_recovery_user_UUID_here`

Ex: `diskutil apfs unlockVolume /dev/disk4s5 EBC6C064-0000-11AA-AA11-00306543ECAC`

Copy and paste the recovery key when prompted for passphrase

Method 2

1. Boot your Mac to Recovery Partition, Internet-based Recovery, or [use a USB-based installer](https://www.techrepublic.com/article/how-to-create-a-usb-installer-for-macos-high-sierra/) to boot your Mac to the desired environment.

2. In Recovery, go to Utilities | Terminal in the Toolbar to launch the Terminal.

3. Enter the following command to obtain the UUID, or Logical Volume ID of the disk you wish to unlock.

`diskutil corestorage list`

4. Since there can be any number of disks on this list, the easiest way to identify a FileVault 2 encrypted volume is to look for the Encryption Type value, which is AES-XTS. A few lines below this value, you’ll find the UUID. Copy this string for use in the next step.

5. With the UUID, enter the following command to unlock the disk. Note: The arguments for UUID and recoveryKey refer to the Logical Volume ID obtained in the previous step and the Recovery Key for the encrypted disk, respectively.

`diskutil corestorage unlockVolume UUID -passphrase recoveryKey`

6. If the command completes successfully, the drive will be unlocked and mounted in the session. Since the user’s account cannot be used to unlock the disk upon reboot, data must be backed up from the shell, or you may execute the following command to decrypt the disk so that it will be accessible from the GUI after the user’s password has been reset through the usual means.

`diskutil corestorage revert UUID -passphrase recoveryKey`

# MS Office issues

 Not updated for O365
## Outlook
Outlook .OLM Locations

- `Outlook 2016 for Mac: Users/‹username›/Library/Group Containers/UBF8T346G9.Office/Outlook/Outlook 15 Profiles/Main Profile`
- `Outlook 2019 for Mac: Users/‹username›/Library/Group Containers/UBF8T346G9.Office/Outlook/Outlook 15 Profiles/Main Profile`

Troubleshooting Logs - 

- Outlook \ Tools \ Sync Errors
- Click the Gear
- Toggle Logging for Troubleshooting

Log location:

|                      |                   |                                                                                                                            |                                     |
| -------------------- | ----------------- | -------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| Outlook 2016 for Mac | 15.12.3 - Current | ~/Library/Containers/com.microsoft.Outlook/Data/Library/Logs/ or ~/Library/Containers/Microsoft Outlook/Data/Library/Logs/ | Microsoft outlook-<date>-<time>.log |

### Outlook Crashing on VPN

Quit Outlook

`defaults write com.microsoft.Outlook EnableCalendarUIDMatchNotRequired -bool NO`

Restart Outlook

-  Open Terminal (click the Spotlight search glass in the top right corner and type terminal)
- Type: defaults delete com.microsoft.Outlook (to delete the old preferences)

Type: `killall cfprefsd` (to kill the cached prefs)

Launch Outlook

## iMac Pro DFU Retore w/ Apple Configurator

[https://help.apple.com/configurator/mac/2.6/index.html?localePath=en.lproj#/apdebea5be51](https://help.apple.com/configurator/mac/2.6/index.html?localePath=en.lproj#/apdebea5be51)

If you're reading that link, i'm sorry. The process is less than ideal...


## Creating Symlinks

- `ln -s /Users/name/Downloads /Users/name/Desktop`

- The -s here tells the ln command to create a symbolic link. If you want to create a hard link, you'd omit the -s. Most of the time, symbolic links are the better choice, so don't create a hard link unless you have a specific reason for doing so.

 A hard link can only refer to a file on the same file system. If the original file is deleted, the file data can still be accessed through other hard links.  A hard link preserves the contents of the file

A soft link, sometimes called a symbolic link or symlink, points to the location or path of the original file. It works like a hyperlink on the internet, so it can also point to relative locations or cloud storage locations.

If the symbolic link file is deleted, the original data remains. If the original file is moved or deleted, the symbolic link won’t work

A soft link has the ability to link to directories, or to files on remote computers networked through NFS.

·      Deleting a target file for a symbolic link makes that link useless.

·      A hard link preserves the contents of the file.

·      A hard link cannot be created for directories, and they cannot cross filesystem boundaries or span across partitions.

·      In a hard link, you can use any of the hard link names created to execute a program or script in the same manner as the original name given.