# ── Stage 1: Build ────────────────────────────────────────────────────────────
FROM gradle:8.7-jdk21 AS builder

WORKDIR /app

# Cache Gradle dependencies first
COPY build.gradle settings.gradle ./
RUN gradle dependencies --no-daemon || true

# Copy source and build
COPY src ./src
RUN gradle bootJar --no-daemon -x test

# ── Stage 2: Runtime ──────────────────────────────────────────────────────────
FROM eclipse-temurin:21-jre-jammy

LABEL maintainer="flowforge"
LABEL description="FlowForge Workflow Engine"

# Create non-root user
RUN groupadd -r flowforge && useradd -r -g flowforge flowforge

WORKDIR /app

# Log directory
RUN mkdir -p /var/log/flowforge && chown -R flowforge:flowforge /var/log/flowforge

# Copy the built jar
COPY --from=builder /app/build/libs/*.jar app.jar

# Set ownership
RUN chown flowforge:flowforge app.jar

USER flowforge

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
  CMD curl -f http://localhost:8080/api/actuator/health || exit 1

ENTRYPOINT ["java", \
  "-XX:+UseContainerSupport", \
  "-XX:MaxRAMPercentage=75.0", \
  "--enable-preview", \
  "-Djava.security.egd=file:/dev/./urandom", \
  "-Dspring.profiles.active=${SPRING_PROFILE:-default}", \
  "-jar", "app.jar"]
