# Bash

### Create an file with content
$ echo 'FILE_CONTENT' > FILE

#Troubleshoot
##Disk
df -ah
du -h --max-depth=1
du -ah -x --max-depth=1

###Als het logfiles zijn, 2 x rotaten
logrotate -f logrotate.conf

##NTP
ntpdate -q <ntpserver ip of FQDN>

##ip route 
###Check what network and interface an ip address gets routed through
ip route get <IP_ADDRESS>

Bash

Get the return code for the last command (0 = good)

$ echo $?

Repositories

apt

Reset a certain repo

# /var/lib/apt/lists# rm apt.puppetlabs.com_dists_buster_InRelease
# apt update

Troubleshoot

Memory

·         Free -m

·         Grep active /proc/meminfo

SHELL SHORTCUTS

Go back to back to the beginning of a command: ctrl+a

PROCESSES

The ps command

·         Show overview of all processes: ps aux

·         Show hierarchical relationships between precesses: ps -fax

·         Show all processes from USER: ps -fU <USER>

·         Show process tree for a specific process: ps -f –forest -C <PROCESSNAME>

·         Show format specifiers: ps L

The top command

·         Press F to show and select different display fields

ZOEKEN

Additoneel geheugen toewijzen binnen VMware (Debian, Ubuntu)

·         grep line /sys/devices/system/memory/*/state

·         Memory dat offline is online brengen met:

    echo online > /sys/devices/system/memory/memory[nummer]/state

Iptables

Iptables regels zoeken op FW:

·         Log in op de debetreffende firewall

·         sudo iptables-save | grep <deel van ip adres>

Ip adressen zoeken

Zoek alle IPv4 adressen:

·         ip -4 a

# SSH

## SSH hostkey deleten

ssh-keygen -R <IP_ADDRESS>

## List installed packages Debian

sudo apt list --installed | grep <name>

## Create ssh keys

ssh-keygen -t ed25519

LDAP

# List alle ldap users met rechten 

$ getent passwd

# LDAP config - cat /etc/nslcd.conf

