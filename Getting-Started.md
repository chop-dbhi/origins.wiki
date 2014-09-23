The quickest and recommended way to setup Origins is using [Docker](http://www.docker.com/). Before proceeding make sure Docker is [installed](https://docs.docker.com/installation/) and working properly.

The simplest way to run an Origins service is to use [Fig](http://fig.sh) with the supplied [fig.yml](https://github.com/cbmi/origins/blob/master/fig.yml) file in the Origins repo. Of course Fig must be installed

## Using [Fig](http://fig.sh/)

A [fig.yml](https://github.com/cbmi/origins/blob/master/fig.yml) file is supplied in the Origins repository that provides all the required containers for an Origins service. Download it and run:

```bash
fig up
```

For persistence, [volumes must be mounted](https://docs.docker.com/userguide/dockervolumes/) for the `neo4j` and `redis` containers. The `/neo4j/data` and `/neo4j/conf` directories can be mounted for persistence and an alternate set of configuration files (optional).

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

Once everything has started up, confirm the root endpoint is accessible:

```bash
curl http://localhost:5000
```

For Mac OS X users using boot2docker, do:

```bash
curl http://$(boot2docker ip 2> /dev/null):5000
```

This will produce a condensed JSON output that looks something like this:

```javascript
{"links": {"trends": {"href": "http://localhost:5000/trends/"}, "edge": {"href": "http://localhost:5000/edges/{uuid}/"}, "relationship": {"href": "http://localhost:5000/relationships/{uuid}/"}, "components": {"href": "http://localhost:5000/components/"}, "relationships": {"href": "http://localhost:5000/relationships/"}, "collection": {"href": "http://localhost:5000/collections/{uuid}/"}, "self": {"href": "http://localhost:5000/"}, "resources": {"href": "http://localhost:5000/resources/"}, "collections": {"href": "http://localhost:5000/collections/"}, "search": {"href": "http://localhost:5000/search/"}, "resource": {"href": "http://localhost:5000/resources/{uuid}/"}, "component": {"href": "http://localhost:5000/components/{uuid}/"}, "edges": {"href": "http://localhost:5000/edges/"}, "nodes": {"href": "http://localhost:5000/nodes/"}, "node": {"href": "http://localhost:5000/nodes/{uuid}/"}}, "title": "Origins API", "version": 1.0}
```

### Docker Commands

In case you do not want to use Fig, below are bare Docker commands:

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

Again, for persistence, use the `--volumes` flag to attach volumes from the host.

## Web Client

Origins is a REST service so it can be a tad cumbersome for browsing around the data. The [Origins Client](https://github.com/cbmi/origins-client) is a static HTML and JavaScript Web client for interacting with the Origins service.

The easiest way to run the client is (you guessed it) a container! The below command will start an nginx server serving up the files on port 8080.

```bash
docker run -p 8080:80 bruth/origins-client
```

Open your browser to http://localhost:8080. *Note, by default it expects the Origins service to be served up at http://localhost:5000 which is the default port used above.*

For more information and configuration options (and help for Mac OS X users using boot2docker) go to the [Origins Client Docker page](https://registry.hub.docker.com/u/bruth/origins-client/).