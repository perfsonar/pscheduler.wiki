This page describes how to build a Docker container that runs a self-contained instance of pScheduler.

This requires a 64-bit Linux system with the 3.x kernel and Docker installed and running.

## Build, Tag and Push

Do this in a temporary directory.

```
curl -s -O https://raw.githubusercontent.com/perfsonar/pscheduler/master/scripts/docker/Dockerfile
docker build -t perfsonar/pscheduler-demo:$(date +%Y%m%d) .
docker tag perfsonar/pscheduler-demo:$(date +%Y%m%d) perfsonar/pscheduler-demo:latest
docker login
docker push perfsonar/pscheduler-demo:$(date +%Y%m%d)
docker push perfsonar/pscheduler-demo:latest
rm -f Dockerfile
```
