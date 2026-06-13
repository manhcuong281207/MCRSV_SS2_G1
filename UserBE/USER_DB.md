# User Service - AI Context

## 📌 Overview
This is an isolated Spring Boot microservice managing user data. It is already linked to its own database (`user_db`) and runs on port `8081`. 

## 🤖 Instructions for AI
Your sole task in this repository is to implement a single REST API endpoint to retrieve user data.

### Requirements:
1. **Endpoint:** `GET /api/users`
2. **Logic:** Fetch all records from the existing `users` table via JPA Repository.
3. **Response:** Return a `200 OK` status with the list of users in JSON format.

*Note: Do not modify any database connection settings or attempt to cross-connect to any other service.*