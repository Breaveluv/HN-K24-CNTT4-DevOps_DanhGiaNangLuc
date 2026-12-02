# Giai đoạn 1: Build ứng dụng bằng Gradle và JDK 17
FROM gradle:8.7-jdk17 AS builder

WORKDIR /app

COPY . .

RUN chmod +x gradlew
RUN ./gradlew bootJar --no-daemon

# Lấy JAR Spring Boot, bỏ qua JAR plain nếu có
RUN find build/libs -maxdepth 1 -type f -name "*.jar" \
    ! -name "*-plain.jar" \
    -exec cp {} /tmp/shoplite.jar \;

# Giai đoạn 2: Chạy ứng dụng chỉ bằng JRE 17
FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

# Tạo user thường có UID 1001
RUN addgroup -S -g 1001 appgroup \
    && adduser -S -D -u 1001 -G appgroup appuser

COPY --from=builder /tmp/shoplite.jar /app/shoplite.jar

USER 1001

EXPOSE 8080

ENV SPRING_PROFILES_ACTIVE=local

ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
