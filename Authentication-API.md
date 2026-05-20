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

> **Base URL:** `http://localhost:8080/api/auth`

> **Content-Type:** `application/json`

> **Accepted email domains:** `momentum.co.za`, `momentum.com`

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