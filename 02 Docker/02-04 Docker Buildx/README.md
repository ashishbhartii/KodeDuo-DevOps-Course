# Multi-Platform Docker Images Using Docker Buildx

Build and publish a single Docker image tag supporting both **AMD64 (x86_64)** and **ARM64 (aarch64)** architectures using Docker Buildx, BuildKit and QEMU emulation.

In this hands-on lab, we will use an Amazon Linux EC2 instance running on AMD64 architecture to build a multi-platform Docker image for the Retail Store UI microservice and push it to Docker Hub.

We will then pull and run the same image on both AMD64 and ARM64 EC2 instances.

---

## Architecture Diagrams

### 1. The Problem: Building Single-Architecture Docker Images

![Docker Buildx Problem](images/01-docker-buildx-problem.png)

### 2. The Solution: Multi-Platform Docker Images Using Buildx

![Docker Buildx Solution](images/02-docker-buildx-solution.png)

---

## Step-01: What You'll Learn

By completing this lab, you will learn how to:

1. Perform host architecture sanity checks.
2. Install and configure Docker Engine.
3. Verify Docker Buildx and BuildKit availability.
4. Install QEMU/binfmt emulators for cross-platform builds.
5. Create a multi-platform Buildx builder.
6. Authenticate with Docker Hub.
7. Build and push AMD64 and ARM64 images using one command.
8. Verify multi-platform image manifests.
9. Run and test the image on AMD64 EC2.
10. Run and test the same image on ARM64 EC2.

**Technologies Used:**
- Amazon Linux EC2
- Docker Engine
- Docker Buildx
- Docker BuildKit
- QEMU / binfmt
- Docker Hub
- AWS EC2 AMD64 and ARM64 instances

---

## Step-02: Host Sanity Check

We will use an AMD64-based Amazon Linux EC2 instance as our Docker build machine.

Verify the operating system and CPU architecture.

```bash
cat /etc/os-release | sed -n '1,6p'

# Check CPU architecture
uname -m
```

Expected architecture:

```text
x86_64
```

---

## Step-03: Install Docker Engine (Amazon Linux)

If Docker is not already installed, execute the following commands.

```bash
# Update system packages
sudo dnf update -y

# Install Docker Engine
sudo dnf install docker -y

# Enable Docker service
sudo systemctl enable docker

# Start Docker service
sudo systemctl start docker

# Add ec2-user to Docker group
sudo usermod -aG docker ec2-user

# Verify Docker installation
docker --version
```

**Important:** Exit and reconnect to the EC2 instance so that the updated group membership takes effect.

```bash
exit
```

Reconnect to your EC2 instance.

Verify Docker by running a test container.

```bash
docker run hello-world
```

---

## Step-04: Ensure Docker Buildx / BuildKit Is Available

Docker Buildx provides an extended build interface powered by BuildKit.

Check whether Buildx is available.

```bash
# Enable BuildKit
export DOCKER_BUILDKIT=1

# Verify Buildx
docker buildx version
```

If the command is unavailable, install or enable the Docker Buildx CLI plugin using the installation instructions for your Docker Engine and Amazon Linux version.

---

## Step-05: Install QEMU / binfmt Emulators

Since our build machine runs on AMD64 architecture, we need QEMU emulation to build images for ARM64.

Install the binfmt handlers.

```bash
# Install all supported architecture emulators
docker run --privileged --rm tonistiigi/binfmt --install all
```

Alternatively, install specific architecture emulators.

```bash
docker run --privileged --rm tonistiigi/binfmt --install arm64,amd64
```

**Important Note:**

If the EC2 host reboots and cross-architecture emulation stops working, execute the following command again.

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

---

## Step-06: Create a Multi-Platform Buildx Builder

Create a dedicated Buildx builder that uses BuildKit inside a Docker container.

```bash
# Create a multi-architecture builder
docker buildx create \
  --name multiarch \
  --driver docker-container \
  --use

# Bootstrap the builder
docker buildx inspect --bootstrap

# List available builders
docker buildx ls
```

Ideally, the builder should support:

- linux/amd64
- linux/arm64

**Amazon Linux Note:**

On some Amazon Linux configurations, `linux/arm64` might not appear in the builder's platform list. This does not necessarily mean the multi-platform build will fail.

We will verify the actual published image platforms using `docker buildx imagetools inspect` after pushing the image.

---

## Step-07: Docker Hub Login and Environment Variables

Configure the Docker Hub repository details.

```bash
# Docker Hub configuration
export DOCKERHUB_USER="your-dockerhub-username"

# Repository name
export DH_REPO="retail-ui-multiarch"

# Image version
export TAG="1.0.0"
```

Update the username with your actual Docker Hub username.

For example:

```bash
export DOCKERHUB_USER="your-dockerhub-username"
export DH_REPO="retail-ui-multiarch"
export TAG="1.0.0"
```

### Define the Docker Image

```bash
# Construct complete image name
export IMAGE="${DOCKERHUB_USER}/${DH_REPO}:${TAG}"

# Verify image name
echo $IMAGE
```

Expected format:

```text
your-dockerhub-username/retail-ui-multiarch:1.0.0
```

### Login to Docker Hub

```bash
docker login -u "${DOCKERHUB_USER}"
```

Enter your Docker Hub password or Personal Access Token when prompted.

---

## Step-08: Download the Retail Store UI Application

We will use the Retail Store Sample Application provided by AWS Containers.

GitHub Repository:

https://github.com/aws-containers/retail-store-sample-app

Download the application source code.

```bash
# Create working directory
mkdir demo-multiarch

# Navigate into directory
cd demo-multiarch

# Download application source
wget https://github.com/aws-containers/retail-store-sample-app/archive/refs/tags/v1.3.0.zip

# Extract application
unzip v1.3.0.zip

# Navigate to UI microservice source
cd retail-store-sample-app-1.3.0/src/ui
```

Review the Dockerfile.

```bash
cat Dockerfile
```

This Dockerfile will be used to build the UI microservice for both AMD64 and ARM64 architectures.

---

## Step-09: Build and Push Multi-Platform Docker Images

Now comes the most important part of this lab.

We will use Docker Buildx to build images for two different CPU architectures and push them under a single Docker Hub tag.

Execute:

```bash
DOCKER_BUILDKIT=1 docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t "${IMAGE}" \
  --push .
```

### What Happens Internally?

1. Docker Buildx reads the Dockerfile.
2. BuildKit prepares the build environment.
3. The AMD64 image is built for `linux/amd64`.
4. QEMU emulates ARM64 instructions to build the `linux/arm64` image.
5. Both architecture-specific images are pushed to Docker Hub.
6. Docker publishes a multi-platform manifest list under the same image tag.

**Important Note: Build Duration**

The first build can take considerable time.

In our demonstration, the build took approximately 37 minutes (2,236 seconds).

The ARM64 build is slower because it uses QEMU emulation on an AMD64 host. Depending on the workload, emulated builds can be several times slower than native builds.

BuildKit layer caching can significantly improve subsequent builds.

### Sample Build Output

```text
[+] Building 2236.4s (35/35) FINISHED

[linux/amd64 build-env] ...
[linux/arm64 build-env] ...

=> exporting to image
=> exporting layers
=> exporting manifest
=> exporting manifest list

=> pushing layers
=> pushing manifest for docker.io/your-dockerhub-username/retail-ui-multiarch:1.0.0
```

**Expected Result:** One Docker Hub image tag containing both AMD64 and ARM64 platform images.

---

## Step-10: Verify the Multi-Platform Image Manifest

After the build and push operation completes, verify the image manifest.

```bash
docker buildx imagetools inspect "${IMAGE}"
```

The output should contain entries for both architectures.

### Expected Output (Illustrative)

```text
Name:      docker.io/your-dockerhub-username/retail-ui-multiarch:1.0.0

MediaType: application/vnd.oci.image.index.v1+json

Manifests:

  Platform: linux/amd64

  Platform: linux/arm64
```

You may also see additional `unknown/unknown` entries representing BuildKit attestation manifests. These are not additional runnable CPU architectures.

**Key Observation:**

We have successfully published two architecture-specific images under one Docker Hub tag.

Docker automatically selects the appropriate image based on the host architecture when the image is pulled.

---

## Step-11: AMD64 – Run and Test the Docker Container

Now let's test the published multi-platform image on an AMD64 EC2 instance.

Make sure you are using your original AMD64 Amazon Linux EC2 instance.

### List Existing Containers

```bash
docker ps
```

### Run the Container

```bash
docker run \
  --name myapp1-amd64 \
  -p 8888:8080 \
  -d "${IMAGE}"
```

### Verify the Container

```bash
# List containers
docker ps

# List downloaded images
docker images
```

### Access the Application

Open the following URL in your browser:

```text
http://<AMD64-EC2-Public-IP>:8888
```

**Observation:**

The application should be accessible using the AMD64 image selected automatically by Docker.

---

## Step-12: ARM64 – Create an ARM64 EC2 Instance and Run the Container

Now we will validate the same Docker Hub image on ARM64 hardware.

### Step-12-01: Create an ARM64 EC2 Instance

Create a new EC2 instance with:

- Operating System: Amazon Linux
- Architecture: ARM64
- Instance family: AWS Graviton-based instance

Make sure the security group allows inbound traffic on TCP port `8889` from your testing IP.

### Verify Host Architecture

Connect to the newly created ARM64 EC2 instance.

```bash
# Verify operating system
cat /etc/os-release | sed -n '1,6p'

# Verify CPU architecture
uname -m
```

Expected architecture:

```text
aarch64
```

### Install Docker Engine

```bash
# Update system packages
sudo dnf update -y

# Install Docker
sudo dnf install docker -y

# Enable Docker
sudo systemctl enable docker

# Start Docker
sudo systemctl start docker

# Add ec2-user to Docker group
sudo usermod -aG docker ec2-user

# Verify Docker installation
docker --version
```

Exit and reconnect to the EC2 instance.

```bash
exit
```

Verify Docker using a test container.

```bash
docker run hello-world
```

### Step-12-02: Run and Test the ARM64 Container

Configure the image name again on the ARM64 instance because shell environment variables from the AMD64 instance are not automatically available here.

```bash
# Configure Docker Hub image
export DOCKERHUB_USER="your-dockerhub-username"
export DH_REPO="retail-ui-multiarch"
export TAG="1.0.0"

# Construct image name
export IMAGE="${DOCKERHUB_USER}/${DH_REPO}:${TAG}"
```

Run the Docker container.

```bash
docker run \
  --name myapp1-arm64 \
  -p 8889:8080 \
  -d "${IMAGE}"
```

Docker will automatically pull the ARM64 image because the host is running on ARM64 architecture.

### Verify the Container

```bash
# List containers
docker ps

# List downloaded images
docker images
```

### Access the Application

Open the following URL:

```text
http://<ARM64-EC2-Public-IP>:8889
```

**Observation:**

The same Docker Hub image tag successfully runs on ARM64 hardware without requiring a separate image tag or manually specifying the architecture.

---

## Final Outcome

Congratulations! You have successfully built and deployed a multi-platform Docker image using Docker Buildx.

| Component | Architecture |
|---|---|
| Build EC2 | AMD64 |
| Docker Buildx | Multi-platform |
| QEMU | ARM64 emulation |
| Docker Hub | Single image tag |
| Published Image 1 | linux/amd64 |
| Published Image 2 | linux/arm64 |
| Test Environment 1 | AMD64 EC2 |
| Test Environment 2 | ARM64 EC2 |

### Key Takeaways

- Traditional Docker builds generally target the builder's platform by default.
- Docker Buildx enables multi-platform image builds.
- QEMU enables cross-architecture emulation.
- BuildKit powers the image-building process.
- Docker manifest lists allow multiple architecture-specific images to be published under a single tag.
- Docker automatically selects the appropriate image architecture when pulling an image.

---

## Additional References

**1. AWS Retail Store Sample Application**

https://github.com/aws-containers/retail-store-sample-app

**2. Docker Buildx Documentation**

https://docs.docker.com/build/buildx/

**3. Docker Multi-Platform Builds**

https://docs.docker.com/build/building/multi-platform/

**4. Docker BuildKit Documentation**

https://docs.docker.com/build/buildkit/

**5. Docker Hub**

https://hub.docker.com/

---

*End of Docker Buildx Hands-on Lab – KodeDuo*