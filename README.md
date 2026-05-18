
Task Manager REST API built using Spring Boot, Spring Security, JWT Authentication, and MySQL with complete CRUD operations.
# Task Manager REST API

A backend REST API project built using Spring Boot that allows users to manage tasks with complete CRUD operations and JWT-based authentication.

---

## Features

- User Authentication using JWT
- Create Tasks
- View All Tasks
- View Task By ID
- Update Tasks
- Delete Tasks
- RESTful APIs
- PostgreSQL Database Integration
- Spring Security Configuration
- Layered Architecture

---

## Technologies Used

- Java
- Spring Boot
- Spring Web
- Spring Data JPA
- Spring Security
- JWT (JSON Web Token)
- PostgreSQL
- Maven
- IntelliJ IDEA
- Postman

---

## Project Structure

src/main/java/com/example/demo

├── controller  
├── entity  
├── repository  
├── security  
├── dto  
└── RestapiForTaskManagerApplication.java

---

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|--------|-----------|-------------|
| POST | /auth/login | Generate JWT Token |

---

### Task APIs

| Method | Endpoint | Description |
|--------|-----------|-------------|
| POST | /tasks | Create Task |
| GET | /tasks | Get All Tasks |
| GET | /tasks/{id} | Get Task By ID |
| PUT | /tasks/{id} | Update Task |
| DELETE | /tasks/{id} | Delete Task |

---

## Sample Request Body

### Create Task

```json
{
  "title": "Learn Spring Boot",
  "description": "Complete CRUD operations",
  "status": "Pending"
}
```

---

## JWT Authentication

This project uses JWT token generation for authentication.

Example Login Request:

```json
{
  "username": "admin",
  "password": "admin"
}
```

Response:

```json
{
  "token": "your_jwt_token"
}
```

---

## PostgreSQL Configuration

Update `application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/taskdb
spring.datasource.username=postgres
spring.datasource.password=yourpassword

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```

---

## PostgreSQL Dependency

Add this dependency in `pom.xml`:

```xml
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

---

## How To Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/RESTAPI-for-TaskManager.git
```

2. Open project in IntelliJ IDEA

3. Configure PostgreSQL database

4. Run the application

5. Test APIs using Postman

---

## Future Improvements

- Proper JWT Validation Filter
- User Registration
- Role-Based Authorization
- Swagger Documentation
- Docker Deployment
- Frontend Integration
- Task Priority and Deadlines

---

## Author

Venkat Naidu

Aspiring Java Full Stack Developer passionate about backend development, Spring Boot, REST APIs, and database management.
