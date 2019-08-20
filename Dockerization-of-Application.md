Welcome to the microservices wiki!

## Install Docker CE from 
## Install Docker-Compose from https://docs.docker.com/compose/install/
Run docker image by using docker-compose:
`docker-compose -f docker/common/docker-compose.yml up -d`
# Here’s a List of Docker Commands
* docker run – Runs a command in a new container.
* docker start – Starts one or more stopped containers
* docker stop – Stops one or more running containers
* docker build – Builds an image form a Docker file
* docker pull – Pulls an image or a repository from a registry
* docker push – Pushes an image or a repository to a registry
* docker export – Exports a container’s filesystem as a tar archive
* docker exec – Runs a command in a run-time container
* docker search – Searches the Docker Hub for images
* docker attach – Attaches to a running container
* docker commit – Creates a new image from a container’s changes
# Check out the complete list of commands in the Docker documentation - `https://docs.docker.com/engine/reference/commandline/docker/`

Remove container - docker container rm -f -v myapp_web_1 myapp_db_1 ...
