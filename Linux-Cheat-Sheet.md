* [Table of Contents](#table-of-contents)
    * [Package Management](#package-management)
      * [Check missing dependencies](#check-missing-dependencies)
      * [List package](#list-package)
      * [Search package on repo](#search-package-on-repo)
      * [Dep list of package](#dep-list-of-package)
      * [Repo list](#repo-list)
      * [Find package provides a file](#find-package-provides-a-file)
      * [List files belong to a package](#list-files-belong-to-a-package)
      * [Install package](#install-package)
      * [Remove package](#remove-package)
      * [Remove package that ignore dependencies](#remove-package-that-ignore-dependencies)
      * [Clean cached data](#clean-cached-data)
      * [History](#history)
    * [Systemctl](#systemctl)
      * [Get all services](#get-all-services)
      * [Get all active services](#get-all-active-services)
      * [Get all inactive services](#get-all-inactive-services)
      * [View log of systemd service](#view-log-of-systemd-service)
    * [User Management](#user-management)
      * [Get account](#get-account)
      * [Lock account](#lock-account)
      * [Unlock account](#unlock-account)
    * [Network](#network)
      * [Dump](#dump)
      * [Scan TCP Port](#scan-tcp-port)
      * [Scan port](#scan-port)
      * [List listening socket](#list-listening-socket)
      * [Check interface](#check-interface)
      * [Traceroute](#traceroute)
      * [Check DNS](#check-dns)
      * [Check bandwidth per process](#check-bandwidth-per-process)
      * [Check traffic by IP, by port, get traffic rate in 2s 10s 40s](#check-traffic-by-ip-by-port-get-traffic-rate-in-2s-10s-40s)
      * [General statistic](#general-statistic)
      * [Find process by port](#find-process-by-port)
    * [File system](#file-system)
      * [Check disk space](#check-disk-space)
      * [Copy overwrite without confirmation](#copy-overwrite-without-confirmation)
      * [Search a file](#search-a-file)
      * [Search in a file](#search-in-a-file)
      * [List file according to time stamp in linux](#list-file-according-to-time-stamp-in-linux)
      * [View access time, modify time, change time of file in linux](#view-access-time-modify-time-change-time-of-file-in-linux)
      * [View .gz](#view-gz)
      * [Compare two files](#compare-two-files)
    * [File Management](#file-management)
      * [Remove duplicated line](#remove-duplicated-line)
      * [Keep one line in duplicated line](#keep-one-line-in-duplicated-line)
      * [Count line](#count-line)
      * [Count line without newline](#count-line-without-newline)
      * [Capture 100 lines in file](#capture-100-lines-in-file)
      * [Split file into chunks 50M](#split-file-into-chunks-50m)
    * [Process Management](#process-management)
      * [Find D processes](#find-d-processes)
      * [Find Z processes](#find-z-processes)
    * [Openssl tool](#openssl-tool)
      * [Generate random number](#generate-random-number)
    * [Service Management](#service-management)
      * [Autostart service](#autostart-service)
      * [Autostop service](#autostop-service)
      * [View state service](#view-state-service)
    * [SSH](#ssh)
      * [Gen key](#gen-key)
      * [Copy public key to server, default port 22](#copy-public-key-to-server-default-port-22)
      * [Test ssh](#test-ssh)
    * [Date and time](#date-and-time)
      * [Convert unix time to GMT](#convert-unix-time-to-gmt)
    * [Crawl website](#crawl-website)
      * [Crawl only header](#crawl-only-header)
      * [Crawl web page](#crawl-web-page)
      * [Use GET method or POST method](#use-get-method-or-post-method)
    * [Health Check](#health-check)
      * [Overall](#overall)
      * [Use atop for a long time](#use-atop-for-a-long-time)
      * [Read atop today](#read-atop-today)
      * [Read atop yesterday](#read-atop-yesterday)
      * [Read atop in a specific time](#read-atop-in-a-specific-time)
      * [Read atop binary file](#read-atop-binary-file)
      * [top specific PID](#top-specific-pid)
    * [IO](#io)
      * [Check IO latency](#check-io-latency)
      * [Check IOPS](#check-iops)
      * [Check Disk IO Per process](#check-disk-io-per-process)
    * [Iptables](#iptables)
      * [iptables save/restore](#iptables-saverestore)
      * [Remove all iptables rules](#remove-all-iptables-rules)
      * [Show all iptables rules](#show-all-iptables-rules)
    * [Environment variables](#environment-variables)
      * [Show all variables](#show-all-variables)
      * [Set variable](#set-variable)
      * [Unset variable](#unset-variable)
      * [Get variable](#get-variable)
    * [Tuning Linux](#tuning-linux)
      * [View limit open files of current account](#view-limit-open-files-of-current-account)
      * [View limit processes of current account](#view-limit-processes-of-current-account)
      * [Get limit open files and processes from process](#get-limit-open-files-and-processes-from-process)
      * [Modify limit on the fly](#modify-limit-on-the-fly)
    * [Log Analysis](#log-analysis)
      * [Goaccess](#goaccess)
    * [Others](#others)
      * [Measure time to complete command](#measure-time-to-complete-command)

## Package Management

### Check missing dependencies
`yum check dependencies`

### List package
```
yum list kernel
yum list installed  
rpm -qa
```

### Search package on repo
`yum search <package-name>`

### Dep list of package
`yum deplist <package-name>`

### Repo list
`yum repolist`

### Find package provides a file
`rpm -qf <file name>`

### List files belong to a package
`rpm -ql <package name>`

### Install package
**Centos**
```
rpm -ivh <package name>
yum install <package name>
```
**Ubuntu**
```
dpkg -i <package name>
```

### Remove package
**Centos**
```
rpm -ev <package name>
yum remove <package name>
```
**Ubuntu**
```
apt-get autoremove --purge <package name>
```

### Remove package that ignore dependencies
`rpm -ev --nodeps <package name>`

### Clean cached data
`yum clean all`

### History
`tail -f /var/log/yum.log`

## Systemctl

### Get all services
`systemctl list-units --all`

### Get all active services
`systemctl list-units --all --state=active`

### Get all inactive services
`systemctl list-units --all --state=inactive`

### Enable service
`systemctl enable application.service`

### Disable service
`systemctl disable application.service`

### Check if service is active or inactive
`systemctl is-active application.service`

### Check if service is enable or disable
`systemctl is-enabled application.service`

### Check if service is failed or successful
`systemctl is-failed application.service`

### Check service status
`systemctl status application.service`

### Mask service
`systemctl mask application.service`

### Unmask service
`systemctl unmask application.service`

### Check if service is masked or unmasked
`systemctl list-unit-files | grep -i application.service`

### View log of systemd service
```
journalctl -u application.service

For example:
journalctl -u docker.service
```
## User Management

### Get account
`cat /etc/password | grep "<username>"`

### Lock account
```
passwd -l <username>
usermod -s /sbin/nologin <username>
```

### Unlock account
```
passwd -u <username>
usermod -s /bin/bash <username>
```

## Network

### Dump
```
tcpdump -i <interface> -s0 -n -tt -w <file>
tcpdump -i <interface> -s0 -n -tt -w <file> port <port-number>
tcpdump -i <interface> -s0 -n -tt -w <file> <protocol>
tcpdump -i <interface> -s0 -n -tt -w <file> <protocol> and port <port-number> and src <src-IP>
```
### Scan TCP Port
`telnet <remote ip> <port>`

### Scan port
`nmap -n <port> -p <remote_ip>`

### List listening socket
`netstat -tulpn`

### Check interface
`ethtool <interface>`

### Traceroute
`traceroute <IP>`

### Check DNS 
`dig @<nameserver> <domainname>`

### Check bandwidth per process
`nethogs <device>`

### Check traffic by IP, by port, get traffic rate in 2s 10s 40s
```
iftop -i <device>
Use ? to get help
```

### General statistic
`ss -s`

### Find process by port
`lsof -i :<port>`

### Find ports using by a program
`netstat -nap | grep -i <processname>`

## File system

### Format
```
mkfs.xfs -f <partition>
```

### View partition MBR
```
fdisk -l
```

### View partition GPT
```
parted -l
```

### Get all mount
```
cat /proc/mounts
```

### View process make mountpoint is busy
```
lsof <mountpoint>
```

### View automount
```
cat /etc/fstab
```

### View UUID, partition type
`blkid`

### Get block size
```
blockdev --getbsz /dev/sda1
```

### Get super block
```
dumpe2fs /dev/sda6 | grep -i superblock
```

### Check disk space
```
ncdu
df -Th
```

### Copy overwrite without confirmation
`yes | cp -rf xxx yyy`

### Search a file
`find / -iname "*name*"`

### Search in a file
`grep -r -H "text" /`

### List file according to time stamp in linux
`ls -Atrl`

### View access time, modify time, change time of file in linux
`stat <filename>`

### View .gz
`zcat test.example.com_access.log-* | less`

### Compare two files
`diff <file1> <file2>`

or
```
sum1=`md5sum <file1> | cut -d " " -f 1`
sum2=`md5sum <file2> | cut -d " " -f 1`
[ "$sum1" == "$sum2" ] && echo "equal" || echo "not equal"
```

## File Management

### Remove duplicated line
`sort <file-name> | uniq -u`

### Keep one line in duplicated line
`sort <file-name> | uniq`

### Count line
`wc -l <file-name>`

### Count line without newline
`cat <file-name> | strings | wc -l`

### Capture 100 lines in file
`sed -n '1,100p' filename > output`

### Split file into chunks 50M
`split -b 50M filename  output`

## Process Management

### Get size of memory page
```
getconf PAGE_SIZE
```

### Find D processes
`ps aux | awk '{if ($8 ~ "D") print $0}'`

### Find Z processes
`ps aux | awk '{if ($8 ~ "Z") print $0}'`

## Openssl tool

### Generate random number
`openssl rand -hex 10`

## Service Management

### Autostart service
`chkconfig iptables on`

### Autostop service
`chkconfig iptables off`

### View state service
`chkconfig --list | grep iptables`

## SSH

### Gen key
`ssh-keygen`

### Copy public key to server, default port 22
`ssh-copy-id -i path/to/public_key username@IP`

### Test ssh
`ssh username@IP -i path/to/private_key  echo "It works"`

## Date and time

### Convert unix time to GMT
`TZ=":Asia/Bangkok" date -d @1450261826`

## Crawl website

### Crawl only header
`curl -I web`

### Crawl web page
`curl -v web`

### Use GET method or POST method
```
curl -XGET web
curl -XPUT web
```

## Health Check

### Overall
```
atop
top
Use ? to get help
```

### Use atop for a long time
```
atop -w /tmp/atop.raw <interval in seconds> <repeat times>
standard file name:
/var/log/atop/atop_<YYYYMMDD>
```

### Read atop today
```
atop -r
Use b to filter time
Use t or T to go to next page | previous page 
```

### Read atop yesterday
`atop -r y`

### Read atop in a specific time
```
atop -r 20160905 -b 14:00
atop -r 20160905 -b 14:00 -e 15:00
```

### Read atop binary file
`atop -r /tmp/atop.raw`

### top specific PID
`top -p <pid1, pid2>`

## IO

### Check IO latency
`ioping <device>`

### Check IOPS
`atop`

### Check Disk IO Per process
`iotop`

## Iptables

### iptables save/restore
```
iptables-save > /tmp/iptables.rules
iptables-restore < /tmp/iptables.rules 
```

### Make iptables rule persistent
`iptables-save > /etc/sysconfig/iptables`

### Remove all iptables rules
`iptables -F`

### Show all iptables rules
`iptables -L -n -v`

### Restart iptables on Systemd
`systemctl restart firewalld`

## Ntpd

### Restart ntp.service
`systemctl restart ntp.service`

### Get list ntp server
`ntpq -pn`

### Synchronize time
`ntpd -gq`

## Environment variables

### Show all variables
`env`

### Set variable
`export variable_name=value`

### Unset variable
`unset variable_name`

### Get variable
`echo $variable_name`

## Tuning Linux

### View limit open files of current account
```
ulimit -Hn
ulimit -Sn
```

### View limit processes of current account
```
ulimit -Hu
ulimit -Su
```

### Get limit open files and processes from process
```
cat /proc/`pidof <processname>`/limits | egrep '(processes|files)'
```

### Modify limit on the fly
```
echo -n "Max processes=20:20" > /proc/`pidof <processname>`/limits
echo -n "Max open files=20:20" > /proc/`pidof <processname>`/limits
```

## Log Analysis

### Goaccess
```
goaccess -f logstash-tutorial.log -a -o report.html
Guide: http://kipalog.com/posts/Su-dung-goaccess-de-visualize-access-log-nginx-apache
```

## Sysctl

### View param
```
sysctl -a | grep -i file-max
sysctl fs.file-max
```

### Apply param
`sysctl -p`

## Kernel

### Check Huge Page
```
grep -i huge /proc/meminfo
AnonHugePages:    176128 kB
HugePages_Total:       0
HugePages_Free:        0
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:       2048 kB
HugePages_Total = 0 means huge page is not active
```

### Get Huge page
`cat /proc/sys/vm/nr_hugepages`

### 

## Others

### Measure time to complete command
`time <command>`


