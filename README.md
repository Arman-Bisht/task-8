# Hello Java Maven - Jenkins CI/CD Project

A simple Java Maven project demonstrating Jenkins CI/CD pipeline setup.

## Project Structure
```
hello-java-maven/
├── src/
│   └── main/
│       └── java/
│           └── HelloWorld.java
├── pom.xml
├── README.md
└── .gitignore
```

## Requirements
- Java JDK 11+
- Maven 3.6+
- Jenkins
- Docker (for Jenkins setup)

## Local Build
```bash
mvn clean package
java -cp target/classes HelloWorld
```

## Expected Output
```
Hello, Jenkins + Maven!
```

## Jenkins Setup
1. Start Jenkins with Docker:
   ```bash
   docker run -d -p 8080:8080 -p 50000:50000 --name jenkins-server jenkins/jenkins:lts
   ```

2. Configure Maven in Jenkins Global Tool Configuration

3. Create Freestyle project with Maven build step:
   - Goals: `clean package`
   - POM: `pom.xml`

## Build Success
The Jenkins build should show:
- ✅ Compilation successful
- ✅ JAR file created in target/
- ✅ BUILD SUCCESS message

---
**Task 8: Jenkins CI/CD Pipeline Demo**