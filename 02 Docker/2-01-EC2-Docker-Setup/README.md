# 02-01 | EC2 Setup and Docker Installation

## Overview

In this lesson, we will understand why Docker was introduced, explore the fundamentals of containerisation, and set up a Docker environment on an AWS EC2 instance.

We will use **Amazon Linux 2023** as our operating system and manually install Docker Engine on the EC2 instance.

This EC2 machine will serve as our remote Docker environment for the upcoming hands-on exercises, including pulling images from Docker Hub, running containers, building custom Docker images, and working with Docker Compose.

**Important:** We will use a cloud-based Docker environment instead of Docker Desktop. All practical demonstrations will be performed on the EC2 instance through an SSH connection.

---

## Learning Objectives

By the end of this lesson, you should be able to:

1. Understand why Docker was introduced and the challenges of traditional application deployment.
2. Explain the concept of the Matrix of Hell.
3. Differentiate between Virtualisation and Containerisation.
4. Understand what Docker is and why it is used in modern DevOps environments.
5. Understand the difference between Docker Images and Docker Containers.
6. Understand the basic components of Docker architecture.
7. Launch an AWS EC2 instance using Amazon Linux 2023.
8. Connect to an EC2 instance using SSH.
9. Install and configure Docker Engine.
10. Verify the Docker installation by running a test container.

---

# Part 01: Understanding Docker Fundamentals

Before installing Docker, let's understand the problem that Docker was designed to address.

## 1.1 Why Docker? – The Matrix of Hell

In traditional application development, developers build applications using different programming languages, frameworks, libraries, databases, and operating systems.

An application might work perfectly on a developer's local machine but fail when deployed to another environment.

For example:

- Development might use Java 8, while production uses Java 17.
- Different environments might have different Spring Boot versions.
- Database versions might differ between development and production.
- Operating systems and system-level dependencies might not be consistent.
- Required libraries and runtime configurations might be missing.

These differences create application compatibility and deployment challenges, commonly referred to as the **Matrix of Hell**.

### Example

Consider a retail application with the following environment differences:

| Component | Development | QA | Staging | Production |
|---|---|---|---|---|
| Java | 8 | 11 | 11 | 17 |
| Spring | 5.2 | 5.3 | 5.3 | 6.0 |
| Database | MySQL 5.7 | MySQL 5.7 | MySQL 8.0 | MySQL 8.0 |
| Operating System | Windows | Linux | Linux | Linux |

The application may behave differently across these environments because its runtime dependencies and configurations are not consistent.

### How Docker Helps

Docker allows us to package an application together with its required runtime dependencies into a Docker image.

The resulting image can then be used to create containers across different environments, providing a much more consistent application runtime.

**Key takeaway:** Docker helps address environment inconsistency by packaging applications and their dependencies into portable, reproducible container images.

### Reference Slide

![The Matrix of Hell](images/01-Matrix-of-Hell.png)

---

## 1.2 Virtualisation vs Containerisation

Before understanding Docker, we should understand the two common approaches to running isolated application environments.

### Virtualisation

Virtualisation allows us to run multiple Virtual Machines (VMs) on a single physical server using a hypervisor.

Each virtual machine has its own:

- Operating system
- Application runtime
- Libraries and dependencies
- Application processes

A hypervisor manages the virtual machines and allocates the underlying physical resources.

### Containerisation

Containerisation allows us to run multiple isolated application environments on a shared host operating system kernel.

Each container contains:

- Application code
- Required libraries
- Runtime dependencies
- Application-specific configuration

Unlike traditional virtual machines, containers do not require a separate guest operating system for each application.

### Comparison

| Aspect | Virtualisation | Containerisation |
|---|---|---|
| Architecture | Hypervisor-based | Container runtime-based |
| Operating System | Separate guest OS per VM | Shared host OS kernel |
| Isolation | Virtual machine-level | Process-level isolation |
| Resource Consumption | Generally higher | Generally lower |
| Startup Time | Generally slower | Generally faster |
| Deployment Density | Generally lower | Generally higher |
| Portability | VM image-based | Container image-based |

### Why Containerisation?

Containers are generally lightweight, portable, and faster to start compared to traditional virtual machines.

They help development and operations teams maintain consistent application environments across development, testing, and production.

**Key takeaway:** Containerisation provides an efficient way to package, distribute, and run applications without requiring a separate guest operating system for every application.

### Reference Slide

![Virtualisation vs Containerisation](images/02-Virtualization-vs-Containerization.png)

---

## 1.3 Introduction to Docker

Docker is an open-source platform used to build, package, distribute, and run applications inside containers.

It helps developers and DevOps engineers create consistent application environments by packaging application code and its required dependencies into Docker images.

### What is a Docker Image?

A Docker image is a read-only template used to create containers.

It contains the application code, required dependencies, runtime components, and filesystem layers needed to run the application.

For example:

`nginx:latest`

This is an image reference that can be pulled from Docker Hub.

### What is a Docker Container?

A Docker container is a running instance of a Docker image.

A container provides an isolated execution environment for an application.

Multiple containers can be created from the same Docker image.

### Basic Docker Workflow

The typical Docker workflow involves:

1. Writing application code.
2. Creating a Dockerfile.
3. Building a Docker image.
4. Running a container from that image.
5. Publishing the image to a container registry when required.

The two fundamental commands are:

```bash
docker build
docker run
```

### Key Benefits of Docker

- **Portability:** Run containerised applications across supported environments.
- **Consistency:** Maintain consistent application dependencies and runtime environments.
- **Speed:** Create and start containers quickly.
- **Efficiency:** Run multiple application containers while sharing the host operating system kernel.

### Reference Slide

![Introduction to Docker](images/03-Introduction-to-Docker.png)

---

# Part 02: Setting Up Docker on AWS EC2

Now that we understand the fundamentals of Docker, let's create our cloud-based environment and install Docker.

## 2.1 Architecture Overview

For this exercise, we will use the following architecture:

```text
                 Developer / Student
                         |
                         |
                    SSH Connection
                     Port 22
                         |
                         |
                  AWS EC2 Instance
                  Amazon Linux 2023
                         |
                         |
                    Docker Engine
                         |
              -----------------------
              |                     |
          Docker CLI            Docker Daemon
```

We will connect to the EC2 instance using SSH and execute Docker commands directly on the remote Linux machine.

### Reference Slide

![Docker Setup on EC2](images/04-Docker-Setup-on-EC2.png)

---

## 2.2 Prerequisites

Before starting the practical exercise, ensure that you have:

1. An active AWS account.
2. An IAM identity with the required EC2 permissions.
3. Access to the Amazon EC2 console.
4. An SSH key pair.
5. Basic knowledge of Linux terminal commands.
6. An SSH client, such as a local terminal or AWS CloudShell.

**Note:** AWS resources may incur charges. Always review the current EC2 pricing for your selected region and instance type.

---

## 2.3 EC2 Instance Configuration

We will launch an EC2 instance with the following configuration.

| Setting | Configuration |
|---|---|
| AMI | Amazon Linux 2023 |
| Architecture | 64-bit x86 |
| Instance Type | `t3.medium` |
| Storage | 20 GB gp3 |
| Key Pair | Existing or newly created key pair |
| Security Group | Custom security group |
| Region | Any supported AWS region |

A `t3.medium` is a reasonable starting point for the initial Docker exercises. If you plan to run the complete retail microservices application and multiple supporting services together, consider a larger instance such as `t3.large`, subject to workload requirements and cost.

### Security Group Configuration

Configure the inbound rules as follows:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | My IP |

We do not need to expose any application ports during the Docker installation exercise.

In the upcoming retail application lab, we will add the necessary application port rules when required.

**Security recommendation:** Never expose all TCP ports to the public internet for this exercise. Restrict SSH access to your own IP address.

---

## 2.4 Launch the EC2 Instance

1. Sign in to the AWS Management Console.
2. Navigate to the EC2 service.
3. Select **Launch Instance**.
4. Enter the instance name:

   `kode-duo-docker-lab`

5. Select Amazon Linux 2023 as the AMI.
6. Choose the required instance type.
7. Select or create an SSH key pair.
8. Configure the security group with SSH access from your IP.
9. Configure the storage.
10. Launch the instance.

Once the instance reaches the Running state, note down its public IPv4 address.

---

## 2.5 Connect to EC2 Using SSH

We can connect to the EC2 instance using either a local terminal or AWS CloudShell.

For a local terminal, navigate to the directory containing your downloaded `.pem` key file.

### Step 1: Set the key file permissions

```bash
chmod 400 your-key.pem
```

### Step 2: Connect to the EC2 instance

```bash
ssh -i your-key.pem ec2-user@<EC2_PUBLIC_IP>
```

Replace `<EC2_PUBLIC_IP>` with the public IPv4 address of your EC2 instance.

For Amazon Linux 2023, the default SSH username is:

`ec2-user`

If the connection is successful, you should see the Amazon Linux terminal.

**Note:** AWS CloudShell can also be used, provided you securely make the required SSH credentials available to it or use an appropriate supported connection method such as EC2 Instance Connect or Systems Manager.

---

## 2.6 Install Docker on Amazon Linux 2023

Now that we have successfully connected to the EC2 instance, let's install Docker.

### Step 1: Update the system packages

```bash
sudo dnf update -y
```

This command updates the installed system packages using the DNF package manager.

### Step 2: Install Docker

```bash
sudo dnf install docker -y
```

This installs the Docker package available through the configured Amazon Linux repositories.

### Step 3: Start the Docker service

```bash
sudo systemctl start docker
```

This starts the Docker daemon.

### Step 4: Enable Docker at system startup

```bash
sudo systemctl enable docker
```

This configures Docker to start automatically whenever the EC2 instance boots.

Alternatively, both operations can be performed together:

```bash
sudo systemctl enable --now docker
```

### Step 5: Verify Docker service status

```bash
sudo systemctl status docker
```

The service should show an active running state.

### Step 6: Add the EC2 user to the Docker group

```bash
sudo usermod -aG docker ec2-user
```

This allows the `ec2-user` account to execute Docker commands without using `sudo`, after the new group membership is applied.

**Important:** Membership in the Docker group effectively grants root-level privileges on the host. Only grant it to trusted users.

### Step 7: Log out and reconnect

Exit the current SSH session:

```bash
exit
```

Reconnect to the EC2 instance:

```bash
ssh -i your-key.pem ec2-user@<EC2_PUBLIC_IP>
```

This refreshes the user's group membership.

---

## 2.7 Verify Docker Installation

Now let's verify that Docker is installed and working correctly.

### Step 1: Check the Docker version

```bash
docker --version
```

This should display the installed Docker version.

### Step 2: Check Docker Client and Server

```bash
docker version
```

This should display both the client and server information when the Docker daemon is running and accessible.

### Step 3: Check Docker information

```bash
docker info
```

This displays information about the Docker Engine, including its storage driver, runtime, containers, images, and other configuration details.

### Step 4: Check currently available images

```bash
docker images
```

This lists the Docker images available in the local image store.

At this point, the list may be empty because we have not downloaded any images yet.

### Step 5: Run the first Docker container

```bash
docker run hello-world
```

Docker will download the `hello-world` image if it is not already available locally, create a container from it, and execute its program.

You should see a welcome message similar to:

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

### Step 6: Check the locally available images again

```bash
docker images
```

You should now see the `hello-world` image.

### Step 7: Check the container status

```bash
docker ps
```

This displays currently running containers.

Since the hello-world program finishes immediately, the container should no longer appear in the running container list.

To view stopped containers as well:

```bash
docker ps -a
```

You should see the hello-world container with an Exited status.

---

## 2.8 What Happens Behind the Scenes When We Execute `docker run hello-world`?

This is one of the most important concepts to understand when learning Docker.

When we execute:

```bash
docker run hello-world
```

the following operations take place.

### Step 1: Docker Client Sends the Request

The Docker CLI receives the command and communicates with the Docker daemon through the Docker Engine API.

### Step 2: Docker Daemon Checks the Local Image Store

The daemon checks whether the requested `hello-world` image is already available locally.

If the image is unavailable, Docker attempts to retrieve it from the configured registry, typically Docker Hub for this image reference.

### Step 3: Docker Downloads the Image

Docker downloads the required image layers from the registry.

The image is stored in Docker-managed local storage.

On a typical Linux Docker Engine installation, the storage directory is commonly under:

`/var/lib/docker/`

The actual storage implementation depends on the Docker Engine configuration and image storage backend.

### Step 4: Docker Creates a Container

Docker creates a new container using the downloaded image.

The container receives an isolated execution environment with its own filesystem view, process namespace, and network configuration.

### Step 5: Docker Starts the Container

Docker starts the container and executes the program defined by the image.

The hello-world program prints its welcome message.

### Step 6: Container Exits

The program completes its execution and exits.

The container is now stopped, but its metadata remains available until the container is removed.

### Execution Flow

```text
docker run hello-world
          |
          v
    Docker Client
          |
          v
    Docker Daemon
          |
          v
 Check Local Image Store
          |
     Image Available?
       /       \
     Yes        No
      |          |
      |      Docker Hub
      |          |
      |      Pull Image
      |          |
      +-----+----+
            |
            v
     Create Container
            |
            v
      Start Container
            |
            v
     Print Hello Message
            |
            v
      Container Exits
```

### Reference Slide

![Docker Architecture](images/05-Docker-Architecture.png)

---

## 2.9 Useful Docker Commands Covered in This Lab

| Command | Purpose |
|---|---|
| `docker --version` | Check Docker version |
| `docker version` | Display client and server details |
| `docker info` | Display Docker Engine information |
| `docker images` | List local Docker images |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker run hello-world` | Run a test container |
| `docker pull hello-world` | Download an image explicitly |
| `docker stop <container_id>` | Stop a running container |
| `docker start <container_id>` | Start an existing stopped container |
| `docker rm <container_id>` | Remove a container |
| `docker rmi hello-world` | Remove a local image |

---

## 2.10 Troubleshooting Common Issues

### Issue 1: Permission Denied While Running Docker Commands

**Possible error:**

```text
permission denied while trying to connect to the Docker daemon socket
```

**Solution:**

Check whether the current user belongs to the Docker group:

```bash
groups
```

If the Docker group is missing, execute:

```bash
sudo usermod -aG docker ec2-user
```

Log out and reconnect to the EC2 instance.

Alternatively, use `sudo docker` while troubleshooting.

### Issue 2: Docker Service Is Not Running

Check the service:

```bash
sudo systemctl status docker
```

Start the service:

```bash
sudo systemctl start docker
```

### Issue 3: SSH Connection Failed

Verify:

- EC2 instance is running.
- Public IPv4 address is correct.
- Security group permits SSH from your current public IP.
- SSH username is `ec2-user`.
- Key file permissions are correct.
- The correct private key is being used.

### Issue 4: Unable to Pull the hello-world Image

Check:

- EC2 instance has working outbound network connectivity.
- DNS resolution is working.
- Docker daemon is running.
- Registry access is not blocked by network restrictions.

---

## 2.11 Cleanup

Once the exercise is complete, we should clean up the test resources.

### Remove the hello-world container

First, identify the container:

```bash
docker ps -a
```

Copy the relevant container ID and remove it:

```bash
docker rm <container_id>
```

### Remove the hello-world image

```bash
docker rmi hello-world
```

### Verify cleanup

```bash
docker ps -a
docker images
```

**AWS Cleanup:**

When the EC2 instance is no longer required:

1. Open the EC2 console.
2. Select the Docker lab instance.
3. Select Instance State.
4. Choose Terminate Instance.

Terminating an EC2 instance prevents further instance compute charges, but check for any separately billed resources such as retained EBS volumes, snapshots, or public IPv4 allocations.

---

# Expected Outcome

At the end of this exercise, you should have:

- Successfully launched an Amazon Linux 2023 EC2 instance.
- Established SSH connectivity to the instance.
- Installed Docker Engine.
- Started and enabled the Docker service.
- Verified the Docker client and daemon.
- Successfully downloaded and executed the hello-world container.
- Understood the basic Docker execution workflow.

You now have a working remote Docker environment that will be used throughout the upcoming Docker practical exercises.

---

# What's Next?

## 02-02 | Pull an Image from Docker Hub, Run and Modify It

In the next exercise, we will move beyond the hello-world container and work with our Retail Store application.

We will:

1. Understand Docker Hub and public container images.
2. Pull the Retail UI image from Docker Hub.
3. Run the container on our EC2 instance.
4. Configure port mapping to access the application through a web browser.
5. Inspect and understand the running container.
6. Explore the application source code and make a small modification.
7. Build a customised Docker image.
8. Tag the image with a new version.
9. Push the customised image back to Docker Hub.

**Final objective:** Understand the complete Docker image lifecycle — Pull, Run, Modify, Build, Tag and Push.

---

**Course:** KodeDuo – DevOps Engineering

**Module:** 02 – Docker and Containerisation

**Lesson:** 02-01 – EC2 Setup and Docker Installation