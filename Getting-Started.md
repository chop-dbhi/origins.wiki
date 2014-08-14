The quickest and recommended way to setup Origins is using [Docker](http://www.docker.com/). Before proceeding make sure Docker is [installed](https://docs.docker.com/installation/) and working properly.

## Docker Run Commands

```bash
# Redis
docker run --name redis \
           --detach \
           --volume /redis:/data \
           dockerfile/redis

# Neo4j; pre-configured for Origins
docker run --name neo4j \
           --detach \
           --privileged \
           --volume /neo4j:/neo4j/data \
           bruth/origins-neo4j

# Origins service; linked to Neo4j and Redis
docker run --name origins \
           --publish 5000:5000 \
           --link neo4j:neo4j \
           --link redis:redis \
           --env ORIGINS_NEO4J_HOST=neo4j \
           --env ORIGINS_REDIS_HOST=redis \
           bruth/origins
```