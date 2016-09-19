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

### View log of systemd service
```
journalctl -u <unit name>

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

## File system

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

### Remove all iptables rules
`iptables -F`

### Show all iptables rules
`iptables -L -n -v`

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
## Others

### Measure time to complete command
`time <command>`