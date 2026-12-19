# syntax=docker/dockerfile:1
FROM mcr.microsoft.com/devcontainers/java:3-21-bookworm

# The test endpoint in echo.py needs http.server from the full Python standard library.
RUN apt-get update \
    && apt-get install -y --no-install-recommends make python3 \
    && rm -rf /var/lib/apt/lists/*

# Use the standalone distribution so the launcher and runtime match CI's 25.10 line.
ARG NXF_VERSION=25.10.9
ADD --checksum=sha256:8f3e6efe3b700c298aedf45ba2d5ec0d17bd5f480362b1b46145ea6bfbe46987 --chmod=0755 \
    https://github.com/nextflow-io/nextflow/releases/download/v${NXF_VERSION}/nextflow-${NXF_VERSION}-dist /usr/local/bin/nextflow
