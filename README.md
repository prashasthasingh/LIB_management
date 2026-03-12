# Library Management System Backend

This project is a backend API for a Library Management System developed using Node.js, Express.js, and MongoDB.

## Features

- Add new books
- View all books
- Get book by ID
- Update book details
- Delete book records
- Search books by title

## Technology Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- Postman (API testing)

## API Endpoints

### Add Book
POST /books

### Get All Books
GET /books

### Get Book by ID
GET /books/:id

### Update Book
PUT /books/:id

### Delete Book
DELETE /books/:id

### Search Book
GET /books/search?title=bookname

## Example Request Body

```json
{
  "booktitle": "Clean Code",
  "author": "Robert C Martin",
  "isbn": "9780132350884",
  "genre": "Programming",
  "publisher": "Prentice Hall",
  "totalCopies": 10
}
