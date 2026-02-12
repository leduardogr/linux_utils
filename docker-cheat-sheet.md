================================================================================
                         DOCKER COMMAND CHEATSHEET
================================================================================

CONTAINER BASICS
----------------
docker run image                Run container
docker run -d image             Run detached (background)
docker run -it image bash       Run interactive with terminal
docker run --name myname image  Run with custom name
docker run -p 8080:80 image     Map port (host:container)
docker run -v /host:/container image  Mount volume
docker run --rm image           Auto-remove after exit
docker run -e VAR=value image   Set environment variable
docker run --network net image  Attach to network

docker ps                       List running containers
docker ps -a                    List all containers
docker start container          Start stopped container
docker stop container           Stop container
docker restart container        Restart container
docker pause container          Pause container
docker unpause container        Unpause container
docker kill container           Force stop container
docker rm container             Remove container
docker rm -f container          Force remove running container
docker rm $(docker ps -aq)      Remove all containers

CONTAINER INTERACTION
---------------------
docker exec -it container bash  Execute command in container
docker exec container command   Run command in container
docker attach container         Attach to running container
docker logs container           View container logs
docker logs -f container        Follow logs (tail)
docker logs --tail 100 container Last 100 lines
docker logs --since 1h container Logs from last hour
docker cp container:/path /host Copy from container
docker cp /host container:/path Copy to container
docker inspect container        Container details (JSON)
docker stats                    Live resource usage
docker stats container          Stats for specific container
docker top container            Running processes
docker port container           Port mappings

IMAGES
------
docker images                   List images
docker pull image:tag           Download image
docker push image:tag           Upload image
docker build -t name:tag .      Build from Dockerfile
docker build -f Dockerfile.dev . Build with specific Dockerfile
docker tag source target        Tag image
docker rmi image                Remove image
docker rmi -f image             Force remove image
docker rmi $(docker images -q)  Remove all images
docker save image > file.tar    Export image
docker load < file.tar          Import image
docker history image            Image layers
docker inspect image            Image details

DOCKERFILE COMMANDS
-------------------
FROM image:tag                  Base image
RUN command                     Execute command
CMD ["executable","param"]      Default command
ENTRYPOINT ["executable"]       Container entry point
COPY source dest                Copy files
ADD source dest                 Copy (supports URLs, tar)
WORKDIR /path                   Set working directory
ENV VAR=value                   Environment variable
EXPOSE 8080                     Document port
VOLUME /data                    Create mount point
USER username                   Set user
ARG name=default                Build argument
LABEL key=value                 Add metadata
HEALTHCHECK CMD command         Health check

VOLUMES
-------
docker volume create vol        Create volume
docker volume ls                List volumes
docker volume inspect vol       Volume details
docker volume rm vol            Remove volume
docker volume prune             Remove unused volumes
docker run -v vol:/path image   Mount named volume
docker run -v /host:/container image Bind mount

NETWORKS
--------
docker network create net       Create network
docker network ls               List networks
docker network inspect net      Network details
docker network connect net cont Connect container to network
docker network disconnect net cont Disconnect from network
docker network rm net           Remove network
docker network prune            Remove unused networks

DOCKER COMPOSE
--------------
docker-compose up               Start services
docker-compose up -d            Start detached
docker-compose down             Stop and remove
docker-compose down -v          Stop and remove volumes
docker-compose start            Start existing
docker-compose stop             Stop services
docker-compose restart          Restart services
docker-compose ps               List containers
docker-compose logs             View logs
docker-compose logs -f          Follow logs
docker-compose build            Build/rebuild services
docker-compose pull             Pull service images
docker-compose exec service cmd Run command in service
docker-compose run service cmd  Run one-off command
docker-compose config           Validate compose file

DOCKER COMPOSE FILE (docker-compose.yml)
----------------------------------------
version: '3.8'
services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html
    environment:
      - ENV_VAR=value
    networks:
      - mynet
    depends_on:
      - db
  db:
    image: postgres:13
    environment:
      POSTGRES_PASSWORD: pass
    volumes:
      - dbdata:/var/lib/postgresql/data
volumes:
  dbdata:
networks:
  mynet:

SYSTEM & CLEANUP
----------------
docker system df                Disk usage
docker system prune             Remove unused data
docker system prune -a          Remove all unused data
docker system prune --volumes   Include volumes
docker container prune          Remove stopped containers
docker image prune              Remove dangling images
docker image prune -a           Remove unused images
docker volume prune             Remove unused volumes
docker network prune            Remove unused networks

REGISTRY & HUB
--------------
docker login                    Login to registry
docker logout                   Logout from registry
docker search term              Search Docker Hub
docker pull user/image:tag      Pull from user repo
docker push user/image:tag      Push to user repo
docker tag image user/image:tag Tag for push

CONTAINER EXPORT/IMPORT
-----------------------
docker export container > file.tar Export container filesystem
docker import file.tar image:tag   Import as image
docker commit container image:tag  Create image from container
docker save -o file.tar image      Save image to tar
docker load -i file.tar            Load image from tar

USEFUL RUN OPTIONS
------------------
-d                      Detached mode
-it                     Interactive + TTY
--rm                    Auto-remove on exit
--name myname           Custom name
-p 8080:80              Port mapping
-P                      Publish all exposed ports
-v vol:/path            Named volume
-v /host:/cont          Bind mount
-e VAR=val              Environment variable
--env-file file         Load env from file
--network net           Connect to network
--link container        Link containers (legacy)
--restart always        Restart policy
--memory 512m           Memory limit
--cpus 2                CPU limit
--user 1000:1000        Run as user:group
-w /path                Working directory
--privileged            Privileged mode
--cap-add CAP           Add capability
--device /dev/sda       Add device

INSPECT & DEBUG
---------------
docker inspect container        Full details (JSON)
docker inspect -f '{{.State}}' cont Specific field
docker logs --tail 50 container Last 50 log lines
docker stats --no-stream        One-time stats snapshot
docker top container            Process list
docker diff container           Filesystem changes
docker events                   Real-time events
docker events --filter type=container Filter events
docker port container           Port bindings
docker exec -it container sh    Shell access

MULTI-STAGE BUILDS
------------------
FROM golang:1.20 AS builder
WORKDIR /app
COPY . .
RUN go build -o main

FROM alpine:latest
COPY --from=builder /app/main /
CMD ["/main"]

HEALTH CHECKS
-------------
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost/ || exit 1

docker inspect --format='{{.State.Health}}' cont

NETWORKING MODES
----------------
--network bridge        Default bridge
--network host          Host networking
--network none          No networking
--network container:id  Share network with container

BUILD CACHE
-----------
docker build --no-cache -t image .   Build without cache
docker builder prune                 Clear build cache
docker build --pull -t image .       Pull new base image

SWARM (ORCHESTRATION)
---------------------
docker swarm init               Initialize swarm
docker swarm join               Join swarm
docker service create           Create service
docker service ls               List services
docker service ps service       Service tasks
docker service scale svc=5      Scale service
docker service update           Update service
docker stack deploy -c file stack Deploy stack
docker stack ls                 List stacks
docker stack rm stack           Remove stack

USEFUL COMMANDS
---------------
docker --version                Docker version
docker info                     System information
docker version                  Detailed version
docker context ls               List contexts
docker context use context      Switch context

COMMON IMAGES
-------------
alpine                          Minimal Linux (5MB)
ubuntu                          Ubuntu Linux
nginx                           Web server
node                            Node.js runtime
python                          Python runtime
postgres                        PostgreSQL database
mysql                           MySQL database
redis                           Redis cache
mongo                           MongoDB database
elasticsearch                   Elasticsearch

TROUBLESHOOTING
---------------
Cannot connect to daemon:
  sudo systemctl start docker
  sudo usermod -aG docker $USER (logout/login)

Port already in use:
  docker ps -a (find container using port)
  Change port mapping -p 8081:80

Out of disk space:
  docker system prune -a --volumes

Container won't stop:
  docker kill container
  docker rm -f container

Permission denied:
  Add user to docker group
  Use sudo (not recommended)

BEST PRACTICES
--------------
- Use .dockerignore file
- Minimize layers (combine RUN commands)
- Use specific image tags (not :latest)
- Multi-stage builds for smaller images
- Use alpine base images when possible
- Don't run as root (USER directive)
- Clean up in same RUN layer
- Use COPY instead of ADD
- Leverage build cache (order matters)
- Health checks for production

SECURITY
--------
docker scan image               Scan for vulnerabilities
docker trust sign image         Sign image
--read-only                     Read-only filesystem
--security-opt no-new-privileges Drop privileges
--cap-drop ALL                  Drop all capabilities
--cap-add NET_BIND_SERVICE      Add specific capability

================================================================================
