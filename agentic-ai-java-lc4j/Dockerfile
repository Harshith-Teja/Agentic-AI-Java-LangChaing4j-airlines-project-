# Stage 1: Build both Maven projects
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app

# Build the MCP server shaded JAR first
COPY airline-mcp-server ./airline-mcp-server
RUN mvn -f airline-mcp-server/pom.xml clean package -DskipTests

# Build the Spring Boot backend JAR
COPY airline-backend ./airline-backend
RUN mvn -f airline-backend/pom.xml clean package -DskipTests

# Stage 2: Lightweight runtime image
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

COPY --from=build /app/airline-mcp-server/target/airline-ops-mcp-server.jar /app/airline-ops-mcp-server.jar
COPY --from=build /app/airline-backend/target/*.jar /app/app.jar

# Cap JVM heap so Spring Boot + the MCP subprocess fit inside Render's 512 MB RAM limit
ENTRYPOINT ["java", "-Xmx300m", "-XX:MaxMetaspaceSize=128m", "-jar", "/app/app.jar"]