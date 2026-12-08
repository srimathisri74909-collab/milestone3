# Task Management System API

A beginner-friendly backend REST API built with Node.js, Express.js, MongoDB and Mongoose. This project has **no frontend**; APIs are tested using Postman.

## Features

- Create, view, update and delete tasks
- Default status: `Pending`
- Default priority: `Medium`
- Validate task title, status and priority
- Filter by status and priority
- Search by task title
- Sort by creation date or due date
- Task summary counts
- JSON error responses and HTTP status codes

## Tech stack

Node.js, Express.js, MongoDB Atlas, Mongoose, dotenv, Postman and Git/GitHub.

## Requirements

Install Node.js (LTS) and create a MongoDB Atlas database.

## Setup

1. Extract this ZIP and open the `task-management-system` folder in VS Code.
2. Open a terminal in this folder.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Copy `.env.example` and rename the copy to `.env`.
5. Replace the placeholder `MONGODB_URI` with your MongoDB Atlas connection string. Do not share or commit `.env`.
6. Start the development server:

   ```bash
   npm run dev
   ```

7. Open `http://localhost:5000/`. You should receive a JSON server-status message.

## Environment variables

| Variable | Description |
| --- | --- |
| `PORT` | Port used by the server (defaults to 5000) |
| `MONGODB_URI` | MongoDB Atlas connection string |
| `NODE_ENV` | Environment name |

## API endpoints

Base URL: `http://localhost:5000`

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/` | Check server status |
| POST | `/api/tasks` | Create a task |
| GET | `/api/tasks` | Get all tasks |
| GET | `/api/tasks/:id` | Get one task |
| PATCH | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |
| GET | `/api/tasks/stats` | Get task counts |

### Query parameters

- `?status=Pending`
- `?priority=High`
- `?search=assignment`
- `?sort=latest` (default), `?sort=oldest`, `?sort=dueDate`, or `?sort=dueDateDesc`

Query parameters can be combined, for example:
`/api/tasks?status=Pending&priority=High&search=assignment&sort=latest`

### Example create request

Method: `POST`

URL: `http://localhost:5000/api/tasks`

Body → raw → JSON:

```json
{
  "title": "Complete Node.js Assignment",
  "description": "Build a REST API using Express",
  "priority": "High",
  "status": "Pending",
  "dueDate": "2026-12-10"
}
```

The title is required. Description and due date are optional. Status and priority use the allowed values listed above.

## Postman

Import `postman/Task-Management-System.postman_collection.json` into Postman. The collection includes the main endpoints and examples. For requests that need an ID, first create a task and copy its `_id` into the collection variable `taskId`.

## GitHub checklist

- Keep `.env` private; `.gitignore` excludes it and `node_modules`.
- Create at least 12 meaningful commits as you build and test the project. A ZIP download does not contain a Git commit history.
- Push the project to a public GitHub repository.
- Never commit database credentials.

## Deployment outline

1. Push the code to GitHub.
2. Create a Web Service on Render (or a similar Node.js host) connected to the repository.
3. Set the build command to `npm install` and start command to `npm start`.
4. Add `MONGODB_URI` and `NODE_ENV` in the host's environment-variable settings. Do not upload `.env`.
5. Add the deployed API URL to this README and test the deployed endpoints.

## AI usage note

AI assistance was used to draft the starter structure, explain code and support debugging. Review, understand, run and test every file before submission. Update this note to accurately describe the help you used.

## Important

This is a starter implementation for learning. Run it locally, test all endpoints in Postman, understand each controller and middleware, and make any changes required by your trainer before submitting.
