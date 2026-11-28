# Docker Cheatsheet

One line per command, in my own words. Added as I learn them.

## Lab cleanup
```sh
# remove everything the labs created (only items labeled learn-docker)
docker rm -f $(docker ps -aq --filter label=learn-docker) 2>/dev/null
docker volume rm $(docker volume ls -q --filter label=learn-docker) 2>/dev/null
docker network rm $(docker network ls -q --filter label=learn-docker) 2>/dev/null
docker rmi $(docker images -q --filter label=learn-docker) 2>/dev/null
```

## Containers

## Images & Dockerfile

## Volumes & mounts

## Networks & Compose

## Registry

## Security & supply chain

## Sandboxes
