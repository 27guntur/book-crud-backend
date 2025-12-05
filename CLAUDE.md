# CLAUDE.md

This file provides guidance for AI assistants working with the Book CRUD Backend codebase.

## Project Overview

A RESTful API for managing books and authors built with Express.js and SQLite. The API provides CRUD operations for both books and authors with a one-to-many relationship (one author can have many books).

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js v4.21.2
- **Database**: SQLite3 v5.1.7
- **Middleware**: CORS, express.json()
- **Environment**: dotenv v16.4.7
- **Dev Tools**: nodemon v3.0.1

## Project Structure

```
src/
├── server.js              # Express app entry point
├── config/
│   └── db.js              # SQLite database initialization
├── models/
│   ├── Author.js          # Author data model
│   └── Book.js            # Book data model
├── services/
│   ├── authorService.js   # Author business logic
│   └── bookService.js     # Book business logic
├── controllers/
│   ├── authorController.js # Author HTTP handlers
│   └── bookController.js   # Book HTTP handlers
└── routes/
    ├── authorRoutes.js     # Author endpoints
    └── bookRoutes.js       # Book endpoints
```

## Architecture

Layered architecture with clear separation of concerns:

```
Routes → Controllers → Services → Database
```

- **Routes**: Define HTTP endpoints and map to controllers
- **Controllers**: Handle HTTP request/response, validation, call services
- **Services**: Business logic, database operations via Promises
- **Models**: Plain JavaScript classes representing data structures

## Common Commands

```bash
# Install dependencies
npm install

# Start production server
npm start

# Start development server (with hot reload)
npm run dev
```

**Note**: The server runs on port 3000 by default (configurable via `PORT` env var).

## Database Schema

```sql
-- Authors table
CREATE TABLE authors (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    nationality TEXT NOT NULL
);

-- Books table (with foreign key to authors)
CREATE TABLE books (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    publication_year INTEGER NOT NULL,
    author_id INTEGER NOT NULL,
    FOREIGN KEY (author_id) REFERENCES authors(id) ON DELETE CASCADE
);
```

**Important**: Foreign keys are enabled with `PRAGMA foreign_keys = ON`. Deleting an author cascades to delete all their books.

## API Endpoints

### Authors (`/authors`)

| Method | Endpoint       | Description           |
|--------|----------------|-----------------------|
| POST   | /authors       | Create new author     |
| GET    | /authors       | Get all authors       |
| GET    | /authors/:id   | Get author by ID      |
| PUT    | /authors/:id   | Update author         |
| DELETE | /authors/:id   | Delete author         |

### Books (`/books`)

| Method | Endpoint                  | Description            |
|--------|---------------------------|------------------------|
| POST   | /books                    | Create new book        |
| GET    | /books                    | Get all books          |
| GET    | /books/:id                | Get book by ID         |
| GET    | /books/author/:author_id  | Get books by author    |
| PUT    | /books/:id                | Update book            |
| DELETE | /books/:id                | Delete book            |

## Code Conventions

### Naming

- **Files**: camelCase (e.g., `bookService.js`, `authorController.js`)
- **Classes**: PascalCase (e.g., `BookService`, `AuthorController`)
- **Methods**: camelCase (e.g., `createBook`, `getAllAuthors`)
- **Database fields**: snake_case (e.g., `author_id`, `publication_year`)

### Service Layer Pattern

Services use Promise wrappers around SQLite's callback-based API:

```javascript
static async createBook(title, publication_year, author_id) {
    return new Promise((resolve, reject) => {
        db.run(sql, [title, publication_year, author_id], function (err) {
            if (err) return reject(err);
            resolve({ id: this.lastID, title, publication_year, author_id });
        });
    });
}
```

### Controller Pattern

Controllers use async/await with centralized error handling:

```javascript
static async createBook(req, res) {
    try {
        const { title, publication_year, author_id } = req.body;
        const book = await BookService.createBook(title, publication_year, author_id);
        res.status(201).json(book);
    } catch (error) {
        BookController.handleError(res, error);
    }
}
```

### HTTP Status Codes

- `201`: Resource created successfully
- `200`: Success (GET, PUT, DELETE)
- `404`: Resource not found
- `500`: Server error

### Error Response Format

```json
{ "error": "Error message here" }
```

## Important Notes

1. **No authentication**: All endpoints are publicly accessible
2. **No input validation**: Request body fields are used directly without validation
3. **Parameterized queries**: SQL injection is prevented using `?` placeholders
4. **Database auto-creation**: Tables are created automatically on server start
5. **Database file**: `database.sqlite` is created in the project root (gitignored)

## Known Issues

1. **Entry point mismatch**: `package.json` references `index.js` but actual entry is `src/server.js`
2. **Mixed async patterns**: `getBooksByAuthor` and `checkAuthorExists` use callbacks instead of Promises
3. **No test suite**: No testing framework is configured

## Adding New Features

When adding new resources:

1. Create model in `src/models/`
2. Create service in `src/services/` with static async methods
3. Create controller in `src/controllers/` with error handling
4. Create routes in `src/routes/`
5. Register routes in `src/server.js`
6. Add table creation to `src/config/db.js` if needed

## Environment Variables

| Variable | Default | Description        |
|----------|---------|-------------------|
| PORT     | 3000    | Server port       |
