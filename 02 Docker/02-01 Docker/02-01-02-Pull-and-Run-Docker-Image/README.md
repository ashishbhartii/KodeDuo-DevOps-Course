# 02-02 | Pull and Run Docker Images from Docker Hub

## Overview

In this practical exercise, we will learn how to pull an existing Docker image from Docker Hub and run it as a container on an AWS EC2 instance.

We will use a pre-built Retail Store UI Docker image to understand how container images are downloaded, stored locally, executed and accessed through a web browser.

In the previous lesson, we installed Docker Engine on an Amazon Linux 2023 EC2 instance. In this lesson, we will start using Docker commands to work with actual application containers.

Our primary objective is to understand the lifecycle of an existing Docker image, starting from downloading it from a container registry to running the application inside a container.

**Important:** This exercise uses an existing public Docker image. We will not create or modify a Dockerfile in this lesson. Dockerfile instructions and custom image building will be covered in the next dedicated practical exercise.

---

# Learning Objectives

By the end of this lesson, you should be able to:

1. Understand Docker Hub and its role as a container image registry.
2. Understand Docker image repositories and tags.
3. Pull a pre-built Docker image from Docker Hub.
4. Understand how Docker stores downloaded images locally.
5. Run a Docker container using an existing image.
6. Understand detached mode and container naming.
7. Configure port mapping between an EC2 host and a Docker container.
8. Access a containerised application through a web browser.
9. List and inspect running and stopped containers.
10. Access a running container's terminal for basic troubleshooting.
11. Stop, start and remove Docker containers.
12. Remove unused Docker images.

---

# Part 01: Understanding the Docker Image Lifecycle

Before executing Docker commands, let's understand the complete workflow we are going to implement.

Our practical exercise follows four major stages:

1. **Pull:** Download an existing Docker image from Docker Hub.
2. **Store:** Store the downloaded image in the local Docker image store on EC2.
3. **Run:** Create and start a Docker container using the downloaded image.
4. **Access:** Access the running application through the EC2 public IP and configured host port.

### Image Lifecycle Overview

![Docker Image Lifecycle](images/01-Docker-Image-Lifecycle.png)

### Application Used in This Lab

We will use the following public Docker image:

```text
stacksimplify/retail-store-sample-ui:1.0.0
```

This image contains a pre-built Retail Store UI application.

### Understanding the Docker Image Name

Let's break down the image reference:

```text
stacksimplify/retail-store-sample-ui:1.0.0
```

| Component | Value | Explanation |
|---|---|---|
| Namespace / Publisher | `stacksimplify` | Image publisher or namespace |
| Image Repository | `retail-store-sample-ui` | Name of the image repository |
| Tag | `1.0.0` | Identifies the image version |

**Key takeaway:** A Docker image reference identifies the publisher, repository and version of the application image we want to download and run.

---

# Part 02: Pulling a Docker Image from Docker Hub

## 2.1 What is Docker Hub?

Docker Hub is a cloud-based container image registry that allows developers and organisations to store, distribute and share Docker images.

It provides access to public and private image repositories.

For example, developers can download publicly available images such as:

- NGINX
- Redis
- MySQL
- PostgreSQL
- Ubuntu
- Node.js

We can also publish our own custom application images to Docker Hub.

For this exercise, we will download an existing Retail Store UI image.

### Reference Slide

![Pulling a Docker Image from Docker Hub](images/02-Pulling-Docker-Image-from-Docker-Hub.png)

---

## 2.2 Prerequisites

Before executing the commands, ensure that:

- You have an AWS EC2 instance running.
- Docker Engine is installed and running.
- You can connect to the EC2 instance through SSH.
- Your EC2 instance has outbound internet connectivity.

Verify Docker:

```bash
docker version
```

Verify the Docker daemon:

```bash
sudo systemctl status docker
```

If required, start the service:

```bash
sudo systemctl start docker
```

---

## 2.3 Step 01 – Check Existing Docker Images

Before downloading the image, let's check which Docker images are already available locally.

Execute:

```bash
docker images
```

Alternatively:

```bash
docker image ls
```

These commands display the Docker images currently available in the local image store.

If this is the first time you are pulling an image, the Retail Store UI image should not appear in the list.

**Expected outcome:** The image list does not contain `stacksimplify/retail-store-sample-ui`.

---

## 2.4 Step 02 – Pull the Retail Store UI Image

Execute the following command:

```bash
docker pull stacksimplify/retail-store-sample-ui:1.0.0
```

Let's understand the command:

| Component | Explanation |
|---|---|
| `docker` | Docker command-line interface |
| `pull` | Downloads an image from a registry |
| `stacksimplify/retail-store-sample-ui` | Image repository |
| `1.0.0` | Image tag |

When this command executes, Docker communicates with Docker Hub and downloads the requested image.

The image may consist of multiple layers. Docker downloads the required layers and stores them locally.

If some layers already exist locally, Docker can reuse them instead of downloading them again.

**Note:** Docker Hub authentication is generally not required for publicly accessible images. However, anonymous pull rate limits may apply.

---

## 2.5 Step 03 – Verify the Downloaded Image

Once the pull operation completes, execute:

```bash
docker images
```

You should now find the downloaded image in the local image store.

You can also filter the output:

```bash
docker images stacksimplify/retail-store-sample-ui
```

To inspect the image metadata:

```bash
docker image inspect stacksimplify/retail-store-sample-ui:1.0.0
```

This provides information such as:

- Image ID
- Repository tags
- Image creation details
- Architecture
- Operating system metadata
- Exposed ports, if declared in the image configuration

**Expected outcome:** The Retail Store UI image is successfully available in the EC2 instance's local Docker image store.

---

# Part 03: Running a Docker Container

Now that we have downloaded the Docker image, let's create and run a container from it.

## 3.1 Understanding the Docker Run Command

The `docker run` command creates and starts a new container from a specified Docker image.

General syntax:

```bash
docker run [OPTIONS] IMAGE[:TAG]
```

For our practical exercise, we will use:

```bash
docker run \
  --name myapp1 \
  -p 8888:8080 \
  -d \
  stacksimplify/retail-store-sample-ui:1.0.0
```

Let's understand the different components.

| Component | Explanation |
|---|---|
| `docker run` | Creates and starts a container |
| `--name myapp1` | Assigns a name to the container |
| `-p 8888:8080` | Maps host port 8888 to container port 8080 |
| `-d` | Runs the container in detached mode |
| Image reference | Specifies the image used to create the container |

### Understanding Detached Mode

The `-d` flag runs the container in the background.

This means the terminal is returned to the user while the container continues running.

Without detached mode, the container runs in the foreground and its attached output is displayed in the terminal.

### Understanding Port Mapping

One of the most important concepts in this exercise is port mapping.

```bash
-p 8888:8080
```

The format is:

```text
-p HOST_PORT:CONTAINER_PORT
```

In our example:

- Host Port: `8888`
- Container Port: `8080`

The application listens on port 8080 inside the container.

Docker maps incoming traffic received on EC2 host port 8888 to the application's container port 8080.

**Important:** The example assumes the Docker Hub image listens on port 8080. Verify this against the actual image before running the lab.

### Expected Outcome

The command should return a container ID, indicating that Docker has created the container and started it.

---

# Part 04: Accessing the Retail Store Application

Now that the container is running, let's access the application through a web browser.

## 4.1 Configure the EC2 Security Group

Before accessing the application externally, we need to ensure that the EC2 security group allows inbound traffic on the host port.

Navigate to:

AWS Console → EC2 → Instances → Select Your Instance → Security → Security Groups → Edit Inbound Rules.

Add the following rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| Custom TCP | TCP | 8888 | My IP |

Save the inbound rule.

**Security recommendation:** Restrict the source to your public IP rather than exposing the application port to everyone.

## 4.2 Access the Application Through a Browser

Copy the public IPv4 address of your EC2 instance.

Open your browser and enter:

```text
http://<EC2_PUBLIC_IP>:8888
```

Replace `<EC2_PUBLIC_IP>` with the actual public IPv4 address of your EC2 instance.

If everything is configured correctly, you should be able to access the Retail Store UI.

### Application Access Flow

```text
          User Browser
                |
                |
       http://EC2_PUBLIC_IP:8888
                |
                |
         AWS EC2 Instance
                |
                |
         Host Port: 8888
                |
                |
         Docker Port Mapping
                |
                |
       Container Port: 8080
                |
                |
        Retail Store UI
```

**Important:** The host port and container port are different. The browser communicates with the EC2 public IP on port 8888, while the application receives traffic on port 8080 inside the container.

---

# Part 05: Inspecting and Managing Docker Containers

Now let's understand how to inspect and manage containers using Docker CLI commands.

## 5.1 List Running Containers

Execute:

```bash
docker ps
```

This command displays only currently running containers.

You should find the container named:

```text
myapp1
```

The output includes information such as:

- Container ID
- Image
- Command
- Creation time
- Status
- Published ports
- Container name

## 5.2 List All Containers

Execute:

```bash
docker ps -a
```

This displays both running and stopped containers.

## 5.3 Display Only Container IDs

Execute:

```bash
docker ps -q
```

This displays the IDs of running containers.

To display all container IDs, including stopped containers:

```bash
docker ps -aq
```

## 5.4 View Container Logs

To inspect the logs generated by the application container:

```bash
docker logs myapp1
```

To follow the logs continuously:

```bash
docker logs -f myapp1
```

Press `Ctrl + C` to stop following the logs. This does not stop the container.

To display the most recent 50 log lines:

```bash
docker logs --tail 50 myapp1
```

## 5.5 Inspect Container Configuration

Execute:

```bash
docker inspect myapp1
```

This displays detailed container configuration in JSON format.

You can inspect the port mapping specifically:

```bash
docker port myapp1
```

You can also inspect the container's running state:

```bash
docker inspect --format='{{.State.Status}}' myapp1
```

## 5.6 Connect to a Running Container's Terminal

Sometimes, we need to enter a running container to inspect its filesystem or troubleshoot an application.

Execute:

```bash
docker exec -it myapp1 /bin/sh
```

This opens an interactive shell inside the container, if the image provides `/bin/sh`.

Once inside the container, execute:

```bash
pwd
```

```bash
ls
```

```bash
whoami
```

Check the operating system information, if available:

```bash
cat /etc/os-release
```

To exit the container shell:

```bash
exit
```

**Note:** Minimal container images may not include a shell or utilities such as `curl`. If `/bin/sh` is unavailable, use Docker logs and inspect commands from the host instead.

---

# Part 06: Stopping and Starting Docker Containers

A Docker container can be stopped and restarted without downloading the image again or creating a new container.

## 6.1 Stop a Running Container

Execute:

```bash
docker stop myapp1
```

This gracefully requests the container to stop.

Verify:

```bash
docker ps
```

The container should no longer appear in the list of running containers.

However, it will still exist in Docker.

Verify using:

```bash
docker ps -a
```

## 6.2 Start an Existing Stopped Container

Execute:

```bash
docker start myapp1
```

This starts the existing stopped container.

Verify:

```bash
docker ps
```

Now open the application again:

```text
http://<EC2_PUBLIC_IP>:8888
```

The application should become accessible again, provided the application starts successfully.

### Important Concept

There is a difference between `docker run` and `docker start`.

| Command | Behaviour |
|---|---|
| `docker run` | Creates and starts a new container |
| `docker start` | Starts an existing stopped container |
| `docker stop` | Stops an existing running container |

---

# Part 07: Removing Docker Containers and Images

Once we finish the exercise, let's clean up the resources created during the lab.

## 7.1 Remove the Docker Container

First, stop the container:

```bash
docker stop myapp1
```

Remove it:

```bash
docker rm myapp1
```

Verify:

```bash
docker ps -a
```

The container should no longer appear in the list.

Alternatively, a container can be forcibly stopped and removed using:

```bash
docker rm -f myapp1
```

Use this command carefully because it forcefully removes the specified container.

## 7.2 Remove the Docker Image

List the available images:

```bash
docker images
```

Remove the image using its repository and tag:

```bash
docker rmi stacksimplify/retail-store-sample-ui:1.0.0
```

Alternatively, remove it using its image ID:

```bash
docker rmi <IMAGE_ID>
```

**Important:** An image cannot normally be removed while a container still references it. Remove the associated container first.

Verify the image removal:

```bash
docker images
```

---

# Part 08: Common Troubleshooting Scenarios

## Issue 01: Docker Image Pull Fails

Possible causes:

- EC2 instance has no internet connectivity.
- Docker daemon is not running.
- Incorrect repository name or image tag.
- Docker Hub rate limit has been reached.
- DNS or registry connectivity issues.

Check the Docker service:

```bash
sudo systemctl status docker
```

Check connectivity:

```bash
curl -I https://registry-1.docker.io
```

Check the image reference on Docker Hub and verify the repository and tag.

If the pull rate limit is reached, authenticate with an appropriate Docker Hub account:

```bash
docker login
```

Then retry:

```bash
docker pull stacksimplify/retail-store-sample-ui:1.0.0
```

## Issue 02: Container Exits Immediately

Check:

```bash
docker ps -a
```

Inspect its logs:

```bash
docker logs myapp1
```

Inspect the container:

```bash
docker inspect myapp1
```

The container may have exited because of an application startup error, invalid configuration or another runtime issue.

## Issue 03: Application Is Not Accessible Through the Browser

Verify the container:

```bash
docker ps
```

Check port mapping:

```bash
docker port myapp1
```

Check application logs:

```bash
docker logs myapp1
```

Verify:

1. Container is running.
2. Correct host and container ports are mapped.
3. Application is listening on the expected container port.
4. EC2 security group allows inbound TCP traffic on port 8888.
5. EC2 public IP is correct.
6. Application is not failing during startup.

You can also test the host-side port from the EC2 instance:

```bash
curl -v http://localhost:8888
```

If the application is not reachable, troubleshoot the container and port configuration before changing firewall rules.

---

# Part 09: Cleanup and Resource Management

After completing the exercise, remove the resources created during the practical.

### Docker Cleanup

```bash
docker stop myapp1
docker rm myapp1
docker rmi stacksimplify/retail-store-sample-ui:1.0.0
```

Verify:

```bash
docker ps -a
docker images
```

### AWS Cleanup

If the EC2 instance is no longer needed:

1. Open the AWS EC2 console.
2. Select the Docker lab instance.
3. Select Instance State.
4. Choose Terminate Instance.
5. Confirm termination.

Remember that retained EBS volumes, snapshots and public IPv4 allocations may incur separate charges.

---

# Expected Outcome

At the end of this practical exercise, you should be able to:

- Pull a public Docker image from Docker Hub.
- Understand Docker image repository and tag naming.
- Verify images in the local image store.
- Create and run a container from an existing image.
- Configure host-to-container port mapping.
- Access a containerised Retail Store application through a web browser.
- Inspect container status, logs and configuration.
- Execute basic commands inside a running container.
- Stop, start and remove containers.
- Remove unused Docker images.

You have now successfully completed the basic Docker image and container lifecycle exercise.

---

# What's Next?

## 02-03 | Build, Modify and Push Docker Images

In the next practical exercise, we will move from using pre-built images to creating our own customised Docker image.

We will:

1. Understand the relationship between application source code and Docker images.
2. Obtain the retail application source code.
3. Make a small modification to the application.
4. Build a customised Docker image.
5. Tag the image with a version number.
6. Run the customised image and verify the changes.
7. Authenticate with Docker Hub.
8. Push the customised image to our Docker Hub repository.
9. Verify the published image.

**Final objective:** Understand the complete image workflow and how developers create and distribute customised application images.

---

**Course:** KodeDuo – DevOps Engineering

**Module:** 02 – Docker and Containerisation

**Lesson:** 02-02 – Pull and Run Docker Images from Docker Hub