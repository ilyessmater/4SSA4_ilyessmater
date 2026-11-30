# Étape 1 : compilation du jar Spring Boot avec Maven
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn -B -q dependency:go-offline
COPY src ./src
# Les tests sont exécutés dans Jenkins (avec MySQL) : ils ne sont pas relancés ici
RUN mvn -B -q clean package -DskipTests

# Étape 2 : image d'exécution légère (JRE seul, utilisateur non-root)
FROM eclipse-temurin:17-jre
WORKDIR /app
RUN useradd --system --uid 1001 spring
COPY --from=build /app/target/*.jar app.jar
USER spring
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
