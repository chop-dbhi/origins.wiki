The configuration options for Origins are defined a JSON-encoded file with zero or more of the following options.

```javascript
{
    "host": "localhost",            // Host/IP address of the service.
    "port": 5000,                   // Port to expose the service on.
    "debug": false,                 // Turn on for increased logging and error messages.
    "neo4j": {
        "host": "localhost",        // Host of the Neo4j REST endpoint.
        "port": 7474                // Port of the Neo4j REST endpoint.
    },
    "redis": {
        "host": "localhost",        // Host of the Redis server.
        "port": 6379                // Port of the Redis server.
    }
}
```

*Note, do not copy and paste this since this is technically not valid JSON due to the comments. Also these are the default values which are used without a custom configuration.*