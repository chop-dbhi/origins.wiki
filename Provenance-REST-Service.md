## Overview

RESTful service layer on top of the [[Provenance Graph]] providing additional structure for organizing objects in repositories and creating user accounts.

- [Users](#users)
- [Repositories](#repositories)

---

## Users

### Create user

**URL**

- `/api/users/`

**Request**

- `email` - email address of account
- `username` - username of account (also treated as relative namespace)

**Responses**

- 201 Created
    - `message` - email verification link has been sent
- 409 Conflict
    - `message` - email address already registered or username conflict

**Example**


```bash
curl -x POST /api/users/ \
     -H "Content-Type: application/json" \
     -d '{"email": "bob@acme.com", "username": "bob"}'
```

### Verify user

**URL**

- `/api/verify/users/<hash>/`

**Responses**

- 200 OK
    - `token` - API token to authenticate requests. This is required in all subsequent requests.
- 404 Not Found

**Example**

```bash
curl -X GET /api/verify/users/abc123/
```

### Create token

Creates a new token associated with the account. This is useful for setting up repeatable processes that relies on the user's permissions.

**URL**

- `/api/users/<user>/tokens/`
- `/api/tokens/` (relative)

**Request**

- `name` - A unique name for the token

**Responses**

- 201 Created
    - `token` - created API token
- 409 Conflict
    - `message` - token with label already exists

**Example**

```bash
curl -X POST /api/tokens/ \
     -H "Api-Token: def456" \
     -H "Content-Type: application/json" \
     -d '{"name": "service"}'
```

## Repositories

### Create repository

**URL**

- `/api/users/<user>/repos/`
- `/api/repos/` (relative)

**Request**

- `name` - Repository name

**Responses**

- 201 Created
- 409 Conflict
    - `message` - Repository with that name already exists

**Example**

```bash
curl -X POST /api/users/bob/repos/ \
     -H "Api-Token: def456" \
     -H "Content-Type: application/json" \
     -d '{"name": "papers"}'
```

### Import data into repository

**URL**

- `/api/users/<user>/repos/<repo>/`
- `/api/repos/<repo>/` (relative)

**Responses**

- 200 OK

**Example**

```bash
curl -X POST /api/users/bob/repos/papers/ \
     -H "Api-Token: def456" \
     -H "Content-Type: application/json" \
     -d @data.json
```