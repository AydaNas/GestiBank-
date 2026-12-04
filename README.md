# GestiBank

![CI](https://github.com/AydaNas/GestiBank-/actions/workflows/ci.yml/badge.svg)

Banking management web application with an **Angular** front end and a **Spring Boot** REST API secured with **JWT**, packaged with **Docker** and built through a **CI pipeline** (Jenkins + GitHub Actions).

## 🚧 Project status: work in progress

This project is still under construction. I'm building it step by step, so some parts are not finished yet.

**Done**
- Spring Boot REST API: entities, repositories, services and controllers for banks, bank accounts, news, services, contact and "about"
- JWT authentication with roles (sign up and sign in), connected to the Angular login and register pages
- Angular front office (home, login, register) and back-office dashboard layout
- Dockerfile, Jenkinsfile and a GitHub Actions pipeline that builds the backend, its Docker image and the frontend

**Still to do**
- Back-office pages for banks, bank accounts and agents (list and add): currently placeholders
- `/users` endpoint used by the account list page
- CORS setup in Spring Security for authenticated calls from Angular
- Public endpoints (news, services, about) open without login
- Fix the Docker Compose stack (database port, passwords, JWT secret, app port)
- Avoid using `sessionStorage` during server-side prerendering
- Connect the public pages (news, services, contact) to the API

## ✨ Features

- JWT authentication and role-based access control (Spring Security)
- Client area: registration, login, bank accounts
- Back office for administrators
- CRUD management of news, services, contact requests and bank information

## 🛠️ Tech stack

| Layer    | Technologies |
|----------|--------------|
| Frontend | Angular 17, TypeScript |
| Backend  | Java 17, Spring Boot 3, Spring Security, Spring Data JPA, Maven |
| Database | MySQL |
| DevOps   | Docker, Docker Compose, Jenkins, GitHub Actions |

## 🏗️ Architecture

```
Angular SPA  ──HTTP + JWT──▶  Spring Boot REST API  ──JPA──▶  MySQL
 (frontend/)                  (backend/)
                              controller → service → repository → entity
```

```
GestiBank/
├── backend/    # Spring Boot REST API (Dockerfile, Jenkinsfile, Docker-compose.yml)
└── frontend/   # Angular application
```

## 🚀 Getting started

### Prerequisites

- Java 17 and Maven, Node.js 18+ and npm
- MySQL running locally, or Docker

### 1. Backend

The JWT signing key is not stored in the repo, so set it as an environment variable:

```bash
export JWT_SECRET=$(openssl rand -base64 64 | tr -d '\n')
cd backend
mvn spring-boot:run
```

Configure the database in `backend/src/main/resources/application.properties` (URL, username, password). The API runs on `http://localhost:8080`.

### 2. Frontend

```bash
cd frontend
npm install
npx ng serve
```

Open `http://localhost:4200`.

### Run with Docker

```bash
cd backend
export JWT_SECRET=$(openssl rand -base64 64 | tr -d '\n')
docker compose -f Docker-compose.yml up --build
```

## 🔁 CI/CD

- **GitHub Actions** (`.github/workflows/ci.yml`): on every push, builds the Spring Boot backend with Maven, builds its Docker image and builds the Angular front end.
- **Jenkins** (`backend/Jenkinsfile`): builds the Docker image and starts the Docker Compose stack.

## 🗺️ Roadmap

- [ ] Swagger / OpenAPI documentation
- [ ] Unit and integration tests (JUnit, Mockito, Testcontainers)
- [ ] Refresh tokens and token revocation
- [ ] Transaction history with pagination and filtering
- [ ] Push the Docker image to a registry and deploy to the cloud

## 👩‍💻 Author

**Ayda Nassir**, M2 Cloud Computing & Data Infrastructures, Ensimag – Université Grenoble Alpes · [GitHub](https://github.com/AydaNas) · [LinkedIn](https://www.linkedin.com/in/ayda-shafi/)
