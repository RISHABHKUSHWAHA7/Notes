# FastAPI Notes API

A minimal CRUD API for notes with JWT authentication and race condition handling.

## Features

- User authentication with JWT
- CRUD operations for notes
- Optimistic locking to prevent race conditions
- SQLite database

## Setup

1. Create a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run the application:

```bash
uvicorn app.main:app --reload
```

## API Routes

### Authentication

- POST `/token` - Login and get access token
- POST `/users/` - Create new user

### Notes

- GET `/notes/` - List all notes for current user
- POST `/notes/` - Create a new note
- GET `/notes/{note_id}` - Get a specific note
- PUT `/notes/{note_id}` - Update a note
- DELETE `/notes/{note_id}` - Delete a note

## Example Usage

1. Create a user:

```bash
curl -X POST "http://localhost:8000/users/" -H "Content-Type: application/json" -d '{"email": "user@example.com", "password": "password123"}'
```

2. Get access token:

```bash
curl -X POST "http://localhost:8000/token" -d "username=user@example.com&password=password123" -H "Content-Type: application/x-www-form-urlencoded"
```

3. Create a note (replace {token} with your access token):

```bash
curl -X POST "http://localhost:8000/notes/" -H "Authorization: Bearer {token}" -H "Content-Type: application/json" -d '{"title": "My Note", "content": "This is my first note"}'
```
