# MyApp - Spring Boot Application

A Spring Boot REST API application demonstrating basic web endpoints with security configuration.

## Prerequisites

- Java 25 or higher
- Maven 3.6+ (or use the included Maven Wrapper)

## Getting Started

### Running the Application

You can run the application using Maven:

```bash
./mvnw spring-boot:run
```

Or using the Maven Wrapper on Windows:

```bash
mvnw.cmd spring-boot:run
```

The application will start on `http://localhost:8080` by default.

### Building the Application

To build the project:

```bash
./mvnw clean package
```

This will create a JAR file in the `target` directory that can be run with:

```bash
java -jar target/myapp-0.0.1-SNAPSHOT.jar
```

## API Endpoints

The application exposes the following REST endpoints:

- **GET /** - Returns a greeting message
  ```bash
  curl http://localhost:8080/
  ```

- **GET /workout** - Returns a workout message
  ```bash
  curl http://localhost:8080/workout
  ```

## Security

The application uses Spring Security with HTTP Basic Authentication. All endpoints require authentication.

**Default Credentials:**
- Username: `user`
- Password: `password`

To access protected endpoints, include the credentials in your request:

```bash
curl -u user:password http://localhost:8080/
```

## Actuator Endpoints

Spring Boot Actuator is configured and all endpoints are exposed. You can access health and other management endpoints at:

- Health: `http://localhost:8080/actuator/health`
- Info: `http://localhost:8080/actuator/info`
- All endpoints: `http://localhost:8080/actuator`

**Note:** Actuator endpoints also require authentication using the same credentials.

## Project Structure

```
src/
├── main/
│   ├── java/com/example/myapp/
│   │   ├── MyappApplication.java          # Main application class
│   │   ├── rest/
│   │   │   └── InitialRestController.java # REST controller
│   │   └── security/
│   │       └── SecurityConfig.java        # Security configuration
│   └── resources/
│       └── application.properties         # Application configuration
└── test/
    └── java/com/example/myapp/
        └── MyappApplicationTests.java     # Test classes
```

## Technologies Used

- **Spring Boot** 4.0.2
- **Spring Web MVC** - REST API support
- **Spring Security** - Authentication and authorization
- **Spring Boot Actuator** - Application monitoring and management
- **Spring Boot DevTools** - Development tools for faster iteration
- **Maven** - Build and dependency management

## Configuration

Application configuration is managed in `src/main/resources/application.properties`:

- `spring.application.name=myapp` - Application name
- `management.endpoints.web.exposure.include=*` - Expose all actuator endpoints
- `management.info.env.enabled=true` - Enable environment info

## Development

The project includes Spring Boot DevTools for enhanced development experience:
- Automatic application restart on code changes
- LiveReload support
- Property defaults for development

## Testing

Run tests with:

```bash
./mvnw test
```

## License

This is a demo project for Spring Boot.
