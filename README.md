# Simple Node.js Server

This is a simple Node.js server built with Express.js that provides three API routes.

## Installation

1. Make sure you have Node.js installed (version 14 or higher).
2. Run `npm install` to install dependencies.

## Running the Server

Run `npm start` to start the server. It will listen on port 3000 by default.

## API Routes

- **GET /**: Returns a simple "Hello World" message.
- **GET /api/users**: Returns a JSON array of users.
- **POST /api/users**: Adds a new user. Send a JSON object with a `name` field in the request body.

## Testing the Routes

You can test the routes using curl, Postman, or any HTTP client.

### Examples:

- `curl http://localhost:3000/` → Hello World
- `curl http://localhost:3000/api/users` → [{"id":1,"name":"John Doe"}]
- `curl -X POST -H "Content-Type: application/json" -d '{"name":"Jane Doe"}' http://localhost:3000/api/users` → Adds a new user

## Troubleshooting

- If port 3000 is in use, set the `PORT` environment variable to a different port.
- Ensure Node.js and npm are installed and up to date.