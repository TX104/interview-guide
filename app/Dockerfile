FROM maven:3.9.13-eclipse-temurin-21 AS builder
WORKDIR /workspace

# Copy Maven metadata first so dependency resolution can be cached.
COPY pom.xml ./
COPY app/pom.xml app/pom.xml
COPY .mvn .mvn
COPY mvnw mvnw
COPY mvnw.cmd mvnw.cmd

RUN chmod +x mvnw && ./mvnw -pl app dependency:go-offline

# Copy the source tree after dependencies are cached.
COPY . .

RUN ./mvnw -pl app -DskipTests package

FROM eclipse-temurin:21-jre
WORKDIR /app

COPY --from=builder /workspace/app/target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
