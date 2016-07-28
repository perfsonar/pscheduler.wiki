This page describes how to build a Docker container that runs a self-contained instance of pScheduler.

It's mostly notes, so don't take it as gospel.

The host system must be CentOS 7 or later.

The container must be in a 

## System preparation

```
# Configure the Docker repo
tee /etc/yum.repos.d/docker.repo <<-'EOF'
[dockerrepo]
name=Docker Repository
baseurl=https://yum.dockerproject.org/repo/main/centos/$releasever/
enabled=1
gpgcheck=1
gpgkey=https://yum.dockerproject.org/gpg
EOF

# Install Docker
yum -y install docker-engine

# Start the daemon
systemctl enable docker.service
service docker start

# Test it
docker run hello-world
```

## Building the Container

```
# Grab CentOS 6.  Don't use 7; DBus is a hassle.
docker pull centos:6

# Start a container with a shell
docker run -t -i centos:6 /bin/bash

# Inside the container:

yum -y install git
git clone https://github.com/perfsonar/pscheduler.git

cd pscheduler

sed -i -e 's/^ADD_BACKPLANE_HOSTS/#ADD_BACKPLANE_HOSTS/' scripts/system-prep
./scripts/system-prep

make


```

## Build, tag and push:
```
docker build -t perfsonar/pscheduler-demo:$(date +%Y%m%d) .
docker tag perfsonar/pscheduler-demo:$(date +%Y%m%d) perfsonar/pscheduler-demo:latest
docker push perfsonar/pscheduler-demo:$(date +%Y%m%d)
docker push perfsonar/pscheduler-demo:latest
```
