# AI News Intelligence Platform

A full-stack application that aggregates RSS news feeds and uses the Gemini API to generate concise article summaries. Users can register, sign in, bookmark articles and view reading history.

[Hosted frontend](https://ai-news-intelligence-platform-two.vercel.app)

## Features

- RSS feed aggregation.
- Gemini-powered article summaries.
- JWT authentication and BCrypt password hashing.
- Article browsing, bookmarks and reading history.
- Theme controls and responsive React interface.

## Stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, Tailwind CSS, Axios |
| Backend | Java 21, Spring Boot 3.3, Spring Security, Maven |
| Database | PostgreSQL, Spring Data JPA |
| Integrations | RSS (ROME), Gemini API |
| Deployment | Render configuration, Vercel configuration |

## Architecture

RSS feeds → NewsFetchService → Article repository → REST API → React

The Gemini integration generates summaries through a backend service. Authentication and user-specific features are handled by the Spring Security and service layers.

## Run locally

Prerequisites: Java 21, Maven, PostgreSQL, Node.js/npm and a Gemini API key.

1. Clone this repository and create a PostgreSQL database.
2. Set these backend environment variables (never commit actual values):

| Variable | Purpose |
|---|---|
| DB_URL | PostgreSQL JDBC URL |
| DB_USERNAME | Database user |
| DB_PASSWORD | Database password |
| JWT_SECRET | Strong random JWT signing secret |
| GEMINI_API_KEY | Gemini API credential |
| ALLOWED_ORIGIN | Authorized UI origin (defaults to http://localhost:5173) |
| PORT | Backend port (defaults to 8080) |

3. From `backend/`, run `mvn spring-boot:run`.
4. From `frontend/`, create `.env.local` with `VITE_API_URL=http://localhost:8080/api`.
5. Run `npm ci` followed by `npm run dev`. Open the Vite local URL.

## Project structure

- `backend/src/main/java/com/newsintel/`: controllers, DTOs, entities, repositories, security, services and exception handling.
- `frontend/src/`: pages, components, API client and application state.
- `render.yaml`: backend deployment configuration.
- `frontend/vercel.json`: frontend routing configuration.

## Limitations and next steps

AI summaries may be incomplete or inaccurate; consult the original article. Add tests for authentication, feed ingestion, summary failures and user-specific data. Document API endpoints and capture verified screenshots.

## Author

[Hitesh Mhatre](https://github.com/hiteshmhatre25)
