## System enumeration

```bash
cat /etc/issue
cat /etc/*-release
cat /proc/version
uname -a
uname -mrs
rpm -q kernel
dmesg | grep Linux
ls /boot | grep vmlinuz-
```

Environment variables

```bash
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

### Resources

[Basic Linux Privilege Escalation](https://blog.g0tmi1k.com/2011/08/basic-linux-privilege-escalation/) - _g0tm1lk_

[LinEnum.sh](https://github.com/rebootuser/LinEnum)

[linuxprivchecker.py](https://www.securitysift.com/download/linuxprivchecker.py)

[unix-privesc-check](http://pentestmonkey.net/tools/audit/unix-privesc-check) - _Pentest Monkey_