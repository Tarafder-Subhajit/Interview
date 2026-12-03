1. Explain Linux architecture. What is a Linux shell? Explain different types of shells.   ---> https://linuxsimply.com/linux-basics/introduction/architecture-of-linux-operating-system/
2. What is systemd in Linux? Explain systemctl and journalctl.   
**Answer** - systemd is the system and service manager. It is usually the first process started after the Linux kernel boots and runs with: PID 1
```
# Check overall system state
systemctl is-system-running
# Check a service
systemctl status nginx
# Start a service
sudo systemctl start nginx
# Stop a service
sudo systemctl stop nginx
# Restart a service
sudo systemctl restart nginx
# Reload configuration without fully restarting
sudo systemctl reload nginx
# Enable service at boot
sudo systemctl enable nginx
# Disable service at boot
sudo systemctl disable nginx
# Check whether a service is running
systemctl is-active nginx
# Check whether a service is enabled
systemctl is-enabled nginx
# List failed services
systemctl --failed

```
**start vs enable** 
systemctl start nginx starts Nginx immediately, but does not guarantee it starts after reboot.  
systemctl enable nginx configures Nginx to start automatically during boot, but may not start it immediately.  

3. Can you restore lost pem file? if not then how can u access the instance?
**Answer-** No, we cannot recover a lost PEM file because AWS does not allow us to download the private key again.  
However, we have three alternative methods:  
-> Session Manager: Access the instance without SSH keys if SSM is configured.  
-> EC2 Instance Connect: Connect using a temporary SSH key if supported.  
-> EBS Volume Method: Stop the instance, detach its root volume, attach it to another instance, update the authorized_keys file with a new public key, and reattach the volume.  
In production, I would first try Session Manager because it avoids downtime.  
5. /Var is 90% full, what will be your next steps?
**Answer** If /var is 90% full, I will:
- Check disk usage using df -h.  
- Identify large directories using du -sh /var/*.  
- Find large files using find.  
- Clean up unnecessary logs, cache, and temporary files safely.  
- Check deleted files held by processes using lsof +L1.  
- Verify disk space after cleanup.  
- Prevent recurrence by configuring log rotation and disk monitoring.  
7. Linux server is slow due to high CPU utilization. how to fix?
8. What is a shebang line in a script?
**Answer** A shebang line is the first line of a script that tells Linux or Unix which interpreter should execute it.  
```
#!/bin/bash
```
- #! is called the shebang
- /bin/bash is the interpreter used to run the script
```
#!/bin/bash
#!/usr/bin/env python3
#!/usr/bin/env node
```
Without shebang, we need to specify the interpreter exclusively
```
bash script.sh
```
7. Hard link vs soft link
8. Explain the Linux file hierarchy.
 https://linuxhandbook.com/linux-directory-structure/
9. What Linux command mounts a filesystem?
10. Explain file permissions in Linux.
11. What is the difference between yum and rpm?
12. What is a cron job? How do you schedule a job?
13. What Unix command lists all files larger than 1 GB?
14. Explain different filtering commands: sed, awk, find, grep.
15. Explain user management commands in Linux.
16. How do you check permissions for a file?
17. Difference between a soft link and a hard link?
18. How do you take a compressed backup of a file in Linux?
19. Explain different networking commands in Linux.
20. How do you check if a service port is open?
21. How do you check the status of a service process?
22. What are disk monitoring, reads and write commands in Linux?
23. How do you handle a corrupted file system? Explain the magic block error.
24. What is the process the first time you log in to a Linux machine?
25. What are different package management commands in Linux?
26. How do you kill a particular process in Linux? How do you inspect a running process on Linux?
27. How to search inside a file?
28. How to check if a port is listening?
29. Why we used shell script in linux?
30. What do you do when you cannot access a linux machine?
31. Where do you store an SSH public key so a developer can log in to a server?
32. Where does modern Linux store a user's password?
33. What are the stages of the Linux boot process?
34. How do you check the load on a Linux machine?
35. Which directory stores Linux kernel logs?
36. What are the states, or runlevels, of a Linux machine?
