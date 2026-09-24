# URL Shortener

A REST API that shortens long URLs into short, shareable links and tracks click counts, built with Node.js, Express, and PostgreSQL.

## Features
- Generate a random short code for any URL
- Redirect from the short link to the original URL
- Track how many times each short link has been visited

## Tech Stack
- Node.js
- Express
- PostgreSQL

## Endpoints

### `POST /shorten`
Create a short URL.

**Request body:**
```json
{ "original_url": "https://example.com" }
```

**Response:**
```json
{
  "id": 1,
  "original_url": "https://example.com",
  "short_code": "aZ3x9B",
  "clicks": 0,
  "created_at": "2026-09-24T19:51:54.538Z"
}
```

### `GET /:short_code`
Redirects to the original URL and increments the click counter.

## Setup
1. Clone the repo
2. Run `npm install`
3. Create a `.env` file with `DATABASE_URL` and `PORT`
4. Create the `urls` table (see below)
5. Run `npm run dev`

## Database Schema
```sql
CREATE TABLE urls (
  id SERIAL PRIMARY KEY,
  original_url TEXT NOT NULL,
  short_code VARCHAR(10) UNIQUE NOT NULL,
  clicks INTEGER DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW()
);
```

## Author
Noufil Naveed