## Overview

RESTful service layer on top of the [[Provenance Graph]].

- [Accounts](#accounts)
- [Namespaces](#namespaces)
- [Repositories](#repositories)

---

## Accounts

### Create account

```bash
curl -x POST /api/accounts/ \
     -H "Content-Type: application/json" \
     -d '{"email": "bob@acme.com", "namespace": "bob"}'
```

**Request**

- `email` - email address of account
- `namespace` - default namespace for account

**Responses**

- 200 OK
    - `message` - email verification link has been emailed
- 409 Conflict
    - `message` - email address already registered or namespace taken

**Verify account**

```bash
curl -X GET /api/accounts/verify/abc123/
```

**Responses**

- 200 OK
    - `token` - API token to authenticate requests
- 404 Not Found

### Create token

```bash
curl -X POST /api/tokens/ \
     -H "Api-Token: def456" \
     -H "Content-Type: application/json" \
     -d '{"label": "service"}'
```

**Request**

- `label` - A unique label for the token

**Responses**

- 200 OK
    - `token` - created API token
- 409 Conflict
    - `message` - token with label already exists

## Namespaces

### Create namespace

```bash
curl -X POST /api/namespaces/ \
     -H "Api-Token: def456" \
     -H "Content-Type: application/json" \
     -d '{"name": "acme"}'
```

**Request**

- `name` - Unique name of namespace
- `public` - Boolean if the namespace will be publicly visible (default to `true`). 

**Responses**

- 200 OK
- 409 Conflict
    - `message` - namespace already exists

## Repositories

### Create repository

```bash
curl -X POST /api/namespaces/acme/repos/ \
     -H "Api-Token: def456" \
     -H "Content-Type: application/json" \
     -d '{"name": "products"}'
```

**Request**

- `name` - Repository name
- `description` - Description

**Responses**

- 200 OK
- 409 Conflict
    - `message` - Repository with that name already exists

### Import data into repository

```bash
curl -X POST /api/namespaces/acme/repos/products/ \
     -H "Api-Token: def456" \
     -H "Content-Type: application/json" \
     -d @data.json
```

**Responses**

- 200 OK