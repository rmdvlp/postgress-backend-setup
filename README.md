# AWS CRUD App

A Node.js + Express + PostgreSQL REST API for managing users.

## Prerequisites

- Node.js (v22 or higher)
- PostgreSQL 12+
- npm

## Setup

### 1. Install Dependencies

```bash
npm install
```

### 2. Setup PostgreSQL Database

#### Option A: Using Docker (Recommended)

```bash
docker run --name postgres-crud \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=your_password \
  -e POSTGRES_DB=crud_app \
  -p 5432:5432 \
  -d postgres:15
```

#### Option B: Using Local PostgreSQL

```bash
# Create database
createdb crud_app

# Connect to the database
psql crud_app
```

### 3. Create Users Table

Connect to your PostgreSQL database and run:

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100) UNIQUE
);
```

### 4. Configure Environment Variables

Copy `.env.example` to `.env` and update with your database credentials:

```bash
cp .env.example .env
```

Edit `.env`:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=your_password
DB_NAME=crud_app
PORT=3000
```

## Running the App

### Development Mode (with auto-reload)

```bash
npm run dev
```

### Production Mode

```bash
npm start
```

Server will run on `http://localhost:3000`

## API Endpoints

### Get All Users

```bash
curl http://localhost:3000/users
```

**Response:**

```json
[
  {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com"
  }
]
```

### Create User

```bash
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","email":"jane@example.com"}'
```

**Response:**

```json
{
  "id": 2,
  "name": "Jane Doe",
  "email": "jane@example.com"
}
```

### Update User

```bash
curl -X PUT http://localhost:3000/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"John Smith","email":"john.smith@example.com"}'
```

**Response:**

```json
{
  "id": 1,
  "name": "John Smith",
  "email": "john.smith@example.com"
}
```

### Delete User

```bash
curl -X DELETE http://localhost:3000/users/1
```

**Response:**

```json
{
  "message": "User deleted"
}
```

## Project Structure

```
src/
├── app.js              # Express server entrypoint
├── db/
│   └── pool.js         # PostgreSQL connection pool
├── routes/
│   └── user-routes.js  # User API routes
├── controllers/        # (Optional) Business logic
└── Dockerfile          # Docker configuration

package.json
.env.example
README.md
```

## Troubleshooting

**Connection refused error:**

- Ensure PostgreSQL is running
- Check DB_HOST, DB_PORT, DB_USER, DB_PASSWORD in `.env`

**Table doesn't exist:**

- Run the SQL CREATE TABLE command in your database

**Port already in use:**

- Change PORT in `.env` or kill the process using port 3000

## License

ISC
# postgress-backend-setup
