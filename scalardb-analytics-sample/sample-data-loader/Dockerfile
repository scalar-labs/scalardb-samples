# You can see sha256 hash in the following page:
# - https://hub.docker.com/_/eclipse-temurin/tags
FROM eclipse-temurin:17.0.21.1_2-jdk-resolute@sha256:9a9d08c057852d4038c9448f579bca7148ddccc85e67e265719ce0a7b9374697 AS builder

COPY . /app
WORKDIR /app

RUN chmod +x gradlew && ./gradlew installDist

FROM eclipse-temurin:17.0.21.1_2-jre-resolute@sha256:40d3f718716a41b3c0297f35b9f0d36281ebf4775f4ffb45f7b893bdc458465b

RUN export DEBIAN_FRONTEND=noninteractive \
 && apt-get update \
 && apt-get upgrade -y --no-install-recommends \
 && apt-get autoremove -y \
 && rm -rf /var/lib/apt/lists/*

COPY --from=builder /app/build/install/sample-data-loader /app
