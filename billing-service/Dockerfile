# Build stage
FROM maven:3.10.2-eclipse-temurin-25 AS builder

WORKDIR /app

# Download dependencies
COPY pom.xml .

RUN --mount=type=cache,target=/root/.m2 \
    mvn dependency:go-offline -B

# Build application
COPY src ./src

RUN --mount=type=cache,target=/root/.m2 \
    mvn clean package -B -DskipTests

# Runtime stage
FROM eclipse-temurin:25-jre-alpine

WORKDIR /app

# Copy executable JAR
COPY --from=builder /app/target/*.jar ./app.jar

# Run as non-root user
USER 10001:10001

EXPOSE 4001
EXPOSE 9001

ENTRYPOINT ["java", "-jar", "app.jar"]
