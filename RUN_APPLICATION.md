# How to Run the QwerApplication

## Option 1: Run from IDE (Recommended)

### IntelliJ IDEA / Eclipse / VS Code
1. Open `src/main/java/com/example/qwer/QwerApplication.java`
2. Right-click on the file or the `main` method
3. Select "Run 'QwerApplication.main()'"
4. The application will start on `http://localhost:8080`

## Option 2: Install Maven and Run

### Install Maven (macOS)
```bash
# Using Homebrew
brew install maven

# Verify installation
mvn -version
```

### Run the Application
```bash
# Navigate to project directory
cd "/Users/medhanshjain/Desktop/1ST PROJECT"

# Run the application
mvn spring-boot:run
```

## Option 3: Build and Run JAR

```bash
# Build the project
mvn clean package

# Run the JAR file
java -jar target/qwer-1.0.0.jar
```

## Verify Application is Running

Once started, you should see:
- Application running on port 8080
- H2 Console available at: http://localhost:8080/h2-console
- API endpoints available at: http://localhost:8080/api/users

## Test the Application

```bash
# Test GET all users
curl http://localhost:8080/api/users

# Test create user
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name": "John Doe", "email": "john@example.com"}'
```

## Troubleshooting

### Port 8080 Already in Use
If port 8080 is already in use, change it in `application.properties`:
```properties
server.port=8081
```

### Maven Not Found
Install Maven using one of the methods above, or use your IDE to run the application directly.
