**This document is a work-in-progress and may not correctly reflect the state of the service.**

This document describes the resources that make up Origins [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) Web service. If you have any problems with examples or there are errors in the documentation, please [open an issue](https://github.com/cbmi/origins/issues/) or a pull request with the proposed fix.

- [Hypermedia](#hypermedia)
- [Pagination](#pagination)
- [Root Endpoint](#root-endpoint)
- [Resources](#resources)

## Hypermedia

All resources contain a `_links` object containing a link to itself and to other resources. All URLs are in the [RFC 6570 URI template](http://tools.ietf.org/html/rfc6570) format. These are provided by the service so that API clients do not need to construct URLs manually. It is highly recommended that API clients use these which will make future changes to the API more transparent.


```
GET /resources/?query=origins
```

```javascript
"_links": {
    "self": {
        "href": "http://example.com/resources/?query=origins",
        "rel": "self"
    },
    ...
}
```

## Pagination

Collection-based resources that return multiple items are paginated. The structure is as follows:

```javascript
{
    "paging": {
        "count": 140,
        "page": 1,
        "limit": 30,
        "page_count": 5
    },
    "items": [
        ...
    ],

    ...
}
```

Links to other pages are provided in `_links` object:

```javascript
    "_links": {
        "next": {
            "href": "http://example.com/resources/?page=2&limit=30",
            "rel": "next"
        },
        "first": {
            "href": "http://example.com/resources/?page=1&limit=30",
            "rel": "first"
        },
        "last": {
            "href": "http://example.com/resources/?page=5&limit=30",
            "rel": "last"
        },
        ...
    },
    ...
```

In addition, the [`Link` header](http://tools.ietf.org/html/rfc5988) is populated with above links to provide a header-based representation for HEAD requests.


**Parameters**

Name|Type|Description
----|----|-----------
`page`|`integer`|The page number of items for the resource.
`limit`|`integer`|The number of maximum number of items per page. Default is 30, maximum is 100.

## Root Endpoint

The root endpoint of the service returns links to all top-level resources and [URI templates](http://tools.ietf.org/html/rfc6570).

```
curl http://localhost:5000

{
    "version": 1.0,
    "title": "Origins Service API",
    "_links": {
        "relationship": {
            "href": "http://localhost:5000/relationships/{uuid}/"
        },
        "components": {
            "href": "http://localhost:5000/components/"
        },
        "resource": {
            "href": "http://localhost:5000/resources/{uuid}/"
        },
        "component": {
            "href": "http://localhost:5000/components/{uuid}/"
        },
        "trends": {
            "href": "http://localhost:5000/trends/"
        },
        "relationships": {
            "href": "http://localhost:5000/relationships/"
        },
        "collection": {
            "href": "http://localhost:5000/collections/{uuid}/"
        },
        "resources": {
            "href": "http://localhost:5000/resources/"
        },
        "collections": {
            "href": "http://localhost:5000/collections/"
        }
    }
}
```

## Resources

#### Get all resources

Returns a paginated list of resources.

```
GET /resources/
```

**Parameters**

Name|Type|Description
----|----|-----------
`query`|`string`|Free-text search string that filters the resources by label and description.
`type`|`string`|Filters resources by their declared type. Supplying this parameter multiple times is *inclusive*.

**Response**

```javascript
{
    "_links": { ... },
    "paging": { ... },
    "items": [
        {
            "uuid": "abc123",
            "name": "Example",
            "description": null
        },
        ...
    ]
}
```

#### Create a new resource

Creates a new resource. If the optional `id` is supplied and conflicts with another resource, this is an error.

```
POST /resources/
```

**Data**

Name|Type|Description|Notes
----|----|-----------|-----
`name`|`string`|The name of the resource|Required
`type`|`string`|The type or classification of this resource, e.g. Document or Database.|Required
`description`|`string`|The summary or description of the resource
`id`|`string` or `integer`|A user-defined ID that can be used as an alternate identifier to the auto-generated UUID.

**Example**

```javascript
{
    "name": "Origins",
    "type": "Service",
    "description": "Origins is a service for building information dependency graphs across your data, systems, and operations."
}
```

### Get a single resource

Returns a single resource by it's UUID.

```
GET /resources/{uuid}/
```

**Example**

```javascript
{
    "uuid": "abc123",
    "name": "Origins",
    "type": "Service",
    "description": "Origins is a service for building information dependency graphs across your data, systems, and operations.",
    "_links": { ... },
}
```

#### Update a resource

Updates the full representation of the resource.

```
PUT /resources/{uuid}/
```

```javascript
{
    "name": "Origins",
    "type": "REST Service",
    "description": "Origins is a service for building information dependency graphs across your data, systems, and operations."
}
```

#### Patch a resource

Updates a portion of the resource.

```
PATCH /resources/{uuid}/
```

```javascript
{
    "name": "Origins Service"
}
```
