# Port Scanning

## nmap
```
# TCP Fast
nmap -oA nmap-tcp-fast  IP_ADDRESS

# TCP Full
nmap -A -p- -oA nmap-tcp-allports IP_ADDRESS

# UDP Fast
nmap -sU -oA nmap-udp-fast IP_ADDRESS

# UDP Full
nmap -sU -p- -A -oA nmap-udp-allports IP_ADDRESS
```

### Useful scripts
```
Usage: script="script1,script2"
Script Classes:
    http-*
    smb-*
```

## Reconnoitre
```
# Scan a host or list of hosts including service scans
reconnoitre -t IP_ADDRESS -o /path/to/output --services

# Discover live hosts and hostnames within a range
reconnoitre -t IP_ADDRESS -o /path/to/output --pingsweep --hostnames

# Discover live hosts within a range and then do a quick probe for services
reconnoitre -t IP_ADDRESS -o /path/to/output --pingsweep --services --quick
```

# Web Scanning

## dirb(uster)
```
dirb http://IP_ADDRESS:PORT/ -o dirb.txt

dirbuster -H -u http://IP_ADDRESS:PORT/ -l /root/Tools/SecLists/Discovery/Web_Content/raft-medium-directories.txt -t 20 -s / -v -r dirbuster.txt
```

## gobuster
```
gobuster -w /root/Tools/SecLists/Discovery/Web_Content/common.txt -u http://IP_ADDRESS:PORT/ -s '200,204,301,302,307,403,500' -e | tee gobuster.txt

gobuster -w /root/Tools/SecLists/Discovery/Web_Content/CGIs.txt -u http://IP_ADDRESS:PORT/ -s '200,204,301,302,307,403,500' -e | tee gobuster-cgi.txt
```

## nikto
```
nikto -host IP_ADDRESS -port PORT | tee nikto.txt
```

### WordPress
```
wpscan --url http://IP_ADDRESS:PORT/WP_PATH/
```

# TCP Services

## [ 111 ] rpcbind

```
rpcinfo -p IP_ADDRESS
```

## [ 139, 445 ] SMB
### enul4linux

```
enum4linux -a IP_ADDRESS
```

### Connect to a share
```
smbclient //MOUNT/share
```

## [ 161 ] SNMP

```
snmp-check IP_ADDRESS
```