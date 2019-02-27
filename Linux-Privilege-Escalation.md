## Common Linux LPE Vectors

* Cron (File Overwrite)
* Cron (Path)
* Cron (Wildcards)
* Daemon exploits
* File Permissions (Suid Binary – .so Injection)
* File Permissions (SUID Binary – Environment Variables)
* File Permissions (SUID Binary – Symlink)
* Kernel exploits
* NFS
* Password Mining (Configuration Files)
* Password Mining (History)
* Password Mining (Memory)
* Sudo (Abusing Intended Functionality)
* Sudo (LD_PRELOAD)
* Sudo (Shell Escape Sequences)

## System Enumeration

```bash
# Distribution information
cat /etc/issue
cat /etc/*-release

# Kernel information
cat /proc/version
uname -a
uname -mrs
rpm -q kernel
dmesg | grep Linux
ls /boot | grep vmlinuz-

# Environment variables
cat /etc/profile
cat /etc/bashrc
cat ~/.bash_profile
cat ~/.bashrc
cat ~/.bash_logout
env
set
```

Check allowed privileged commands

```bash
sudo -l
```

## Users

```bash

```

## Files

```bash

```

## Credentials

```bash
# Search for creds
grep -i user [filename]
grep -i pass [filename]
grep -C 5 "password" [filename]
find . -name "*.php" -print0 | xargs -0 grep -i -n "var $password"   # Joomla
```

## Software

```bash
# What's installed
ls -alh /usr/bin/
ls -alh /sbin/
dpkg -l
rpm -qa
ls -alh /var/cache/apt/archivesO
ls -alh /var/cache/yum/

# What's running
ps aux
ps -ef
top

# Running as root
ps aux | grep root
ps -ef | grep root
```

## Services / Scheduled Tasks

```bash
# Services
cat /etc/services
```

## Networking

```bash

```

## Sensitive Information

```bash

```


## Privesc Guides

[Basic Linux Privilege Escalation](https://blog.g0tmi1k.com/2011/08/basic-linux-privilege-escalation/) - _g0tm1lk_


## Tools

[LinEnum.sh](https://github.com/rebootuser/LinEnum)

[linuxprivchecker.py](https://www.securitysift.com/download/linuxprivchecker.py)

[unix-privesc-check](http://pentestmonkey.net/tools/audit/unix-privesc-check) - _Pentest Monkey_