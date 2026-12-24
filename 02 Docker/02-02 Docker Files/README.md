# Section 03 – Dockerfile: Build & Package Java Microservice

## Overview

In this section, we will build a production-ready Docker image for a Java-based Spring Boot microservice using a multi-stage Dockerfile.

We will use the **Retail Store Sample Application** and Amazon Linux 2023 as our base image.

The objective is to understand how Dockerfiles are structured, how applications are compiled and packaged inside containers, and how to create lightweight and secure production images.

## What You Will Learn

- Dockerfile fundamentals and commonly used instructions.
- Multi-stage Docker builds.
- Building Java applications using Maven.
- Separating build-time and runtime dependencies.
- Creating non-root users for container security.
- Using `.dockerignore` to optimize the build context.
- Understanding Docker layer caching.
- Inspecting and validating Docker images.
- Rebuilding images without cache.
- Cleaning Docker build artifacts and unused resources.

---

## 1. Dockerfile Basics

A Dockerfile is a text file containing instructions that Docker uses to build a container image.

Common Dockerfile instructions include:

| Instruction | Purpose |
|---|---|
| FROM | Defines the base image. |
| RUN | Executes commands during image building. |
| WORKDIR | Sets the working directory. |
| COPY | Copies files into the image. |
| ENV | Defines environment variables. |
| USER | Specifies the user running container processes. |
| VOLUME | Defines a mount point. |
| EXPOSE | Documents the application port. |
| ENTRYPOINT | Defines the default startup command. |

![Dockerfile Basics](./images/01-Dockerfile-Basics.png)

---

## 2. Multi-Stage Docker Builds

Multi-stage builds allow us to use multiple stages within a single Dockerfile.

Instead of including all development and build dependencies in the final image, we separate the build environment from the runtime environment.

### Build Stage

The build stage contains:

- Source code
- Maven
- Java development dependencies
- Build utilities
- Application compilation process

### Package Stage

The package stage contains:

- Java runtime
- Required runtime dependencies
- Application JAR file
- Non-root application user

Only the compiled application artifact is transferred from the build stage to the package stage.

![Multi Stage Docker Builds](./images/02-Multi-Stage-Docker-Builds.png)

### Why Multi-Stage Builds?

- Smaller production images.
- No unnecessary build tools in the final image.
- Reduced attack surface.
- Better separation of build and runtime environments.
- More efficient application deployments.

---

## 3. Multi-Stage Dockerfile Implementation

We will now implement a multi-stage Dockerfile for the Retail Store Sample Application.

**Application directory:**

`retail-store-sample-app-1.2.4/src/ui`

### Build Stage and Package Stage

![Multi Stage Dockerfile Implementation](./images/03-Multi-Stage-Dockerfile-Build-and-Package.png)

### Step 3.1 – Build Stage

The build stage compiles the Spring Boot application and generates the executable JAR file.

```dockerfile
# Build Stage
FROM public.ecr.aws/amazonlinux/amazonlinux:2023 AS build-env

# Install build dependencies
RUN dnf --setopt=install_weak_deps=False install -q -y \
    maven \
    java-21-amazon-corretto-headless \
    which \
    tar \
    gzip \
    && dnf clean all

VOLUME /tmp
WORKDIR /

# Copy Maven configuration
COPY .mvn .mvn
COPY mvnw .
COPY pom.xml .

# Download dependencies
RUN ./mvnw dependency:go-offline -B -q

# Copy application source code
COPY ./src ./src

# Build application and generate JAR
RUN ./mvnw -DskipTests package -q && \
    mv /target/ui-0.0.1-SNAPSHOT.jar /app.jar
```

**What happens here?**

1. Amazon Linux 2023 is used as the base image.
2. Maven and Java dependencies are installed.
3. Maven configuration files are copied.
4. Application dependencies are downloaded.
5. Source code is copied into the build environment.
6. Maven compiles and packages the application.
7. The resulting JAR file is stored as `/app.jar`.

### Step 3.2 – Package Stage

The package stage creates the final production image.

```dockerfile
# Package Stage
FROM public.ecr.aws/amazonlinux/amazonlinux:2023

# Install runtime dependencies
RUN dnf --setopt=install_weak_deps=False install -q -y \
    java-21-amazon-corretto-headless \
    shadow-utils \
    && dnf clean all

# Install full curl utilities
RUN dnf -q -y swap libcurl-minimal libcurl-full \
    && dnf -q -y swap curl-minimal curl-full

# Create application user
ENV APPUSER=appuser
ENV APPUID=1000
ENV APPGID=1000

RUN useradd \
    --home "/app" \
    --create-home \
    --user-group \
    --uid "$APPUID" \
    "$APPUSER"

# Application environment
ENV JAVA_TOOL_OPTIONS=
ENV SPRING_PROFILES_ACTIVE=prod

WORKDIR /app
USER appuser

# Copy license and attribution files
COPY ./ATTRIBUTION.md ./LICENSES.md

# Copy application JAR from build stage
COPY --chown=appuser:appuser --from=build-env /app.jar .

# Application port
EXPOSE 8080

# Start application
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar /app/app.jar"]
```

**What happens here?**

1. A fresh Amazon Linux 2023 image is used.
2. Only the Java runtime and required utilities are installed.
3. A dedicated non-root application user is created.
4. The working directory is configured.
5. Only the compiled JAR is copied from the build stage.
6. The application starts on port 8080.

**Important:** The final image does not contain Maven or the original application source code.

---

## 4. .dockerignore – Optimize Build Context

The `.dockerignore` file prevents unnecessary files and directories from being sent to Docker during image builds.

Create a `.dockerignore` file in the UI project directory.

```dockerignore
Dockerfile
docker-compose.yml
target/
.idea/
scripts/
chart/
```

### Why use .dockerignore?

- Reduces build context size.
- Avoids transferring unnecessary files.
- Prevents unwanted build artifacts from entering the image.
- Improves Docker build efficiency.

---

## 5. Build the Docker Image

Navigate to the UI microservice directory.

```bash
cd retail-store-sample-app-1.2.4/src/ui
```

Verify the Dockerfile:

```bash
ls Dockerfile
cat Dockerfile
```

Build the Docker image:

```bash
docker build -t retail-ui:9.0.0 .
```

Here:

| Parameter | Description |
|---|---|
| docker build | Builds the Docker image. |
| -t | Assigns a name and tag. |
| retail-ui | Image name. |
| 9.0.0 | Image version. |
| . | Current directory as build context. |

---

## 6. Run the Docker Container

Once the image has been built, create and start a container.

```bash
docker run -d \
  --name retail-ui \
  -p 8080:8080 \
  retail-ui:9.0.0
```

Verify the container:

```bash
docker ps
```

### Access the Application

Open the following endpoints:

**Application Health**

```text
http://<EC2-Instance-Public-IP>:8080/actuator/health
```

**Application Topology**

```text
http://<EC2-Instance-Public-IP>:8080/topology
```

Expected health response, if the actuator endpoint is enabled:

```json
{
  "status": "UP"
}
```

**Note:** Ensure that inbound TCP port 8080 is allowed in the EC2 Security Group before accessing the application externally.

---

## 7. Validate the Multi-Stage Build

We can verify that Docker has executed both stages during the build.

```bash
docker build -t retail-ui:9.0.0 .
```

### Important Build Observations

| Build Operation | Expected Result |
|---|---|
| Build stage | Maven and Java dependencies installed. |
| Dependency resolution | Maven dependencies downloaded. |
| Application compilation | Spring Boot JAR generated. |
| Package stage | Runtime dependencies installed. |
| Artifact transfer | JAR copied using `COPY --from=build-env`. |
| Final image | Runtime-ready image generated. |

### What Makes This Image Production-Optimized?

- Maven is not included in the final image.
- Source code is not included in the final image.
- Only runtime dependencies are retained.
- Application runs using a non-root user.

---

## 8. Inspect the Final Container

We can inspect the running container to understand what is included in the final image.

List running containers:

```bash
docker ps
```

Connect to the container:

```bash
docker exec -it retail-ui sh
```

Inside the container, execute:

```bash
# Verify Maven is unavailable
command -v mvn

# Verify source directory is absent
ls /src

# Check application directory
ls /app
```

Expected observations:

- Maven should not be installed in the final image.
- The original source directory should not exist.
- The application JAR should be available inside `/app`.

Exit the container:

```bash
exit
```

---

## 9. Docker Layer Caching

Docker builds images using layers.

Most Dockerfile instructions such as `RUN`, `COPY`, and `ENV` contribute to the image's layered build structure.

When we execute the same build command again without changing the relevant inputs, Docker can reuse previously generated layers.

```bash
docker build -t retail-ui:9.0.0 .
```

### What Happens During a Cached Build?

You may observe output similar to:

```text
=> CACHED [build-env 2/9] RUN dnf install ...
=> CACHED [build-env 3/9] COPY .mvn .mvn
=> CACHED [build-env 6/9] RUN ./mvnw dependency:go-offline
=> CACHED [build-env 8/9] RUN ./mvnw package
=> CACHED [stage-1 7/7] COPY --from=build-env /app.jar .
```

### Benefits of Docker Layer Caching

| Benefit | Description |
|---|---|
| Faster builds | Reuses unchanged layers. |
| Faster development | Avoids unnecessary rebuilds. |
| Efficient deployments | Reduces repeated image processing. |
| Better optimization | Encourages logical Dockerfile structure. |

### Example Build Results

| Build Type | Observed Duration |
|---|---:|
| Initial build | ~110 seconds |
| Cached build | ~0.3 seconds |
| No-cache rebuild | ~101 seconds |

*These are the timings from the demonstration environment, not guaranteed build times.*

---

## 10. Rebuild Without Docker Cache

Sometimes we want to force Docker to rebuild all applicable stages instead of reusing cached layers.

Execute:

```bash
docker build --no-cache -t retail-ui:10.0.0 .
```

This forces Docker to execute the build instructions again rather than reusing the normal build cache.

---

## 11. Docker Build Cache Cleanup

Docker provides commands to remove unused build cache.

### Remove Unused Build Cache

```bash
docker builder prune
```

Skip the confirmation prompt:

```bash
docker builder prune -f
```

### Remove All Unused Build Cache

```bash
docker builder prune --all
```

Skip confirmation:

```bash
docker builder prune --all -f
```

---

## 12. Docker System Cleanup

Docker can also remove unused containers, networks, images, and other resources.

### Standard Cleanup

```bash
docker system prune
```

### Include Unused Volumes

```bash
docker system prune --volumes
```

### Full Cleanup

```bash
docker system prune -a --volumes -f
```

**WARNING:** The last command is destructive. It can remove all unused images, stopped containers, unused networks, build cache, and unused volumes. Verify that you do not need any of these resources before executing it.

Verify remaining images:

```bash
docker images
```

---

## 13. Final Learning Outcomes

By completing this section, you should be able to:

- Create a Dockerfile for a Java-based application.
- Understand multi-stage Docker builds.
- Separate build dependencies from runtime dependencies.
- Build and execute a Spring Boot application inside a container.
- Implement non-root container execution.
- Optimize build context using `.dockerignore`.
- Understand Docker layer caching and rebuild strategies.
- Inspect production images and remove unnecessary Docker artifacts.

### Key Takeaway

A well-structured Dockerfile is not just about getting an application running inside a container. It is about creating images that are lightweight, secure, efficient, and production-ready.

**End of Section 03 – Dockerfile: Build & Package Java Microservice**