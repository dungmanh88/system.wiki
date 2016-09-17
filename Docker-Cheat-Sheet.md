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