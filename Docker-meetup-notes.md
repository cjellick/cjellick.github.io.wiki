These are notes I used to give a interactive/hands-on talk at the Phoenix Docker meetup.

I borrowed heavily from the Docker user's guide and other documentation on docker.com. Specifice references at the bottom.

***Disclaimer***: These were just the personal notes I used to work through the demo. They don't provide the full context given in the talk. Also, much of what you see here can also be found in the Docker documentation and tutorials. If you are working through these examples, consider also looking at those resources as well. I like to the ones I used most at the bottom.

## Ports

### Start a basic container running a python web app
```
docker run --detach --publish-all training/webapp python app.py
docker ps -a
docker port _name_
docker inspect _name_ | jq '.'
docker exec -it _name_ /bin/bash
ip addr show # Just to see what interfaces are configured
```
Publish all? How did it know what to publish? 

It publishes all *exposed* ports:
- https://github.com/docker-training/webapp/blob/master/Dockerfile

What is publishing doing? NATing:
```
dmachine ssh # boot2docker ssh
sudo iptables -L -n -t nat
```

### Same basic idea. No dockerfile magic. Two steps: create and start
```
docker create --tty --expose=6000 --publish=39999:6000 ubuntu netcat -l -p 6000
docker start --attach --interactive _name_
# In a new terminal:
dmachine ip
telnet _ip_ 39999
```

### And to show/prove UDP:
```
docker run -it --expose=6000/udp --publish=39998:6000/udp ubuntu netcat -u -l -p 6000
nc -u _ip_ 39998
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
They match!

Start a container using another container's network:
```
docker run -it --net="container:_name_" ubuntu /bin/bash
# Go checkout host network
netcat -l -p 5000 # Fail because the container sharing this containers network ns is already listening on that port
```
Ok, for completeness, none:
```
docker run -it --net="none" ubuntu /bin/bash
ip addr show
# Just loop back. Also, no veth plugged into bridge.
```

## Links

Description from the Docker documenation:
> Docker also has a linking system that allows you to link multiple containers together and send connection information from one to another. When containers are linked, information about a source container can be sent to a recipient container. This allows the recipient to see selected data describing aspects of the source container.

Here's a simple linking example:
```
docker run -d --name db training/postgres
docker run -d -P --name web --link db:db training/webapp python app.py
docker inspect web | jq '.'
docker inspect -f "{{ .HostConfig.Links }}" web
```
What's it do?
* Allows target container (web) to acces connection information about the source (db).
* Creates a secure tunnel between containers without exposing ports

How's it do it?
* Environment variables
* Updating /etc/hosts
* iptables rules
```
docker exec -it web /bin/bash
printenv | grep DB
cat /etc/hosts
mount | grep etc
apt-get install -yqq inetutils-ping
ping db
```
Specifies a set of envinronment variables for each port *exposed* in the target container. Quoting the Docker documentation, more or less:
* ```<alias>_NAME```: specifies the alias for each link provide via ```--link```
* ```<name>_PORT_<port>_<protocol>``` will contain a URL reference to the port. Where <name> is the alias name specified in the --link parameter (e.g. webdb), <port> is the port number being exposed, and <protocol> is either TCP or UDP. The format of the URL will be: <protocol>://<container_ip_address>:<port> (e.g. tcp://172.17.0.82:8080). This URL will then be split into the following 3 environment variables for convenience:
* ```<name>_PORT_<port>_<protocol>_ADDR``` will contain just the IP address from the URL (e.g. WEBDB_PORT_8080_TCP_ADDR=172.17.0.82).
* ```<name>_PORT_<port>_<protocol>_PORT``` will contain just the port number from the URL (e.g. WEBDB_PORT_8080_TCP_PORT=8080).
* ```<name>_PORT_<port>_<protocol>_PROTO``` will contain just the protocol from the URL (e.g. WEBDB_PORT_8080_TCP_PROTO=tcp).
* ```<alias>_PORT``` will contain the URL of the first exposed port of the source container. 

And docker manages updating IPs:
```
docker restart db
docker exec -it web cat /etc/hosts
```

Let's simplify and see it working via our netcat telnet example
A little behind the scenes action. In new terminal:
```
dmachine ssh # boot2docker ssh
sudo iptables -L -n
```

Create a backend server listening on a port
```
docker run -it --expose=6000 --name listener ubuntu netcat -l -p 6000
```

Back on the host, run ```sudo iptables -L -n``` again. Should see no change.

Create a container that needs to contect to the backend server
```
docker run -it --link listener:server ubuntu /bin/bash
printenv | grep SERVER
cat /etc/hosts
apt-get install -y telnet
telnet server $SERVER_PORT_6000_TCP_PORT
```

Back on the host, run ```sudo iptables -L -n``` again. RULES! (specific to the link)

## Random
Random notes from various pages in the Docker documentation that I want to have on hand:

A note about configuring DNS:
 > How can Docker supply each container with a hostname and DNS configuration, without having to build a custom image with the hostname written inside? Its trick is to overlay three crucial /etc files inside the container with virtual files where it can write fresh information. You can see this by running mount inside a container:
mount
 > 
 >  see etc host stuff
 > 
 > This arrangement allows Docker to do clever things like keep resolv.conf up to date across all containers when the host machine receives new configuration over DHCP later.
 > 
 > -h HOSTNAME or --hostname=HOSTNAME — sets the hostname by which the container knows itself. This is written into /etc/hostname, into /etc/hosts as the name of the container's host-facing IP address, and is the name that /bin/bash inside the container will display inside its prompt. But the hostname is not easy to see from outside the container. It will not appear in docker ps nor in the /etc/hosts file of any other container.

### Utility comands
export DOCKER_HOST=$(dmachine url) DOCKER_AUTH=identity
dmachine ip

### References
* https://docs.docker.com/userguide/dockerlinks/
* https://docs.docker.com/articles/networking/
* https://docs.docker.com/reference/api/docker_remote_api_v1.16/