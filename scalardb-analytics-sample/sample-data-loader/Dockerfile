# You can see sha256 hash in the following page:
# - https://hub.docker.com/_/eclipse-temurin/tags
FROM eclipse-temurin:17.0.21.1_2-jdk-resolute@sha256:7737c8b6d29a94aaf7ae446eb5cb778a6ed324b6214415571c7e61d5b9b3e785 AS builder

COPY . /app
WORKDIR /app

RUN chmod +x gradlew && ./gradlew installDist

FROM eclipse-temurin:17.0.21.1_2-jre-resolute@sha256:56f93f071f9d14ff2994654fffae14db6d0d875f6cf13f50ec4ebf4e73ba6738

RUN export DEBIAN_FRONTEND=noninteractive \
 && apt-get update \
 && apt-get upgrade -y --no-install-recommends \
 && apt-get autoremove -y \
 && rm -rf /var/lib/apt/lists/*

COPY --from=builder /app/build/install/sample-data-loader /app
