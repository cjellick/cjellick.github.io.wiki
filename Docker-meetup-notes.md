Borrowed heavily from the Docker user's guide and other documenation on docker.com

## Ports

### Start a basic container running a python web app
```
docker run --detach --publish-all training/webapp python app.py
docker ps -a
docker port _name_
docker inspect _name_ | jq '.'
docker port _name_
docker exec -it _name_ /bin/bash
ip addr show
```
Publish all???: https://github.com/docker-training/webapp/blob/master/Dockerfile


### Same basic idea. No dockerfile magic. Two steps: create and start
```
docker create --tty --expose=6000 --publish=39999:6000 ubuntu netcat -l -p 6000
docker start --attach --interactive _name_
```

### And to show/prove UDP:
```
docker create --tty --expose=6000/udp --publish=39999:6000/udp ubuntu netcat -u -l -p 6000
nc -u _ip_ 39999
```

### Back to the easy web app example
```
docker run -d -p 49999:5000 training/webapp python app.py
curl http://_ip_:49999
```
A little more configuration. Only bind to a particular interface on the host
```
docker run -d -p 127.0.0.1:49998:5000 training/webapp python app.py
curl http://_ip_:49998 # Fail whale
dmachine ssh
curl http://127.0.0.1:49998 # Much success
```
### Related: specific interface, dynamic port:
```
docker run -d -p 127.0.0.1::5000 training/webapp python app.py
```

## Networking
Current options:
* bridge
* none
* container:<name|id>
* host

### What kind of network were we doing?
Default: Bridge

### Quickly play with host and container neworking
On host:
```
dmachine ssh
ip addr show
```
In a container with host net:
```
docker run -it --net="host" --name hostnet ubuntu /bin/bash
ip addr show
```
Start a container using another container's network:
```
docker run -it --net="container:_name_" ubuntu /bin/bash
# Go checkout host network
netcat -l -p 5000 # Fail
```
Ok, for completeness, none:
```
docker run -it --net="none" ubuntu /bin/bash
ip addr show
# Just loop back. Also, no veth plugged into bridge.
```

---------------

## Random
Random notes from various pages in the Docker documentation that I want to have on hand:


### Configuring DNS
 > How can Docker supply each container with a hostname and DNS configuration, without having to build a custom image with the hostname written inside? Its trick is to overlay three crucial /etc files inside the container with virtual files where it can write fresh information. You can see this by running mount inside a container:
mount
 > 
 >  see etc host stuff
 > 
 > This arrangement allows Docker to do clever things like keep resolv.conf up to date across all containers when the host machine receives new configuration over DHCP later.
 > 
 > -h HOSTNAME or --hostname=HOSTNAME — sets the hostname by which the container knows itself. This is written into /etc/hostname, into /etc/hosts as the name of the container's host-facing IP address, and is the name that /bin/bash inside the container will display inside its prompt. But the hostname is not easy to see from outside the container. It will not appear in docker ps nor in the /etc/hosts file of any other container.

## Links




### Utility comands
export DOCKER_HOST=$(dmachine url) DOCKER_AUTH=identity
dmachine ip

