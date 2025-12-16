# Sharing Vision Go API

Backend technical test for Sharing Vision – Post Article use case.

## Tech Stack
- Language: Golang
- Framework: net/http (or Gin)
- Database: MySQL
- Architecture: RESTful API (microservice)

## Features
- Create article
- Get article by ID
- List articles with pagination (limit & offset)
- Update article
- Delete article
- Request validation
- Database migration
- Postman collection

## Database
Table: posts

Fields:
- id (int, primary key, auto increment)
- title (varchar)
- content (text)
- category (varchar)
- status (publish | draft | thrash)
- created_date (timestamp)
- updated_date (timestamp)

## Notes
This project is built as part of a backend technical assessment.