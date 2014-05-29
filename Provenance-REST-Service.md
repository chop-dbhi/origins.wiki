## Overview

RESTful service layer on top of the [[Provenance Graph]] providing additional structure for organizing objects in repositories and creating user accounts.

- [Users](#users)
- [Repositories](#repositories)

---

## Users

### Create user

```bash
curl -x POST /api/users/ \
     -H "Content-Type: application/json" \
     -d '{"email": "bob@acme.com", "username": "bob"}'
```

**Request**

- `email` - email address of account
- `username` - username of account (also treated as relative namespace)

**Responses**

- 200 OK
    - `message` - email verification link has been sent
- 409 Conflict
    - `message` - email address already registered or username conflict

### Verify user

```bash
curl -X GET /api/verify/users/abc123/
```

**Responses**

- 200 OK
    - `token` - API token to authenticate requests. This is required in all subsequent requests.
- 404 Not Found

### Create token

Creates a new token associated with the account. This is useful for setting up repeatable processes that relies on the user's permissions.

```bash
curl -X POST /api/tokens/ \
     -H "Api-Token: def456" \
     -H "Content-Type: application/json" \
     -d '{"name": "service"}'
```

**Request**

- `name` - A unique name for the token

**Responses**

- 200 OK
    - `token` - created API token
- 409 Conflict
    - `message` - token with label already exists

## Repositories

### Create repository

```bash
curl -X POST /api/users/bob/repos/ \
     -H "Api-Token: def456" \
     -H "Content-Type: application/json" \
     -d '{"name": "papers"}'
```

**Request**

- `name` - Repository name

**Responses**

- 200 OK
- 409 Conflict
    - `message` - Repository with that name already exists

### Import data into repository

```bash
curl -X POST /api/users/bob/repos/papers/ \
     -H "Api-Token: def456" \
     -H "Content-Type: application/json" \
     -d @data.json
```

**Responses**

- 200 OK