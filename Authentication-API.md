<h1 align="center"> Authentication API </h1>

![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5.0-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white&color=0F4C91)
![JWT](https://img.shields.io/badge/JWT-Auth-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white&color=E07830)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?style=for-the-badge&logo=postgresql&logoColor=white&color=0F4C91)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?style=for-the-badge&logo=redis&logoColor=white&color=E07830)
![Status](https://img.shields.io/badge/Status-Demo_Ready-28a745?style=for-the-badge&color=0F4C91&align="center")

## Overview

The Momently auth API handles all user authentication using stateless JWT tokens.
Tokens are signed with HS384 and expire after **24 hours**.
Logged-out tokens are blacklisted in Redis.

**Base URL:** `http://localhost:8080/api/auth`

**Content-Type:** `application/json`

**Accepted email domains:** `momentum.co.za`

## Endpoints

### Summary

| Method | Endpoint | Auth Required | Status |
|--------|----------|:---:|:---:|
| `POST` | `/register` | No | Live |
| `POST` | `/verify-email` | No | Live |
| `POST` | `/login` | No | Live |
| `POST` | `/logout` | Yes | Live |
| `POST` | `/forgot-password` | No | Live |
| `POST` | `/reset-password` | No | Post-demo |
> The /reset-password field requires an smtp server. If completed by demo one, update this.

###Register

`POST /api/auth/register`

Creates a new user account and sends a verification email.

**Rules**

- Email must be `@momentum.co.za` or `gmail.com`
- Password must be at least 8 characters with one uppercase, one number, and one special character
- Email must not already exist

**Request Body**

```json
{
  "firstName": "Zayn",
  "lastName": "Malik",
  "email": "zaynmalik@momentum.co.za",
  "password": "Password123!"
}
```

**Response** `201 Created`

```json
{
  "id": "f43cafae-f12f-4d69-8b6d-6330fe466a03",
  "email": "zaynmalik@momentum.co.za",
  "firstName": "Zayn",
  "lastName": "Malik",
  "createdAt": "2026-05-20T12:51:48.397197353",
  "message": "Verification email sent. Please check your inbox."
}
```

**Error Responses**

| Code | Reason |
|------|--------|
| `400` | Validation failed |
| `500` | Email already exists or domain not accepted |

### Verify Email

`POST /api/auth/verify-email?token={token}`

Activates a user account using the UUID token sent to their email on registration.

> Token is single-use and expires after **24 hours**

**Query Parameter**

| Name | Type | Required |
|------|------|:---:|
| `token` | `string (UUID)` | Yes |

**Response** `200 OK`

```json
{
  "message": "Email verified successfully",
  "redirectUrl": "/dashboard"
}
```

**Error Responses**

| Code | Reason |
|------|--------|
| `500` | Token not found, already used, or expired |

### Login

`POST /api/auth/login`

Authenticates a user and returns a signed JWT token.

> Account locks after **5 failed attempts**

**Request Body**

```json
{
  "email": "alice@momentum.co.za",
  "password": "Password123!"
}
```

| Field | Type | Required | Notes |
|-------|------|:---:|-------|
| `email` | `string` | Yes | Must be a valid momentum email |
| `password` | `string` | Yes | |

**Response** `200 OK`

```json
{
  "token": "eyJhbGciOiJIUzM4NCJ9...",
  "expiresAt": "2026-05-21T12:47:55.828938673",
  "user": {
    "id": "00000000-0000-0000-0000-000000000001",
    "email": "alice@momentum.co.za",
    "firstName": "Alice",
    "lastName": "Admin"
  }
}
```

**Error Responses**

| Code | Reason |
|------|--------|
| `400` | Validation failed |
| `500` | Invalid credentials or account locked |

### Logout

`POST /api/auth/logout`

Invalidates the current JWT token by blacklisting it in Redis.

> Requires `Authorization` header

**Headers**

| Name | Value |
|------|-------|
| `Authorization` | `Bearer {token}` |

**Response** `204 No Content`

Token is immediately invalid. Any subsequent requests using this token will be rejected.

**Error Responses**

| Code | Reason |
|------|--------|
| `400` | Missing or malformed Authorization header |

### Forgot Password

`POST /api/auth/forgot-password`

Sends a password reset link to the user's email.

> Always returns `200` regardless of whether the email exists to prevent email enumeration attacks

**Request Body**

```json
{
  "email": "alice@momentum.co.za"
}
```

**Response** `200 OK`

```json
{
  "message": "Password reset link sent to your email if the account exists",
  "redirectUrl": null
}
```

---

### Reset Password

`POST /api/auth/reset-password`

> **Post-demo**, requires real email service to be implemented

Resets a user's password using the token sent via email.

> Token is single-use and expires after **1 hour**

**Request Body**

```json
{
  "token": "uuid-token-from-email",
  "newPassword": "NewPassword123!"
}
```

**Response** `200 OK`

```json
{
  "message": "Password reset successfully",
  "redirectUrl": "/login"
}
```

**Error Responses**

| Code | Reason |
|------|--------|
| `500` | Token not found, already used, or expired |

---

## Testing with Seed Users

All seed users use the password `Password123!`

| Name | Email | Role |
|------|-------|------|
| Alice Admin | `alice@momentum.co.za` | Admin |
| Bob Developer | `bob@momentum.co.za` | Developer |
| Carol Manager | `carol@momentum.co.za` | Manager |


## Security Notes

- Passwords are hashed using **BCrypt** with strength 10
- JWT tokens are signed with **HS384**
- Logged-out tokens are blacklisted in **Redis** immediately
- Accounts lock after **5 failed login attempts**
- Email verification is required before login is permitted
- Password reset tokens expire after **1 hour** and are single-use
- Email verification tokens expire after **24 hours** and are single-use

## Known Limitations

| Limitation | Plan |
|------------|------|
| `EmailService` is a stub, emails are not sent | Integrate SendGrid or AWS SES |
| JWT filter not wired in, tokens not validated on protected routes | Implement `JwtAuthFilter` post-demo |
| `reset-password` requires email flow to work end to end | Depends on email service |
| No rate limiting on auth endpoints | Add after demo |