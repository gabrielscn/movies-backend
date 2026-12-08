# 🎬 Movies Backend

[![Java](https://img.shields.io/badge/Java-26-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1.0-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)](https://spring.io/projects/spring-boot)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)](https://maven.apache.org/)

> RESTful API built with Java 26, Spring Boot 4.1.0, and MongoDB for managing a movie catalog and user reviews.

🌎 **Idioma / Language:** [English](README.md) | [Português](README_PT.md)

---

## 📋 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Environment Variables](#-environment-variables)
- [Getting Started](#-getting-started)
- [API Endpoints](#-api-endpoints)
- [Running Tests](#-running-tests)
- [Author](#-author)

---

## 💡 About

**Movies Backend** is a backend service designed with a clean layered architecture (**Controller**, **Service**, **Repository**, and **Model**) using Spring WebMVC and Spring Data MongoDB. Sensitive database credentials are managed via environment variables with `.env` support powered by `springboot4-dotenv`.

---

## ✨ Features

- Movie catalog management (`Movie`, `MovieController`, `MovieService`, `MovieRepository`)
- Movie review management (`Review`, `ReviewController`, `ReviewService`, `ReviewRepository`)
- Cloud database integration with MongoDB Atlas (`mongodb+srv://`)
- `.env` file loading out of the box via `springboot4-dotenv`

---

## 🛠 Tech Stack

- **Language:** Java 26
- **Framework:** Spring Boot 4.1.0 (WebMVC, Data MongoDB, DevTools)
- **Database:** MongoDB
- **Build Tool:** Apache Maven (with Maven Wrapper)
- **Utilities:** Lombok, `springboot4-dotenv`

---

## 📂 Project Structure

```text
movies-backend/
├── movies.json
└── movies/
    ├── src/
    │   ├── main/
    │   │   ├── java/io/Gabrielmovies/movies/
    │   │   │   ├── MoviesApplication.java
    │   │   │   ├── Movie.java
    │   │   │   ├── MovieController.java
    │   │   │   ├── MovieService.java
    │   │   │   ├── MovieRepository.java
    │   │   │   ├── Review.java
    │   │   │   ├── ReviewController.java
    │   │   │   ├── ReviewService.java
    │   │   │   └── ReviewRepository.java
    │   │   └── resources/
    │   │       └── application.properties
    │   └── test/
    │       └── java/io/Gabrielmovies/movies/
    │           └── MoviesApplicationTests.java
    └── pom.xml
```

---

## ⚙️ Prerequisites

- **JDK 26** installed and configured in your `PATH`
- A **MongoDB** cluster or instance (e.g., MongoDB Atlas)
- **Git**

---

## 🔐 Environment Variables

The application configures the database URI in `src/main/resources/application.properties`:

```properties
spring.application.name=movies
server.port=8081
spring.mongodb.uri=mongodb+srv://${MONGO_USER}:${MONGO_PASSWORD}@${MONGO_DATABASE}
```

Create a `.env` file inside the `movies/` directory with the following variables:

| Variable | Description | Example |
| :--- | :--- | :--- |
| `MONGO_USER` | MongoDB username | `movies_user` |
| `MONGO_PASSWORD` | MongoDB user password | `your_secure_password` |
| `MONGO_DATABASE` | Cluster host and database name (`host/database`) | `cluster0.xxxxx.mongodb.net/movies` |

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/gabrielscn/movies-backend.git
cd movies-backend/movies
```

### 2. Set up environment variables

Create a `.env` file in `movies-backend/movies/.env`:

```env
MONGO_USER=your_username
MONGO_PASSWORD=your_password
MONGO_DATABASE=your-cluster.mongodb.net/movies
```

### 3. Run the application

On Linux / macOS:

```bash
./mvnw spring-boot:run
```

On Windows:

```cmd
.\mvnw.cmd spring-boot:run
```

The server will start on port **`8081`** (`http://localhost:8081`).

---

## 📌 API Endpoints

| Resource | Controller | Description |
| :--- | :--- | :--- |
| Movies | `MovieController` | Retrieve and manage movies |
| Reviews | `ReviewController` | Create and retrieve reviews linked to movies |

> **Note:** Check the `@RequestMapping` annotations inside `MovieController.java` and `ReviewController.java` for the exact route paths.

---

## 🧪 Running Tests

```bash
./mvnw test
```

*(On Windows, use `.\mvnw.cmd test`.)*
