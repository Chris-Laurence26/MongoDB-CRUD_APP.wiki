# 🧪 Postman CRUD Testing – Student Management System (PHP + MongoDB)

## 📋 Overview

This wiki documents the testing process using **Postman**, including the requests, and endpoints for each CRUD operation.

## 🔧 CRUD Operations

### 1️⃣ Create Student (POST)

- **Method**: `POST`
- **Endpoint**: `[/students](http://localhost/mongodb_crud/index.php)`
- **Headers**:
  - `Content-Type: application/json`

```json
{
  "name": "Jane Doe",
  "age": 21,
  "grade": "IV"
}
```

### 2️⃣ Read All Students (GET)

- **Method**: `GET`
- **Endpoint**: `[/students](http://localhost/mongodb_crud/index.php)`

### 3️⃣ Update Student (PUT)

- **Method**: `PUT`
- **Endpoint**: `[[/students](http://localhost/mongodb_crud/index.php)](http://localhost/mongodb_crud/edit_student.php?id=789347)`
- **Headers**:
  - `Content-Type: application/json`

```json
{
  "name": "John Doe",
  "age": 21,
  "grade": "IV"
}
```

### 4️⃣ Delete Student (DELETE)

- **Method**: `DELETE`
- **Endpoint**: `[[/students](http://localhost/mongodb_crud/index.php)](http://localhost/mongodb_crud/delete_student.php?id=789347)`
- **Headers**:
  - `Content-Type: application/json`

```json
{
  "name": "John Doe",
  "age": 21,
  "grade": "IV"
}
```