# Basic System Management

1. **Which command lists all files, including hidden, in a directory?**
	ls -a

2. **How do you create a new user in RHEL?**
	useradd

3. **Explain the purpose of the /etc/passwd file in Linux**
	It stores user account information. It used to store passwords, which was obviously not the most secure way to do that and now passwords are stored in hash files, but /etc/passwd does store usernames, groups, home folder locations, and environment variables

4. **What command is used to change ownership of a file or dir in linux?**
	chown

5. **How do you gran read, write, and execute permissions to a file?**
	chmod

6. **What is the purpose of the /etc/sudoers file in linux?** 
	Controls sudo access and privileges for users

7. **How do you check disk usage of file or dir in linux?**
	df

8. **Explain the difference between a hard link and a symbolic link in linux**
	 A hard link points to a file or dir inode, which means that it will still work even if the file or dir location changes. A symlink points to a the path of a file or dir, so it will stop working if the location changes

9. **How do you compress a file or directory in linux?**
	tar

10. **What is the purpose of the /etc/resolv.conf file?** 
	It stores the DNS resolver configuration

11. **How do you view the contents of a file in linux?**
	cat

12. **Explain the purpose of /etc/shadow** 
	It stores the encrypted/hashed password for user accounts

13. Explain the purpose of /etc/hosts
	It maps hostnames to IP addresses

14. How do you find files or directories based on their name?
	find

15. What command is used to view manual page of a command in linux
	man

16. how do you create a symlink in linux?
	ln -s

17. explain the purpose of /etc/group
	it stores group account information

18. What command is used to display the current date and time?
	date

19. How do you create a new directory?
	mkdir

20. what is the purpose of fstab?
	it lists file system mount information and 

21. how do you remove a file or directory in linux?
	files: rm , dir: rm -rf

22. explain the purpose of /etc/crontab
	cron runs set commands on set schedules that run system wide

23. what command is used to change permissions of a file or dir
	chmod

24. how do you create a few file?
	touch

25. what command copies files and directories?
	cp

26. explain the purpose of /etc/inittab
it defines the default runlevel and startup processes

27. **how do you display the last lines of a file?**
	tail

28. **what command is used to display status of a process**
	ps

29. **explain the purpose of /etc/services?**
	maps well known ports to their respective services

30. **display current working directory?**
	pwd - "print working directory"

31. **what command is used to display the content of compressed files?**
	zcat - zip cat

32. **how do you rename a file?**
	mv original_file renamed_file

33. **explain the purpose of /etc/sysconfig/network-scripts/ifcfg**
	it stores information about the available network interfaces [link](https://www.computernetworkingnotes.com/linux-tutorials/network-configuration-files-in-linux-explained.html). These files use "ifcfg-" as a prefix for the configuration files for all interfaces, so if an interface is "en0" then the config file is "ifcfg-en0"

34. **what command is use to display the file type of a file in linux?**
	"file" - Displays properties about the file, like what type of text it contains, what encoding it has, the dimensions if an image or video, etc

35. **How do you display the first lines of a file?**
	"head"

36. **What command displays the hostname of the system in linux?**
	"hostname"

37. **Explain the purpose of /etc/hosts.allow and /etc/hosts.deny**
	the "allow" file is a list of approved hosts/ip addresses the system is allowed to access, and the "deny" list is the opposite. If a host is not explicitly on the allow file, it may be denied access automatically, while hosts or addresses not explicitly on the deny list may be allowed

38. **How do you display environment variables in linux?**
	"env" shows variables for the currently logged in user, while home "user" displays the environment variables for a specific user

39. **Explain the purpose of the /etc/yum.repos.d directory**
	This directory contains individual repository configuration files which yum uses to find available packages and update from sources

40. **how do you intall software packages in RHEL using the command line**
	yum, but I prefer the newer dnf when possible. `sudo yum install package_name` and `sudo dnf install package_name` to install, and `sudo dnf upgrade` to update pacakges

41. **what is the purpose of the /etc/cron.d** 
	the .d file is the service which stores cron jobs that are specific to indvidual users

42. **how do you check the current cpu and memory usage in linux?**
	technically top, but I prefer to install htop or just "ps" to see what processes my individual user account is running

43. **how do you remove a directory and its contents in linux using the rm command**
	rm -rf

44. **explain the purpose of the /etc/sysconfig/network-scripts directory**
	this dir contains the different configuration scrips for different interfaces. very similar to ifcfg question/folder, each interface gets it's own file. network manager (nmcli) might not recognize changes made directly to these files, and admins need to reload nmcli to apply changes

45. **What is the purpose of the /etc/yum.repos.d directory in RHEL?**
	this dir stores the configuration files that tell yum which repos to search for packages and to update packages from

46. **how do you enable and disable a service from starting automatically at boot time in RHEL**
	systemctl enable/disable, but a service might not start until either "systemctl start servicename" is run or reboot

47. **explain the concept of file permissions in linux**
	file permissions determine the type and level of access to a file, program in linux, and can be applied to users, groups, service accounts, and services. permissions determine if a file can be read, written to (edited), or executed

48. **what command is used to display the manual pages for linux commands**
man command_name

49. **how do you configure a firewall using the iptables command in RHEL?**
	iptables, but firewall-config and ufw are available in other distros. all three may need to be installed first






# Advanced System management
## Section 1: Secure web application deployments
1. Configure firewalld: `firewall-cmd --zone=public --add-port 8081/tcp --permanent`
   
2. Configure httpd: `vim /etc/httpd/conf/httpd.conf` 
	```
	<Directory>
	   mkdir -p /opt/myapp
	   whereis "httpd.conf"
	   vim /etc/httpd/conf/httpd.conf
	   
	   # copy and paste the following dir block
	   <Directory /opt/myapp>
		   Options Indexes FollowSymLinks
		   AllowOverride None
		   Require all granted
	   </Directory>
	```

3. Configure SELinux: `semanage port -a -t http_port_t -p tcp 8081`
	```
	systemctl start httpd
	systemctl status httpd
		
	semanage -port -a -t http_port -p tcp 8081
		
	systemctl start httpd
	semanage context -a -e /var/www /opt/httpd
	restorecon -Rv /opt/myapp
		
	systemctl status httpd
	```

## Section 2: Advanced user and group management

4. Create developers group: `groupadd -g 1025 developers`
5. Create user alice: `useradd -m alice && usermod -aG developers alice`
6. Create user bob: `useradd -m bob && usermod --append -G developers bob && groups bob
7. Create user eve: `useradd eve && usermod -s /sbin/nologin eve`
8. Set users to require password change on login: `passwd --expire alice bob eve` or `passwd -e alice bob eve`
```

   passwd eve # changeme!
   passwd bob # changeme!
   passwd eve # changeme!
   
   passwd -e alice bob eve

```

## Section 3: Advanced Collaborative Directory
9. Group ownership: `chown /shared/dev !developers`
10. Permissions
	1. `chmod 0770 /shared/dev `
	2. `chmod g+s /shared/dev`
11. Automatically mount NFS share from remote server: vim /etc/fstab
	```
	    server2.example.com:/data/shared_projects /projects nfs defaults 0 0
	    server2.example.com:/data/server_backups /backups nfs defaults 0 0
	```
12. The /projects mount should be read-write accessible for all users: `vim /etc/exports`
	```/etc/exports
	/data/shared_projects  192.168.0.0/24(rw)
	```
13. The /backups folder should be read-only for all users: `vim /etc/exports`
	```/etc/exports
	/data/server_backups 192.168.0.0/24(r)
	```
14. Set NFS share timeout to 300 seconds (I found three ways)
	1. `/nfs /etc/auto.nfs --timeout=300`
	2. `vim /etc/autofs.conf # timeout = 300`
	3. vim /etc/sysconfig/autofs # TIMEOUT=300
15. #comebacktothis
16. Resolved by adding mountpoint to fstab


## Section 4: Advanced Autofs config with multiple NFS shares and timeouts

17. 
18. 
19. 
## Section 5: Advanced Cron job with script execution


20. Create a script that compresses dir to archive: `vim /usr/local/bin/daily_backup.sh`
```/usr/local/bin/daily_backup.sh
	#!/bin/bash
	
	LOGFILE="/var/log/daily_backup.log"
	
	tar -zcvf /home/alice/ /var/backups/"Alice_backup $(date)".tar.gz 2>> $LOGFILE
	
	if [ $? -ne 0 ]
	then
		echo "$(date): Error: Failed to create backup file" >> $LOGFILE
		echo "Backup failed, an error has been logged to $LOGFILE"
	
```
21. Schedule a cron job for the script to be run daily by bob at 2:30 AM: `crontab -e`
```crontab
MAILTO=bob@company.net

30 2 * * 1,3,5 /bin/bash/ /usr/local/bin/daily_backup.sh > /var/log/daily_backup.log 2>&1
```
	
	Quick note here: I have created two ways for logs to be generated, one where the script itself generates a log entry when it encounters an error, and one where the output of stdout and stderr are logged by the cron job. When doing this in a real world environment, only do one to avoid duplicate log entries

## Section 6: Advanced ACL permissions with inheritance and negation

22. Copy the file /etc/fstab to /var/tmp and configure ACL on /var/tmp/fstab
	1. cp /etc/fstab /var/tmp/fstab
	2. setfacl -m g:wheel:rwx /var/tmp/fstab
	3. setfacl -m o::r /var/tmp/fstab
	4. setfacl -m u:alice:rw /var/tmp/fstab
	5. setfacl -m u:bob:r /var/tmp/fstab
	6. setfacl -m u:eve:r /var/tmp/fstab
	7. setfacl -R -m d:::r /var/tmp/fstab 

## Task 7: Advanced NTP Configuration with multiple servers and monitoring

23. Time servers: use a combination of public NTP and private NTP servers within your network
	```/etc/ntp.conf
	server 192.168.0.1 true
	time-a-g.nist.gov 129.6.15.28 true
	
	systemctl restart ntpd
	```
	