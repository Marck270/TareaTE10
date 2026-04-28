FROM eclipse-temurin:21-jdk
LABEL authors="marck"
WORKDIR /app
COPY target/*.jar app.jar
ENV DEMO=algo
ENTRYPOINT ["java", "-jar", "app.jar"]