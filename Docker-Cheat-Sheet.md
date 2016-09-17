## Install 
```
yum -y update && curl -fsSL https://get.docker.com/ | sh && systemctl start docker && docker run hello-world
```

## Get info
```
docker info
docker --version
docker images
docker ps
docker network list
docker search <image-name>
```

## Uninstall
```
rm -f `docker ps -q -a`
systemctl stop docker
yum list installed | grep -i docker 
yum -y remove docker-engine.x86_64 docker-engine-selinux
rm -rf /var/lib/docker/ && rm -rf /etc/docker && rm -rf /etc/systemd/system/docker.service && rm -rf /etc/yum.repos.d/docker-* && rm -rf /etc/systemd/system/docker.service.d && rm -rf /run/docker

re-check:
find / -iname "*docker*" 
```