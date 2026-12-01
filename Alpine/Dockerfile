FROM alpine:3.22

RUN apk add --no-cache openjdk21

COPY app.jar /app.jar

ENTRYPOINT ["java", "-jar", "/app.jar"]