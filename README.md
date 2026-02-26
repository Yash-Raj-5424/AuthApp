# AuthApp - Spring Boot Security Application

A robust authentication and authorization system built with Spring Boot 3.5.7 and JWT tokens. This application provides secure user registration, login functionality, and role-based access control.

## 🚀 Technologies Used

- **Backend Framework:** Spring Boot 3.5.7
- **Security:** Spring Security with JWT Authentication
- **Database:** PostgreSQL
- **ORM:** Spring Data JPA with Hibernate
- **Language:** Java 17
- **Build Tool:** Maven
- **Additional Libraries:**
  - Lombok (code generation)
  - JJWT (JWT processing)

## ✨ Features

- **User Registration & Authentication**
  - Secure user registration with encrypted passwords
  - JWT-based authentication system
  - Token-based session management

- **Authorization & Role Management**
  - Role-based access control (USER, ADMIN)
  - Protected endpoints with proper authorization

- **Security Features**
  - Password encryption using Spring Security
  - JWT token validation and refresh
  - Secure REST API endpoints

- **Database Integration**
  - PostgreSQL database connectivity
  - JPA entities with Hibernate ORM
  - Automatic schema generation

## 🛠️ Prerequisites

Before running this application, ensure you have the following installed:

- Java 17 or higher
- Maven 3.6+
- PostgreSQL 12+

## ⚙️ Setup & Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd AuthApp-Yash-Raj-5424/security
   ```

2. **Database Configuration**
   - Create a PostgreSQL database named `server`
   - Update database credentials in `application.properties` if needed:
     ```properties
     spring.datasource.url=jdbc:postgresql://localhost:5433/server
     spring.datasource.username=your_username
     spring.datasource.password=your_password
     ```

3. **Build and Run**
   ```bash
   # Using Maven wrapper (recommended)
   ./mvnw clean install
   ./mvnw spring-boot:run
   
   # Or using Maven directly
   mvn clean install
   mvn spring-boot:run
   ```

4. **Application Access**
   - The application will start on `http://localhost:8080`
   - API endpoints are available under `/api/v1/`

## 📚 API Endpoints

### Authentication Endpoints

| Method | Endpoint | Description | Access |
|--------|----------|-------------|---------|
| POST | `/api/v1/auth/register` | Register a new user | Public |
| POST | `/api/v1/auth/authenticate` | Login user | Public |
| GET | `/api/v1/demo-controller` | Demo secured endpoint | Authenticated |

### Request Examples

**User Registration:**
```json
POST /api/v1/auth/register
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "password": "password123",
  "role": "USER"
}
```

**User Authentication:**
```json
POST /api/v1/auth/authenticate
{
  "email": "john.doe@example.com",
  "password": "password123"
}
```

**Response Format:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

## 🏗️ Project Structure

```
src/main/java/com/Yash/AuthApp/
├── SecurityApplication.java          # Main application class
├── auth/                             # Authentication logic
│   ├── AuthenticationController.java
│   ├── AuthenticationService.java
│   ├── AuthenticationRequest.java
│   ├── AuthenticationResponse.java
│   └── RegisterRequest.java
├── config/                           # Security configuration
│   ├── ApplicationConfig.java
│   ├── JwtAuthenticationFilter.java
│   └── SecurityConfiguration.java
├── demo/                            # Demo endpoints
│   └── DemoController.java
├── services/                        # Business services
│   └── JwtService.java
└── user/                           # User domain
    ├── User.java
    ├── UserRepository.java
    └── Role.java
```

## 🔧 Configuration

Key configuration options in `application.properties`:

- **Database Configuration:** PostgreSQL connection settings
- **JPA Settings:** Hibernate DDL and SQL logging
- **Security Settings:** JWT token configuration (in Java config files)

## 🧪 Testing

Run the test suite:
```bash
./mvnw test
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 👨‍💻 Author

Created by **[Yash Raj](https://github.com/Yash-Raj-5424)**

---
