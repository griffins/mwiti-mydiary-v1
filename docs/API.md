# MyDiary API v1 — REST API Documentation

## Introduction
This document details the endpoints, authentication, requests, and responses of the MyDiary API. All endpoints are versioned under `/api/v1/`.

**Auth Required:** Most endpoints require authentication via a JWT token in the `x-access-token` header. Public endpoints are noted below.

Base URL (example): `https://mdiary-v1.herokuapp.com/api/v1/`

---

## Authentication
### Signup — `POST /signup/`
Registers a new user.
- **Request Body (JSON):**
  - `name` (str, required)
  - `email` (str, required, valid email)
  - `password` (str, required, min 6 chars)
- **Responses:**
  - `201 Created` — `{"message": "User created."}`
  - `409 Conflict` — `{"message": "A user with the same email address exists."}`
  - `422 Unprocessable Entity` — validation error object

### Login — `POST /login/`
Authenticate a user and receive a JWT token.
- **Request Body (JSON):**
  - `email` (str, required)
  - `password` (str, required)
- **Responses:**
  - `200 OK` — `{ "token": string, "expiry": int }`
  - `401 Unauthorized` — `{ "message": "Invalid login." }`
  - `422 Unprocessable Entity` — validation error object

Add the received `token` as an `x-access-token` HTTP header for all further requests.

---

## Diary Entries
### List All Entries — `GET /entries/`
*Auth Required*
- **Response:**
  - `200 OK` — `{ "entries": [ ... ], "count": int }`

### Get Entry by ID — `GET /entries/<entry_id>/`
*Auth Required*
- **Response:**
  - `200 OK` — `{ "entry": { ... } }`
  - `404 Not Found` — `{ "message": "The entry was not found." }`

### Create Entry — `POST /entries/`
*Auth Required, JSON only*
- **Request Body:**
  - `title` (str, required, 1-255 chars)
  - `body` (str, required, 1-1000 chars)
- **Responses:**
  - `201 Created` — `{ "entry": { ... } }`
  - `409 Conflict` — `{ "message": "A similar already entry exists." }`
  - `422 Unprocessable Entity` — validation error object

### Update Entry — `PUT /entries/<entry_id>/`
*Auth Required, JSON only*
- **Request Body:**
  - `title` (str, required, 1-255 chars)
  - `body` (str, required, 1-1000 chars)
- **Responses:**
  - `200 OK` — `{ "entry": { ... } }`
  - `409 Conflict` — `{ "message": "A similar already entry exists." }`
  - `404 Not Found` — `{ "message": "The entry was not found." }`
  - `422 Unprocessable Entity` — validation error object

### Delete Entry — `DELETE /entries/<entry_id>/`
*Auth Required*
- **Responses:**
  - `200 OK` — `{ "message": "Entry deleted." }`
  - `404 Not Found` — `{ "message": "The entry was not found." }`

---

## User Profile
### Get Profile Info — `GET /profile/`
*Auth Required*
- **Response:**
  - `200 OK` — `{ "name": str, "since": str, "entry_count": int, "latest_entry": { ... } | null }`

---

## Error Handling
- **422 Unprocessable Entity:** Validation failures — response object lists each field and related error(s)
- **404 Not Found:** Resource not found — `{ "message": "The entry was not found." }`
- **401 Unauthorized:** Missing or invalid token — `{ "message": "Authentication is required." }` or `{ "message": "Invalid access token." }`
- **409 Conflict:** Attempt to create or update with duplicate data
- **500 Internal Server Error:** Unexpected error — `{ "message": "A server error occurred." }`

---

## Notes
- All endpoints expect/return JSON
- All timestamp fields use ISO 8601 format
- All request/response field requirements are strictly validated
- The root URL (`/`) redirects to external doc at Apiary for legacy reference

For further detail on error structures and sample responses, see the test suite and controllers.
