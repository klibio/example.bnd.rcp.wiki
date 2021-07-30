# Build
```bash
#!/bin/bash
DATE=$(date +'%Y.%m.%d-%H.%M.%S')
IMAGE="klibio/example.bnd.rcp"
docker build \
  --no-cache \
  --progress=plain \
  --build-arg BUILD_DATE=${DATE} \
  --build-arg VCS_REF=$(git rev-list -1 HEAD) \
  . -t "$IMAGE:$DATE" -t "${IMAGE}:latest"

# powershell
set-variable -name BUILD_DATE -value $(Get-Date -UFormat +'%Y-%m-%dT%H:%M:%SZ')
set-variable -name IMAGE -value "klibio/example.bnd.rcp"
docker build `
  --no-cache `
  --progress=plain `
  --build-arg BUILD_DATE=$BUILD_DATE `
  --build-arg VCS_REF=$(git rev-list -1 HEAD) `
  -t ${IMAGE}:latest . 
```

## Usage

To use a prepared container which includes all of the example projects and a GUI inside the browser execute the following snippet as script or command.

```bash

#!/bin/bash
docker container run -d \
  -p 5800:5800/tcp \
  klibio/example.bnd.rcp

# powershell
docker container run -d `
  -p 5800:5800/tcp `
  klibio/example.bnd.rcp
```

Please note, that due to Docker Hubs maximum duration of images there might not be a latest image available. Visit the [docker hub repository](https://hub.docker.com/repository/docker/klibio/example.bnd.rcp) or simply build the project yourself.

## What docker is used for

This aims at providing some help to understand the Dockerfile in this repository.
First we build the example projects with Gradle, specifically for unix based systems. The repository also includes MacOS and Windows bndrun files to export for different operating systems. Secondly a container is used to build a noVNC instance based on [this](https://www.digitalocean.com/community/tutorials/how-to-remotely-access-gui-applications-using-docker-and-caddy-on-debian-9) guide which is used to transmit the display of a network machine (in our instance, this will be our docker container) to our local machine.
The main container is based on the Debian OS, for which lightweight images are available. For the configuration of the X11 server and supervisor please refer to the guide mentioned above.

Lastly, Java is added. From our test image the applications can be started by right clicking the black background box. This will open a context menu that includes all of the example projects and some debugging tools. 