## Install 
```
yum -y update && curl -fsSL https://get.docker.com/ | sh && systemctl start docker && docker run hello-world
```

## Get info
```
docker info
docker version
```

## Work with container
```
docker ps
docker ps -a
docker run -d -P --name=<container-name> <image-name> <command>
docker run --rm -it --name=<container-name> <image-name> <command>
docker exec -it <container-name> bash
docker stop <container-name>
docker start <container-name>
docker rm `docker ps -a -q`
docker rm <container-name or id>
docker rm -f <container-name or id>
docker attach <container-name>
docker logs -f <container-name>
docker port <container-name> <port>
docker top <container-name>
docker inspect <container-name>
```

## Work with images
```
docker images 
docker rmi <image-name or id>
docker rmi `docker images -q`
docker search <image-name>
docker build -t <image-name> .
docker login
docker logout
docker push <image-name>
docker pull <image-name>
docker commit -m <msg> -a <author> <container-name or id> <new-image-name>
docker tag <container-id> <image with new tag>
docker history <image-name>
docker inspect <image-name>

<image-name>:=<account|org>/<project>:<tag>
```

## Work with volume
```
docker volume ls -f dangling=true
docker volume ls
docker volume rm <vol-name>
docker volume rm `docker volume ls -f dangling=true -q`
```

## Work with network
```
docker network list
docker network inspect <network-name>
docker network disconnect <network-name> <container-name>
docker network connect <network-name> <container-name>
docker network create -d bridge my-bridge-network
```

## Uninstall
```
docker rm -f `docker ps -q -a`
docker volume rm `docker volume ls -f dangling=true -q`
systemctl stop docker.service
yum list installed | grep -i docker 
yum -y remove docker-engine.x86_64 docker-engine-selinux
rm -rf /var/lib/docker/ && rm -rf /etc/docker && rm -rf /etc/systemd/system/docker.service && rm -rf /etc/yum.repos.d/docker-* && rm -rf /etc/systemd/system/docker.service.d && rm -rf /run/docker

re-check:
find / -iname "*docker*" 
```

## Work with swarm 1.12
```
docker node ls
docker node rm <node id>
docker node rm --force <node id>
docker node ps <node id>
docker node inspect --pretty <node id>
docker node update --availability drain|active <node id>
docker node promote|demote <node id 1> <node id 2>
docker swarm init --advertise-addr <cluster manager ip>
docker swarm init --force-new-cluster --advertise-addr <cluster manager ip>
docker swarm join-token manager
docker swarm join-token --rotate manager
docker swarm join-token worker
docker swarm join-token --rotate worker
docker swarm leave
docker swarm join --token <token> <cluster manager ip>:2377
docker service create --replicas <replica-count> --name <service-name> <image-name> <command>
docker service ls
docker service inspect --pretty <service-name>
docker service ps <service-name>
docker service scale <service-name>=<replica-count>
docker service rm <service-name>
docker service update --image <new-image-name> <service-name>
```

## Work with Swarm 1.11.2
```
docker -H :4000 ps
docker -H :4000 info
```
## Log
```
journalctl -u docker.service | less
systemctl status docker.service -l
```