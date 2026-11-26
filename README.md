# Cine Search

Web application for discovering movies and writing reviews, built as a study project focused on full-stack development, REST APIs, and integration with The Movie Database (TMDB).

[Online frontend](https://cine-search-zeta.vercel.app/)

## Stack

- React + Vite
- TypeScript
- Node.js + Express
- MySQL + Sequelize
- Docker Compose

## Features

- Search for movies by title and browse popular and top-rated movies.
- View movie details and read user reviews.
- Create an account to rate movies and write, edit, or delete your own reviews.

## Running locally

With Docker and Docker Compose installed, run from the repository root.

```bash
docker compose -f app/docker-compose.yml up --build
```

Open the frontend at `http://localhost:3000`. The API runs at `http://localhost:3001`.

The backend resets and seeds the local MySQL database at startup, fetching movie data from TMDB.
