The quickest and recommended way to setup Origins is using [Docker](http://www.docker.com/). Before proceeding make sure Docker is [installed](https://docs.docker.com/installation/) and working properly.

The simplest way to run an Origins service is to use [Fig](http://fig.sh) with the supplied [fig.yml](https://github.com/cbmi/origins/blob/master/fig.yml) file in the Origins repo. Of course Fig must be installed

## Using [Fig](http://fig.sh/)

A [fig.yml](https://github.com/cbmi/origins/blob/master/fig.yml) file is supplied in the Origins repository that uses the above configuration. Download it and run:

```bash
fig up
```

For persistence, [volumes must be mounted](https://docs.docker.com/userguide/dockervolumes/) for the `neo4j` and `redis` containers. The `/neo4j/data` and `/neo4j/conf` directories can be mounted for persistence and an alternate set of configuration files.

```yaml
- volumes:
    - /host/neo4j/data:/neo4j/data
    - /host/neo4j/conf:/neo4j/conf
```

Likewise, the `/data` directory can be mounted for the `redis` container:

```yaml
- volumes:
    - /host/redis/data:/data
```

## Docker Run Commands

The equivalent Docker commands to the above mentioned Fig file are below:

```bash
# Redis
docker run --name redis \
           --detach \
           dockerfile/redis

# Neo4j; pre-configured for Origins
docker run --name neo4j \
           --detach \
           --privileged \
           bruth/origins-neo4j

# Origins service; linked to Neo4j and Redis
docker run --name origins \
           --publish 5000:5000 \
           --link neo4j:neo4j \
           --link redis:redis \
           bruth/origins
           serve

# Origins events daemon
docker run --name events \
           --link redis:redis \
           bruth/origins \
           events
```

Again, for persistence, use the `--volumes` flag to declare the volumes to be mounted from the host.