# CRUD Operation - Spring Boot Project

## 📌 Project Description

This is a simple **CRUD (Create, Read, Update, Delete)** application built using **Spring Boot**.
It demonstrates basic REST API operations with a user entity.

---

## 🚀 How to Run the Project

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Suraj-18-tech/CRUD_Operation.git
```

---

### 2️⃣ Navigate to Project Folder

```bash
cd CRUD_Operation
```

---

### 3️⃣ Build the Project

```bash
./gradlew build
```

(For Windows)

```bash
gradlew.bat build
```

---

### 4️⃣ Run the Application

```bash
./gradlew bootRun
```

(For Windows)

```bash
gradlew.bat bootRun
```

---

## 🌐 API Endpoints (Example)

* **GET** `/users` → Get all users
* **GET** `/users/{id}` → Get user by ID
* **POST** `/users` → Create new user
* **PUT** `/users/{id}` → Update user
* **DELETE** `/users/{id}` → Delete user

---

## ⚙️ Requirements

* Java 17+
* Gradle
* Internet connection (for dependencies)

---

## 📂 Project Structure

* `controller` → Handles API requests
* `model` → Entity classes
* `repository` → Database operations
* `application.properties` → Configuration

---

## 💡 Notes

* Make sure your port (default: 8080) is free
* You can test APIs using Postman or browser

---

---
