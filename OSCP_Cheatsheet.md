# Scanning & Enumeration

## Port Scanning

### TCP Fast
```
nmap -oA nmap-tcp-fast  IP_ADDRESS
```

### TCP Full
```
nmap -A -p- -oA nmap-tcp-allports IP_ADDRESS
```

### UDP Fast
```
nmap -sU -oA nmap-udp-fast IP_ADDRESS
```

### UDP Fast
```
nmap -sU -p- -A -oA nmap-udp-allports IP_ADDRESS
```

### Useful scripts
```
Usage: script="script1,script2"
Script Classes:
    http-*
    smb-*
```

## Web Scanning

### nikto
```
nikto -h IP_ADDRESS -p PORT
```

## SMB

### enul4linux

```
enum4linux -a IP_ADDRESS
```

### Connect to a share
```
smbclient //MOUNT/share
```

## SNMP

```
snmp-check IP_ADDRESS
```

# Privilege Escalation

## Linux

### Basics

```
sudo -l
```

### Resources

[Basic Linux Privilege Escalation](https://blog.g0tmi1k.com/2011/08/basic-linux-privilege-escalation/) - _g0tm1lk_

[Windows Privilege Escalation Fundamentals](http://www.fuzzysecurity.com/tutorials/16.html) - _Fuzzy Security_

[unix-privesc-check](http://pentestmonkey.net/tools/audit/unix-privesc-check) - _Pentest Monkey_

