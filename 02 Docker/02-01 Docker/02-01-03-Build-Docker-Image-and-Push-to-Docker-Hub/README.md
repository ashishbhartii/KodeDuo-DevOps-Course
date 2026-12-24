# 02-03 | Build, Tag and Push Docker Images to Docker Hub

## Overview

In this practical exercise, we will learn how to create a customised Docker image from an existing application source code, run the image as a container, and publish it to Docker Hub.

In the previous lesson, we downloaded an existing Retail Store UI image from Docker Hub and ran it as a container on an AWS EC2 instance.

Now, we will take the next step.

Instead of using only a pre-built image, we will download the Retail Store application source code, make a small modification to the UI, build a new Docker image, and publish the customised image to our own Docker Hub repository.

This exercise will help us understand the complete Docker image lifecycle.

**Important:** We will use an existing Dockerfile available within the application source code. We will inspect it at a high level, but detailed explanations of Dockerfile instructions, image layers, build cache and multi-stage builds will be covered in the dedicated Docker Files module.

---

# Learning Objectives

By the end of this lesson, you should be able to:

1. Understand the relationship between application source code and Docker images.
2. Download application source code from a GitHub repository.
3. Understand the purpose of a Dockerfile at a high level.
4. Make a small modification to an application's source code.
5. Build a customised Docker image using `docker build`.
6. Understand Docker image tagging and versioning.
7. Run a customised Docker image as a container.
8. Compare two different versions of an application.
9. Authenticate with Docker Hub using the Docker CLI.
10. Push a custom Docker image to Docker Hub.
11. Verify the published image in your Docker Hub repository.

---

# Part 01: Understanding the Docker Build and Push Workflow

In this exercise, we will follow three major stages:

1. **Build:** Use the application source code and an existing Dockerfile to build a custom Docker image.
2. **Run:** Create a container from the newly built image and verify the application.
3. **Push:** Tag the image using our Docker Hub username and publish it to Docker Hub.

### Reference Architecture

![Build Docker Image and Push to Docker Hub](images/01-Build-Docker-Image-and-Push-to-Docker-Hub.png)

### Practical Workflow

```text
       Retail Application Source Code
                    |
                    |
              Dockerfile
                    |
                    |
              docker build
                    |
                    v
          Custom Docker Image
             Version 2.0.0
                    |
                    |
               docker run
                    |
                    v
           Retail UI Container
                    |
                    |
             Verify Application
                    |
                    |
              docker login
                    |
                    |
              docker push
                    |
                    v
                Docker Hub
```

### Application Used in This Lab

We will use the AWS Retail Store Sample Application.

Source repository:

https://github.com/aws-containers/retail-store-sample-app

For reproducibility, we will use the application release:

`v1.2.4`

The UI component of this application will be used to build our customised Docker image.

---

# Part 02: Prerequisites

Before starting the exercise, ensure that you have:

1. An AWS account.
2. An Amazon Linux 2023 EC2 instance.
3. Docker Engine installed and running.
4. SSH connectivity to the EC2 instance.
5. Outbound internet connectivity.
6. A Docker Hub account.
7. Basic knowledge of Linux commands.

We will use the same EC2 environment created in Lesson 02-01.

## 2.1 Verify Docker Installation

Execute:

```bash
docker version
```

Verify the Docker daemon:

```bash
sudo systemctl status docker
```

Check the currently available images:

```bash
docker images
```

---

# Part 03: Create a Docker Hub Account

If you do not already have a Docker Hub account, create one.

Visit:

https://hub.docker.com/

1. Select Sign Up.
2. Create your Docker Hub account.
3. Verify your email address.
4. Sign in to Docker Hub.
5. Note down your Docker Hub username.

We will use this username when tagging and publishing our custom image.

**Important:** Public images can generally be downloaded without signing in. However, authentication is required to publish images to your Docker Hub account.

---

# Part 04: Authenticate with Docker Hub

Before pushing images, let's verify that Docker can authenticate with Docker Hub.

## 4.1 Check Docker Version

```bash
docker version
```

## 4.2 Log In to Docker Hub

```bash
docker login
```

Enter your Docker Hub username and the requested authentication credentials.

For better security, use a Docker Hub Personal Access Token (PAT) with the required permissions instead of your account password.

Never share your access token or commit it to the GitHub repository.

For an interactive login, Docker will securely request the credentials.

Verify that the login operation succeeds.

## 4.3 Logout (Optional)

```bash
docker logout
```

We will remain authenticated during the image publishing exercise.

---

# Part 05: Download the Retail Application Source Code

Now let's download the application source code that we will use to build our custom Docker image.

## 5.1 Create a Working Directory

Connect to your EC2 instance and execute:

```bash
mkdir -p ~/demo-docker-build

cd ~/demo-docker-build
```

This creates a dedicated working directory for our Docker image build exercise.

## 5.2 Download the Application Source Code

We will download the `v1.2.4` release archive from the AWS Retail Store Sample Application repository.

Execute:

```bash
curl -L --fail --show-error \
  -o v1.2.4.zip \
  https://github.com/aws-containers/retail-store-sample-app/archive/refs/tags/v1.2.4.zip
```

## 5.3 Install Unzip (If Required)

```bash
sudo dnf install unzip -y
```

## 5.4 Extract the Application Source Code

```bash
unzip v1.2.4.zip
```

Navigate to the extracted directory:

```bash
cd retail-store-sample-app-1.2.4
```

Verify the application structure:

```bash
ls -l
```

You should find the application components, including the `src` directory.

## 5.5 Navigate to the UI Application

Execute:

```bash
cd ~/demo-docker-build/retail-store-sample-app-1.2.4/src/ui
```

Verify the directory contents:

```bash
ls -l
```

You should find the UI application files, including:

- Dockerfile
- pom.xml
- mvnw
- .mvn
- src
- LICENSES.md
- ATTRIBUTION.md

**Note:** The exact source tree can vary between application releases. Always verify the files before proceeding.

---

# Part 06: Modify the Retail Store UI Application

Now we will make a small modification to the existing application.

The objective is to differentiate our customised application from the original Retail Store UI.

We will modify the text displayed on the home page.

## 6.1 Navigate to the UI Template

Execute:

```bash
cd ~/demo-docker-build/retail-store-sample-app-1.2.4/src/ui/src/main/resources/templates
```

Verify that the home page template exists:

```bash
ls -l home.html
```

## 6.2 Inspect the Existing Text

Search for the existing text:

```bash
grep -n 'Secret Shop' home.html
```

The original application contains the following text:

```html
The most public <span class="text-primary-400">Secret Shop</span>
```

## 6.3 Modify the Application

We will update the displayed text to:

```html
The most public <span class="text-primary-400">Secret Shop - V2 Version</span>
```

You can modify the file using a text editor:

```bash
nano home.html
```

Find the original text and append:

` - V2 Version`

Save the changes and exit.

Alternatively, if the original HTML text matches exactly, execute:

```bash
sed -i 's/Secret Shop<\/span>/Secret Shop - V2 Version<\/span>/' home.html
```

## 6.4 Verify the Modification

Execute:

```bash
grep -n 'Secret Shop' home.html
```

You should now find the modified text:

```html
The most public <span class="text-primary-400">Secret Shop - V2 Version</span>
```

**Expected outcome:** The UI source code now contains our custom V2 modification.

---

# Part 07: Review the Existing Dockerfile

Now that we have modified the source code, let's locate the Dockerfile used to build the UI application.

Navigate back to the UI source directory:

```bash
cd ~/demo-docker-build/retail-store-sample-app-1.2.4/src/ui
```

Verify that the Dockerfile exists:

```bash
ls -l Dockerfile
```

Display its contents:

```bash
cat Dockerfile
```

### What Is the Purpose of This Dockerfile?

At a high level, the Dockerfile contains the instructions required to package the UI application into a Docker image.

It describes:

- The base environment used for building the application.
- The dependencies required to compile the application.
- How application source code is copied into the build environment.
- How the application package is generated.
- The runtime environment used to execute the application.
- The application startup command.

The supplied UI Dockerfile uses a multi-stage build approach, separating the application build environment from its runtime environment.

We will discuss this architecture and the individual Dockerfile instructions in detail in the next dedicated module:

**03 – Docker Files and Image Optimisation**

For now, our focus is on building and publishing the application image.

---

# Part 08: Build the Custom Docker Image

Now let's build a new Docker image containing our modified Retail Store UI application.

## 8.1 Verify the Current Directory

Ensure that you are inside the directory containing the Dockerfile.

```bash
pwd
```

Expected directory:

```text
/home/ec2-user/demo-docker-build/retail-store-sample-app-1.2.4/src/ui
```

Verify the Dockerfile:

```bash
ls -l Dockerfile
```

## 8.2 Build the Docker Image

Execute:

```bash
docker build -t retail-store-sample-ui:2.0.0 .
```

Let's understand the command:

| Component | Explanation |
|---|---|
| `docker build` | Builds a Docker image |
| `-t` | Assigns a name and tag to the image |
| `retail-store-sample-ui` | Local image name |
| `2.0.0` | Image version |
| `.` | Current directory used as the build context |

Docker reads the Dockerfile and executes its instructions to create the image.

**Important:** The build context is the current directory. Docker uses the files available in this context when processing the Dockerfile.

The build may take several minutes depending on EC2 resources and network connectivity.

## 8.3 Verify the Built Image

Once the build completes:

```bash
docker images
```

You should find an image similar to:

```text
REPOSITORY                 TAG
retail-store-sample-ui     2.0.0
```

You can also inspect the image:

```bash
docker image inspect retail-store-sample-ui:2.0.0
```

**Expected outcome:** The customised Retail Store UI image is available in the local Docker image store.

---

# Part 09: Run the Customised Docker Image

Before publishing the image, we should verify that the application works correctly.

## 9.1 Run the V2 Container

Execute:

```bash
docker run -d \
  --name retail-ui-v2 \
  -p 8889:8080 \
  retail-store-sample-ui:2.0.0
```

Here:

- Container name: `retail-ui-v2`
- Host port: `8889`
- Container port: `8080`
- Image: `retail-store-sample-ui:2.0.0`

The application is expected to listen on port 8080 inside the container.

## 9.2 Verify the Container

```bash
docker ps
```

Check the application logs:

```bash
docker logs retail-ui-v2
```

## 9.3 Configure the EC2 Security Group

If the port is not already allowed, add an inbound security group rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| Custom TCP | TCP | 8889 | My IP |

Avoid opening the port to the entire internet unnecessarily.

## 9.4 Access the Modified Application

Open:

```text
http://<EC2_PUBLIC_IP>:8889
```

You should be able to access the modified Retail Store UI.

Verify that the text includes:

`Secret Shop - V2 Version`

---

# Part 10: Compare the Original and Customised Application

One of the best ways to understand image versioning is to run two versions of the same application simultaneously.

If the original V1 image is still available locally, run it using a different host port.

```bash
docker run -d \
  --name retail-ui-v1 \
  -p 8888:8080 \
  stacksimplify/retail-store-sample-ui:1.0.0
```

Now we have:

| Parameter | Original Application | Modified Application |
|---|---|---|
| Image | `retail-store-sample-ui:1.0.0` | `retail-store-sample-ui:2.0.0` |
| Container | `retail-ui-v1` | `retail-ui-v2` |
| Host Port | 8888 | 8889 |
| Container Port | 8080 | 8080 |

Access both versions:

**Original Version:**

```text
http://<EC2_PUBLIC_IP>:8888
```

**Modified Version:**

```text
http://<EC2_PUBLIC_IP>:8889
```

Observe the difference between the two application versions.

**Important:** The original V1 image is an independently published image. Our locally built V2 image is based on the source code and Dockerfile used in this exercise. They are separate image artifacts.

---

# Part 11: Tag the Custom Docker Image

Now that our customised image is working, we can prepare it for publishing.

Docker Hub requires the image reference to include your Docker Hub username or organisation namespace.

The general syntax is:

```bash
docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
```

## 11.1 Set Your Docker Hub Username

Replace the example below with your actual Docker Hub username:

```bash
export DOCKERHUB_USERNAME=your-dockerhub-username
```

Verify:

```bash
echo "$DOCKERHUB_USERNAME"
```

## 11.2 Tag the Image

Execute:

```bash
docker tag retail-store-sample-ui:2.0.0 \
  "$DOCKERHUB_USERNAME/retail-store-sample-ui:2.0.0"
```

This creates another reference to the same local image, using the Docker Hub repository name.

## 11.3 Verify the Image Tag

```bash
docker images
```

You should now see both references:

```text
retail-store-sample-ui                         2.0.0
your-dockerhub-username/retail-store-sample-ui 2.0.0
```

Both references point to the same underlying local image.

---

# Part 12: Push the Docker Image to Docker Hub

Now that the image has been tagged with our Docker Hub username, we can publish it.

## 12.1 Authenticate with Docker Hub

Execute:

```bash
docker login
```

Enter your Docker Hub credentials or use an appropriate Personal Access Token.

If you have already authenticated in Part 04, you do not need to log in again.

## 12.2 Push the Image

Execute:

```bash
docker push "$DOCKERHUB_USERNAME/retail-store-sample-ui:2.0.0"
```

Docker will upload the image layers to the corresponding Docker Hub repository.

Layers already available in the destination repository may not need to be uploaded again.

**Expected outcome:** Docker successfully pushes the customised image to Docker Hub.

---

# Part 13: Verify the Published Image on Docker Hub

Let's verify that our image has been successfully published.

## 13.1 Open Docker Hub

Visit:

https://hub.docker.com/repositories

Sign in using your Docker Hub account.

Navigate to your repositories.

You should find:

`retail-store-sample-ui`

Open the repository and verify the published tag:

`2.0.0`

## 13.2 Verify Using Docker CLI

You can also check the remote image using:

```bash
docker manifest inspect \
  "$DOCKERHUB_USERNAME/retail-store-sample-ui:2.0.0"
```

This checks whether the registry exposes the requested image manifest.

If the manifest is available, the published image can be retrieved using:

```bash
docker pull "$DOCKERHUB_USERNAME/retail-store-sample-ui:2.0.0"
```

**Expected outcome:** The customised Retail Store UI image is available in your Docker Hub repository.

---

# Part 14: Common Troubleshooting Scenarios

## Issue 01: Docker Build Fails

Check the following:

- Ensure you are in the directory containing the Dockerfile.
- Verify that all required source files exist.
- Ensure that the Docker daemon is running.
- Verify that the EC2 instance has sufficient memory and disk space.
- Check Maven dependency downloads and network connectivity.

Useful commands:

```bash
pwd
```

```bash
ls -l Dockerfile
```

```bash
docker info
```

```bash
df -h
```

## Issue 02: Application Modification Is Not Visible

Check whether the source code was actually modified:

```bash
grep -n 'Secret Shop' \
  src/main/resources/templates/home.html
```

Remember to rebuild the image after modifying the source code.

If necessary, build again:

```bash
docker build --no-cache \
  -t retail-store-sample-ui:2.0.0 .
```

The `--no-cache` option forces Docker to rebuild without reusing cached build layers. Use it when necessary, not for every build.

## Issue 03: Container Is Not Starting

Check the container:

```bash
docker ps -a
```

Inspect the logs:

```bash
docker logs retail-ui-v2
```

Inspect the container configuration:

```bash
docker inspect retail-ui-v2
```

## Issue 04: Docker Push Fails

Possible reasons:

- Not authenticated with Docker Hub.
- Incorrect Docker Hub username.
- Repository naming issue.
- Insufficient permissions.
- Invalid or expired Personal Access Token.

Authenticate again:

```bash
docker login
```

Verify the image tag:

```bash
docker images
```

Ensure the image is tagged with your own Docker Hub namespace before pushing.

## Issue 05: Docker Build Runs Out of Resources

Building a Java application can consume considerable memory and CPU resources.

Check:

```bash
free -h
```

```bash
df -h
```

If the instance does not have enough resources, use an appropriately sized EC2 instance for the build exercise.

---

# Part 15: Cleanup

After completing the exercise, clean up the containers and resources.

## 15.1 Stop the V1 and V2 Containers

```bash
docker stop retail-ui-v1 retail-ui-v2
```

If the V1 container was not created, stop only the V2 container.

## 15.2 Remove the Containers

```bash
docker rm retail-ui-v1 retail-ui-v2
```

## 15.3 Remove Local Images (Optional)

```bash
docker rmi retail-store-sample-ui:2.0.0
```

```bash
docker rmi "$DOCKERHUB_USERNAME/retail-store-sample-ui:2.0.0"
```

Removing local image references does not delete the image already published to Docker Hub.

**Note:** If another container still references an image, remove that container before removing the image.

## 15.4 AWS Cleanup

If the EC2 instance is no longer required:

1. Navigate to the EC2 console.
2. Select the Docker lab instance.
3. Terminate the instance.
4. Review any remaining EBS volumes, snapshots and public IPv4 allocations.

---

# Expected Outcome

At the end of this exercise, you should have successfully:

- Downloaded the Retail Store application source code.
- Modified the UI application.
- Inspected the existing Dockerfile.
- Built a customised Docker image.
- Created and tested a new container.
- Compared the original and modified application versions.
- Tagged the image using your Docker Hub username.
- Authenticated with Docker Hub.
- Pushed the customised image to Docker Hub.
- Verified the published image and version.

**Final Deliverable:**

A customised and versioned Retail Store UI Docker image published to your own Docker Hub repository.

---

# What's Next?

## Module 03 – Docker Files and Image Optimisation

In the next module, we will study Dockerfiles in detail.

We will cover:

1. Dockerfile structure and execution.
2. FROM, RUN, COPY and ADD instructions.
3. WORKDIR and ENV.
4. EXPOSE and ENTRYPOINT.
5. CMD and its differences from ENTRYPOINT.
6. USER and container security.
7. Docker image layers.
8. Build cache and optimisation.
9. .dockerignore.
10. Multi-stage Docker builds.
11. Practical Dockerfile implementation.
12. Optimising our Retail Store application image.

We will use the Dockerfile from the Retail Store application as a real-world reference and build a detailed understanding of how production-oriented container images are created.

---

**Course:** KodeDuo – DevOps Engineering

**Module:** 02 – Docker and Containerisation

**Section:** 02 – Docker Commands

**Lesson:** 02-03 – Build, Tag and Push Docker Images to Docker Hub