FROM eclipse-temurin:25-jdk-alpine AS source

WORKDIR /workspace

COPY gradlew settings.gradle.kts build.gradle.kts ./
COPY gradle ./gradle
COPY src ./src

RUN sed -i 's/\r$//' ./gradlew && chmod +x ./gradlew

FROM source AS test-runner

RUN ./gradlew test --tests com.cloudcomment.site.api.SiteControllerTests --test-dry-run --no-daemon

FROM source AS build

RUN ./gradlew bootJar --no-daemon

FROM eclipse-temurin:25-jre-alpine

WORKDIR /app

COPY --from=build /workspace/build/libs/*.jar /app/app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/app.jar"]
