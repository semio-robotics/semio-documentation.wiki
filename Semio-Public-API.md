# Semio Public API

This document details the public Semio HTTP API endpoints available to application developers. All message bodies are JSON.

## Account Management

### `POST /v1/login`

This route uses HTTP Basic authentication over HTTPS to establish a session. This session is returned as a cookie to your application. The session cookie should be sent with all future requests. The `Authorization` header is no longer required once a session has been established.

**HTTP Basic Authentication:**

The authorization header should be constructed as follows:

```
Authorization: base64(username + ':' + hex(sha256(password)))
```

Note: The hex function should return a hex string consisting of the following characters: "1234567890abcdef"

**Response Codes:**

* Success: 204
* Authorization Error: 401
* Internal Error: 400

### `GET /v1/session`

Tests if a session is valid and retrieves basic user information (see also: `GET /v1/account/{username}`).

**Response Body:**

```
{
  "username": string,
  "email": string,
  "createdOn": Date,
  "realName": string,
  "affiliation": string
}
```

**Response Codes:**
* Success: 200
* Authorization Error: 401

## Graph Management

### `GET /v1/account/{username}/graphs`

Get all dialog graphs associated with a given user.

**Response Code:**

* Success: 200
* Invalid Username: 404
* Invalid Authorization: 401
* Internal Error: 400

**Response Body:**

```
[
  {
    "id": string,
    "createdOn": string,
    "lastModified": string,
    "owner": string,
    "name": string
  }
]
```

## Interaction Engine

### `POST /v1/interaction`

Create a new interaction based on a given graph.

**Request Body:**
```
{
  "graph_id": string,
  "start_handle": number (optional)
}
```

**Response Codes:**

* Success: 200
* Authorization Error: 401
* Internal Error: 400

**Response Body:**
```
{
  "id": string
}
```

### `POST /v1/interaction/{id}/next`

Computes and returns the next interaction state.

**Request Body:**

```
{
  "input": string
}
```

Where input is the user's spoken or typed utterance.

**Response Codes:**

* Success: 200
* Invalid ID: 404
* Invalid Authorization: 401
* Internal Error: 400

**Response Body:**

```
{
  "utterance": string,
  "script": string,
  "next": number
}
```

Where next is the next graph node handle.

### `GET /v1/interaction/{id}`

**Response Code:**

* Success: 200
* Invalid ID: 404
* Authorization Error: 401
* Internal Error: 400

**Response Body:**

```
{
  "owner": string,
  "createdOn": Date,
  "graph_id": string,
  "current": number
}
```

### `DELETE /v1/interaction/{id}`

Deletes an interaction ID after completion or termination. Note that sufficiently old interactions may be auto-deleted by Semio's servers.

**Response Codes:**

* Success: 204
* Invalid ID: 404
* Invalid Authorization: 401
* Internal Error: 400