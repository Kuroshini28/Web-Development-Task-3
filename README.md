# 📚 Book Management REST API

A simple RESTful API developed using Node.js and Express.js to manage book records. The application allows users to add, view, update, and delete books through HTTP requests.

## 📌 Project Overview

The Book Management REST API provides a backend solution for managing book information.

It allows clients to perform CRUD (Create, Read, Update, Delete) operations on book records. Each book contains a unique ID, title, and author.

This project demonstrates the fundamentals of backend development, REST API design, HTTP methods, and request-response handling.

## 🎯 Objectives

- Develop a RESTful API using Node.js.
- Implement CRUD operations.
- Manage book information through HTTP requests.
- Understand API endpoints and HTTP methods.
- Handle invalid requests and missing book records.

## ✨ Features

- **Get All Books:** Retrieve all available book records.
- **Get Book by ID:** Retrieve details of a specific book.
- **Add New Book:** Create a new book record.
- **Update Book:** Modify existing book information.
- **Delete Book:** Remove a book using its unique ID.
- **Input Validation:** Check whether book title and author are provided.
- **Error Handling:** Return appropriate error responses when a book is not found.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | Backend framework |
| JavaScript | Programming language |
| JSON | Data exchange format |
| HTTP Methods | API communication |

## 📂 Project Structure

```text
Web-Development-Task-3/
│
├── server.js
└── README.md
```

## 🔗 API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/books` | Get all books |
| GET | `/books/:id` | Get a book by ID |
| POST | `/books` | Add a new book |
| PUT | `/books/:id` | Update a book |
| DELETE | `/books/:id` | Delete a book |

## ⚙️ Installation and Setup

### Prerequisites

- Node.js
- npm
- VS Code or any code editor
- Postman (for API testing)

### Step 1: Clone the Repository

```bash
git clone https://github.com/Kuroshini28/Web-Development-Task-3.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Web-Development-Task-3
```

### Step 3: Install Express

```bash
npm install express
```

### Step 4: Start the Server

```bash
node server.js
```

The server will run at:

```text
http://localhost:3000
```

## 🧪 API Testing Examples

### 1. Get All Books

```http
GET http://localhost:3000/books
```

### 2. Get a Book by ID

```http
GET http://localhost:3000/books/1
```

### 3. Add a New Book

```http
POST http://localhost:3000/books
Content-Type: application/json
```

Request Body:

```json
{
  "title": "Atomic Habits",
  "author": "James Clear"
}
```

### 4. Update a Book

```http
PUT http://localhost:3000/books/1
Content-Type: application/json
```

Request Body:

```json
{
  "title": "Updated Book Title",
  "author": "Updated Author"
}
```

### 5. Delete a Book

```http
DELETE http://localhost:3000/books/1
```

## 📖 Sample Book Data

The API initially contains three sample books:

- The Lord of the Rings – J.R.R. Tolkien
- Pride and Prejudice – Jane Austen
- To Kill a Mockingbird – Harper Lee

## 🧠 Concepts Learned

- Node.js fundamentals
- Express.js framework
- RESTful API development
- CRUD operations
- HTTP methods and status codes
- JSON request and response handling
- Middleware
- Basic input validation
- API testing using Postman

## 🔮 Future Enhancements

- Integrate MongoDB or MySQL for permanent data storage.
- Add user authentication and authorization.
- Implement search and filtering.
- Add pagination.
- Improve request validation.
- Develop a front-end interface for book management.

## 🎓 Project Information

- **Project Name:** Book Management REST API
- **Domain:** Web Development
- **Project Type:** Backend Development
- **Technologies:** Node.js, Express.js, JavaScript

## 👩‍💻 Author

**Kuroshini Ganta**

GitHub: [@Kuroshini28](https://github.com/Kuroshini28)

---

⭐ If you find this project useful, consider giving the repository a star!
