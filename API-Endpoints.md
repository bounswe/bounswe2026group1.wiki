# Mapcess Backend API Endpoints

Base URL: `http://localhost:8080`

Note : This document assumes PR #82 is merged. 

---

# Comments

### 1.1 Get All Comments
**GET** `/api/comments`

**Response** `200 OK`
```json
[
  {
    "id": 1,
    "content": "There is a broken ramp here.",
    "author": { "id": 1 },
    "createdAt": "2026-03-28T10:00:00"
  }
]
```

---

### 1.2 Get Comment by ID
**GET** `/api/comments/{id}`

| Path Param | Type | Description |
|---|---|---|
| `id` | Long | Comment ID |

**Response** `200 OK`
```json
{
  "id": 1,
  "content": "There is a broken ramp here.",
  "author": { "id": 1 },
  "createdAt": "2026-03-28T10:00:00"
}
```

**Response** `404 Not Found` — Comment does not exist.

---

### 1.3 Get Comments by Author
**GET** `/api/comments/author/{authorId}`

| Path Param | Type | Description |
|---|---|---|
| `authorId` | Long | ID of the author (RegisteredUser) |

**Response** `200 OK` — Array of comment objects (same structure as above). 
Returns an empty array if no comments exist for the given author.

---

### 1.4 Create Comment
**POST** `/api/comments`

**Request Body**
```json
{
  "content": "There is a broken ramp here.",
  "author": { "id": 1 },
  "report": { "reportId": 5 }
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `content` | String | Yes | Text of the comment |
| `author` | Object | Yes | Must include `id` of an existing user |
| `report` | Object | No | Must include `reportId` of an existing report |

**Response** `200 OK`
```json
{
  "id": 3,
  "content": "There is a broken ramp here.",
  "author": { "id": 1 },
  "createdAt": "2026-03-28T10:00:00"
}
```

> `createdAt` is set automatically on creation.

> ⚠️ **TODO:** No validation is done on the `author` field. If the referenced user does not exist, the behavior is undefined. A `404 Not Found` response should be returned in this case.

---

### 1.5 Update Comment
**PUT** `/api/comments/{id}`

| Path Param | Type | Description |
|---|---|---|
| `id` | Long | Comment ID to update |

**Request Body**
```json
{
  "content": "Updated comment text."
}
```

**Response** `200 OK` — Updated comment object.

**Response** `404 Not Found` — Comment does not exist.

---

### 1.6 Delete Comment
**DELETE** `/api/comments/{id}`

| Path Param | Type | Description |
|---|---|---|
| `id` | Long | Comment ID to delete |

**Response** `204 No Content`

**Response** `404 Not Found` — Comment does not exist.

---

# Users

> Note: The `RegisteredUser` model is currently minimal and will be expanded with auth-related fields.

### 2.1 Get All Users
**GET** `/api/users`

**Response** `200 OK`
```json
[
  { "id": 1 }
]
```

---

### 2.2 Get User by ID
**GET** `/api/users/{id}`

| Path Param | Type | Description |
|---|---|---|
| `id` | Long | User ID |

**Response** `200 OK`
```json
{ "id": 1 }
```

**Response** `404 Not Found` — User does not exist.

---

### 2.3 Create User
**POST** `/api/users`

**Request Body**
```json
{}
```

> No fields required yet. `id` is auto-generated.

**Response** `200 OK`
```json
{ "id": 2 }
```

> ⚠️ **TODO:** Should return `201 Created` instead of `200 OK` for a creation endpoint.

---

### 2.4 Delete User
**DELETE** `/api/users/{id}`

| Path Param | Type | Description |
|---|---|---|
| `id` | Long | User ID to delete |

**Response** `204 No Content`

**Response** `404 Not Found` — User does not exist.

---

# Reference

### Comment Object
| Field | Type | Description |
|---|---|---|
| `id` | Long | Auto-generated |
| `content` | String | Text of the comment |
| `author` | RegisteredUser | The user who wrote the comment |
| `createdAt` | LocalDateTime | Auto-set on creation (ISO 8601) |

### Report Object (for reference)
| Field | Type | Description |
|---|---|---|
| `reportId` | Long | Auto-generated |
| `createdBy` | RegisteredUser | Required |
| `location.latitude` | double | Required |
| `location.longitude` | double | Required |
| `description` | String | Max 1000 chars, required |
| `tag` | Enum | `MISSING_RAMP`, `BROKEN_ELEVATOR`, `NARROW_PASSAGE`, `WET_FLOOR`, `CONSTRUCTION`, `OTHER` |
| `status` | Enum | `PENDING`, `VERIFIED`, `REJECTED` |
| `agrees` | int | Upvote count |
| `disagrees` | int | Downvote count |
| `publishDate` | LocalDateTime | Auto-set |

> Auth endpoints (register, login, JWT) are not yet implemented and will be added here once complete.

> Report and Media endpoints are not yet implemented. Tracked in issue [#59 [Backend] Report class + media upload](https://github.com/bounswe/bounswe2026group1/issues/59). Media upload will rely on an external service (AWS or Firebase); the `filePath` field in `Media` stores the returned URL.
