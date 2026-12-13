# You can see sha256 hash in the following page:
# - https://hub.docker.com/_/eclipse-temurin/tags
FROM eclipse-temurin:21.0.13.1_2-jre-resolute@sha256:894c3a4a5504a844f6b51d2c6c4b15cff27b5a87641cb8d2d89c810a82782be2

RUN export DEBIAN_FRONTEND=noninteractive \
 && apt-get update \
 && apt-get upgrade -y --no-install-recommends \
 && apt-get autoremove -y \
 && rm -rf /var/lib/apt/lists/* \
 && groupadd -r --gid 201 scalar \
 && useradd -r --uid 201 -g scalar -s /usr/sbin/nologin scalar

WORKDIR /

ADD customer-service.tar .

WORKDIR /customer-service

USER 201:201

# The configuration file is deliberately not copied in. It is mounted at
# /customer-service/database.properties by docker-compose, and the config path is passed by the
# compose `command`, so that the same image runs against both deployment patterns.
ENTRYPOINT ["./bin/customer-service"]

EXPOSE 10010
