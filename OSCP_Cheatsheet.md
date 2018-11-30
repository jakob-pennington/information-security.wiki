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

# Buffer Overflows

### Important Registers

```
Register    Name                            Function
-------------------------------------------------------------------------------
ESP         Extended Stack Pointer          Marks the top of the stack.
EIP         Extended Instruction Pointer    Marks the location of the next instruction.
EBP         Extended Base Pointer           Marks the base of the stack.
```

### Tools
```
Tool                    |   Purpose
-------------------------------------------------------------------------------
Immunity Debugger           A BOFers best friend.
Mona.py                     ???
                            !mona findsmp
                            !mona compare -a esp -f c:\badchar_test.bin
                            !mona jmp -r esp -cpb "\x00\x0A"
IDA
Pattern Create              Create random bytes to identify the offset to the Saved Return Pointer.
                            /usr/share/metasploit-framework/tools/exploit/pattern_create.rb -l LENGTH
Pattern Offset              Find the offset of a pattern created from pattern create.
                            /usr/share/metasploit-framework/tools/exploit/pattern_offset.rb -q 39654138
msfvenom                    Generate a payload.
```

### Resources

[dobufferoverflowgood](https://github.com/justinsteven/dostackbufferoverflowgood) - _Justin Steven_

[Finding Bad Characters](https://bulbsecurity.com/finding-bad-characters-with-immunity-debugger-and-mona-py/) - _Bulb Security (Georgia Weidman)_