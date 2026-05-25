# Task Management API with MongoDB

A secure, high-performance RESTful API for a Task Management application. Built using Node.js, Express, and MongoDB/Mongoose, it supports full CRUD operations, secure user authentication with JSON Web Tokens (JWT), password hashing (bcryptjs), and advanced task query options including pagination, filtering, and sorting.

---

## 🛠️ Key Features
- **User Authentication**: Secure signup, login, and profile fetching using JWT with encrypted passwords.
- **Full CRUD for Tasks**: Create, read, update, and delete tasks securely scoped to the logged-in user.
- **Advanced Queries**: Filter tasks by status (`completed`), category (`work`, `personal`, etc.), or `priority`. Paginate and sort tasks (e.g., sort by due date or creation time).
- **Mongoose Middleware & Hooks**: Automatic capitalization of task titles, auto-hashing of passwords, validation schemas, and database indexing for high query performance.
- **Robust Error Handling**: Centralized error interceptor handling validation errors, duplicate emails, invalid DB IDs, and unauthorized requests.

---

## 📁 Project Structure
The repository is structured as a clean, standardized Model-View-Controller (MVC) setup:

```text
mongodb backend/
├── .env                  # Local environment configuration variables
├── .env.example          # Template environment configurations
├── README.md             # Complete API documentation and reference
├── package.json          # Dependency list and running scripts
├── server.js             # Express application initialization and routing
└── src/
    ├── config/
    │   └── database.js   # Mongoose database connection setup
    ├── controllers/
    │   ├── taskController.js  # CRUD and query controllers for tasks
    │   └── userController.js  # Auth and user controllers
    ├── middleware/
    │   └── auth.js       # JWT validation middleware
    └── models/
        ├── Task.js       # Task model and pre-save title capitalization
        └── User.js       # User model, pre-save hashing & matching
```

---

## 🚀 Installation & Setup

### Prerequisites
- Node.js installed locally.
- A running MongoDB instance (either local installation or a MongoDB Atlas Cluster).

### 1. Clone the project and install dependencies
```bash
npm install
```

### 2. Configure Environment Variables
Create a `.env` file in the root directory (based on `.env.example`):
```ini
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/taskmanager
JWT_SECRET=your_super_secret_jwt_key_here
JWT_EXPIRE=30d
```

### 3. Run the Server
- **Development Mode** (with hot-reloading via nodemon):
  ```bash
  npm run dev
  ```
- **Production Mode**:
  ```bash
  npm start
  ```

---

## 📋 API Endpoints Reference

### 🔐 User Authentication (Public / Private)

| Endpoint | Method | Access | Description | Request Body Payload |
|:---|:---:|:---:|:---|:---|
| `/api/users/register` | `POST` | Public | Register a new user and retrieve a JWT | `{ "name": "...", "email": "...", "password": "..." }` |
| `/api/users/login` | `POST` | Public | Authenticate a user and retrieve a JWT | `{ "email": "...", "password": "..." }` |
| `/api/users/profile` | `GET` | Private | Retrieve logged-in user profile | *Requires Bearer Token* |

### 📝 Task Operations (Private - Requires JWT Bearer Token)

| Endpoint | Method | Description | Query Parameters (Optional) |
|:---|:---:|:---|:---|
| `/api/tasks` | `POST` | Create a new task | *None* |
| `/api/tasks` | `GET` | Get all tasks for the authenticated user | `page`, `limit`, `completed`, `priority`, `category`, `sortBy`, `order` |
| `/api/tasks/:id` | `GET` | Get a specific task by ID | *None* |
| `/api/tasks/:id` | `PUT` | Update an existing task | *None* |
| `/api/tasks/:id` | `DELETE` | Delete a specific task | *None* |

---

## 📊 Sample Payloads & Examples

### 1. User Registration (`POST /api/users/register`)
- **Body**:
  ```json
  {
    "name": "Jane Doe",
    "email": "jane@example.com",
    "password": "securepassword123"
  }
  ```
- **Success Response (201 Created)**:
  ```json
  {
    "success": true,
    "data": {
      "_id": "64bfec910243d9b04ab67a01",
      "name": "Jane Doe",
      "email": "jane@example.com",
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
    }
  }
  ```

### 2. User Login (`POST /api/users/login`)
- **Body**:
  ```json
  {
    "email": "jane@example.com",
    "password": "securepassword123"
  }
  ```
- **Success Response (200 OK)**:
  ```json
  {
    "success": true,
    "data": {
      "_id": "64bfec910243d9b04ab67a01",
      "name": "Jane Doe",
      "email": "jane@example.com",
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
    }
  }
  ```

### 3. Create Task (`POST /api/tasks`)
- **Headers**: `Authorization: Bearer <your_jwt_token>`
- **Body**:
  ```json
  {
    "title": "complete task API documentation",
    "description": "Write a descriptive README for the MongoDB backend task.",
    "priority": "high",
    "category": "work",
    "dueDate": "2026-06-01T12:00:00.000Z"
  }
  ```
- **Success Response (201 Created)** *(Note that the pre-save hook capitalizes the first letter of the title)*:
  ```json
  {
    "success": true,
    "data": {
      "title": "Complete task API documentation",
      "description": "Write a descriptive README for the MongoDB backend task.",
      "completed": false,
      "priority": "high",
      "category": "work",
      "dueDate": "2026-06-01T12:00:00.000Z",
      "user": "64bfec910243d9b04ab67a01",
      "_id": "64bfecfa0243d9b04ab67a05",
      "createdAt": "2026-05-25T09:25:00.000Z",
      "updatedAt": "2026-05-25T09:25:00.000Z",
      "__v": 0
    }
  }
  ```

### 4. Get Tasks with Pagination & Filtering (`GET /api/tasks?page=1&limit=2&completed=false&priority=high`)
- **Headers**: `Authorization: Bearer <your_jwt_token>`
- **Success Response (200 OK)**:
  ```json
  {
    "success": true,
    "data": [
      {
        "_id": "64bfecfa0243d9b04ab67a05",
        "title": "Complete task API documentation",
        "description": "Write a descriptive README for the MongoDB backend task.",
        "completed": false,
        "priority": "high",
        "category": "work",
        "dueDate": "2026-06-01T12:00:00.000Z",
        "user": "64bfec910243d9b04ab67a01",
        "createdAt": "2026-05-25T09:25:00.000Z",
        "updatedAt": "2026-05-25T09:25:00.000Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 2,
      "total": 1,
      "pages": 1
    }
  }
  ```

### 5. Update Task (`PUT /api/tasks/:id`)
- **Headers**: `Authorization: Bearer <your_jwt_token>`
- **Body**:
  ```json
  {
    "completed": true
  }
  ```
- **Success Response (200 OK)**:
  ```json
  {
    "success": true,
    "data": {
      "_id": "64bfecfa0243d9b04ab67a05",
      "title": "Complete task API documentation",
      "description": "Write a descriptive README for the MongoDB backend task.",
      "completed": true,
      "priority": "high",
      "category": "work",
      "dueDate": "2026-06-01T12:00:00.000Z",
      "user": "64bfec910243d9b04ab67a01",
      "createdAt": "2026-05-25T09:25:00.000Z",
      "updatedAt": "2026-05-25T09:26:30.000Z"
    }
  }
  ```

### 6. Delete Task (`DELETE /api/tasks/:id`)
- **Headers**: `Authorization: Bearer <your_jwt_token>`
- **Success Response (200 OK)**:
  ```json
  {
    "success": true,
    "message": "Task deleted successfully"
  }
  ```

---

## 🛠️ Error Handling Behavior

All error endpoints return consistent payloads. Example of a registration validation error:
```json
{
  "success": false,
  "error": "Password must be at least 6 characters, Please fill a valid email address"
}
```
If you query a task that doesn't exist, or doesn't belong to your user profile:
```json
{
  "success": false,
  "error": "Task not found"
}
```
