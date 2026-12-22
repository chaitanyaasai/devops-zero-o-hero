
# Stage 1: Java 21 Runtime
FROM eclipse-temurin:21-jre

# Set container working directory
WORKDIR /app

# Copy Maven-generated JAR from target folder
COPY target/*.jar app.jar

# Expose Spring Boot application port
EXPOSE 8080

# Start Spring Boot application
ENTRYPOINT ["java", "-jar", "app.jar"]
