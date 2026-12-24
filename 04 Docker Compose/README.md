# Docker Compose – Retail Store Sample App

This hands-on demo shows how to run a complete, microservices-based retail application using **Docker Compose**.

We use the `docker-compose.yaml` file to define and manage **10 interdependent services**—including application APIs, databases, a cache, a messaging server, and a web UI—with a small set of Docker Compose commands.

---

## Learning Objectives

By the end of this section, you will be able to:

- Explain what Docker Compose is and when to use it.
- Review a real-world `docker-compose.yaml` file.
- Understand how multiple services communicate over a Compose network.
- Start, stop, inspect, and troubleshoot a multi-container application.
- View container logs, processes, and resource usage.
- Execute commands inside a running service container.
- Update a service configuration through environment variables.
- Recreate a service after changing its configuration.
- Clean up the application environment safely.

## Docker Concepts Covered

### Step 01 – What is Docker Compose?

Docker Compose is a tool for defining and running multi-container applications.

It allows you to:

- Define multiple services in a single YAML file.
- Configure networks, volumes, environment variables, and dependencies.
- Start the application stack with `docker compose up`.
- Stop and remove the application stack with `docker compose down`.
- Rebuild or recreate services when application configuration changes.
- Keep the application setup repeatable across development environments.

### Docker Compose Architecture

The Retail Store Sample App contains multiple application services and supporting components. The architecture below shows how the UI communicates with the application APIs and how those APIs connect to their backing data stores and messaging components.

![Docker Compose – Retail Store Architecture](images/01-docker-compose-architecture.png)

### Problems Without Docker Compose

Managing a multi-container application manually introduces several challenges:

- **Deployment:** How do we start all required containers together?
- **Dependencies:** How do we ensure a database is ready before its dependent API starts?
- **Networking:** How do services discover and communicate with one another?
- **Configuration:** Where do we maintain ports, volumes, and environment variables?
- **Development lifecycle:** How do we test the complete application and clean it up consistently?

![Challenges Without Docker Compose](images/02-problems-without-docker-compose.png)

### How Docker Compose Solves These Problems

Docker Compose centralises the application definition and provides a consistent workflow for managing the complete stack.

- **Multi-container startup:** Start the application with one command.
- **Dependencies and health checks:** Define startup dependencies and health conditions in the Compose file.
- **Shared networking:** Services on the Compose network can communicate using service names.
- **Centralised configuration:** Maintain service configuration in one YAML file.
- **Development lifecycle:** Test the application locally and bring the stack down when finished.

![How Docker Compose Solves It](images/03-how-docker-compose-solves-it.png)

---

## Step 02 – Install Docker Compose (if not available)

Docker Desktop normally includes the Docker Compose v2 plugin. On a Linux EC2 instance, first check whether Compose is already installed:

```bash
docker compose version
```

If the command is unavailable, install the Compose v2 CLI plugin.

> The following example is for Linux x86_64 / AMD64. Use the matching release binary for a different CPU architecture.

```bash
# Create the CLI plugin directory
sudo mkdir -p /usr/local/lib/docker/cli-plugins

# Download the latest Docker Compose v2 binary
sudo curl -SL \
  https://github.com/docker/compose/releases/latest/download/docker-compose-linux-x86_64 \
  -o /usr/local/lib/docker/cli-plugins/docker-compose

# Make it executable
sudo chmod +x /usr/local/lib/docker/cli-plugins/docker-compose

# Verify installation
docker compose version
```

---

## Step 03 – Services Used in This Project

The application is defined as 10 services:

| S.No. | Compose service | Docker image |
|---:|---|---|
| 1 | `cart` | `public.ecr.aws/aws-containers/retail-store-sample-cart:1.3.0` |
| 2 | `carts-db` | `amazon/dynamodb-local:1.20.0` |
| 3 | `catalog` | `public.ecr.aws/aws-containers/retail-store-sample-catalog:1.3.0` |
| 4 | `catalog-db` | `mariadb:10.9` |
| 5 | `checkout` | `public.ecr.aws/aws-containers/retail-store-sample-checkout:1.3.0` |
| 6 | `checkout-redis` | `redis:6.0-alpine` |
| 7 | `orders` | `public.ecr.aws/aws-containers/retail-store-sample-orders:1.3.0` |
| 8 | `orders-db` | `postgres:16.1` |
| 9 | `rabbitmq` | `rabbitmq:3-management` |
| 10 | `ui` | `public.ecr.aws/aws-containers/retail-store-sample-ui:1.3.0` |

---

## Step 04 – Download the Compose File and Start the Application

### 4.1 Create a working directory

```bash
mkdir demo-compose
cd demo-compose
```

### 4.2 Download the Docker Compose file

```bash
wget https://github.com/aws-containers/retail-store-sample-app/releases/download/v1.3.0/docker-compose.yaml
```

The default Compose filenames include `compose.yaml` and `docker-compose.yaml`. When using one of these default names from the current directory, you do not need to specify `-f`.

### 4.3 Set the database password

Set the environment variable in the same shell session in which you run Docker Compose:

```bash
export DB_PASSWORD='REPLACE_WITH_YOUR_PASSWORD'
```

Use your own strong password. Do not commit real credentials to GitHub.

### 4.4 Start all services

Run in the foreground:

```bash
docker compose up
```

Or run in detached mode (in the background):

```bash
docker compose up -d
```

You can also explicitly specify the Compose file:

```bash
docker compose -f docker-compose.yaml up -d
```

> **Note:** The `-f` option is optional when the file is named `docker-compose.yaml` and you run the command from the directory containing it.

### 4.5 Stop the application

```bash
docker compose down
```

This stops and removes the Compose containers and network. Named volumes are retained unless you explicitly pass `-v`.

---

## Step 05 – Test the Application

Once the services are running, open the application in your browser:

```text
http://<EC2-INSTANCE-PUBLIC-IP>:8888
```

You can also open the topology page:

```text
http://<EC2-INSTANCE-PUBLIC-IP>:8888/topology
```

**EC2 security group:** Allow inbound TCP traffic on port `8888` from your own IP address for the lab. Keep SSH (TCP `22`) restricted to your IP as well. Do not expose database or internal service ports publicly unless the lab specifically requires it.

---

## Step 06 – Useful Docker Compose Commands

### 6.1 List running services

```bash
# List services managed by this Compose project
docker compose ps

# List all containers, including stopped containers
docker compose ps -a

# Verify downloaded Docker images
docker images
```

### 6.2 Stop and start a single service

```bash
# Stop the orders service
docker compose stop orders

# Verify its state
docker compose ps
docker compose ps -a

# Start the orders service again
docker compose start orders
```

### 6.3 Restart a service

```bash
# Restart the cart service
docker compose restart cart

# Verify the service state
docker compose ps
```

---

## Step 07 – View Container Logs

```bash
# View logs from all services
docker compose logs

# View logs from a specific service
docker compose logs checkout

# Follow logs in real time
docker compose logs -f checkout
```

Press `Ctrl + C` to stop following the logs. This does not stop the container.

---

## Step 08 – Run Commands Inside a Container

Connect to the UI container:

```bash
docker compose exec ui sh
```

Run the following commands inside the container:

```bash
# List files and directories
ls

# Display the current user and groups
id

# Display system architecture
uname -m

# Display the kernel / system name
uname -n

# Display environment variables
env

# Display the container hostname
cat /etc/hostname

# Display operating system information
cat /etc/os-release

# Display the first six lines of OS information
cat /etc/os-release | sed -n '1,6p'

# Test the UI service from inside its container
curl http://localhost:8080

# Test the topology endpoint
curl http://localhost:8080/topology

# Check the application health endpoint
curl http://localhost:8080/actuator/health

# Exit the container shell
exit
```

---

## Step 09 – Monitor Docker Compose Resource Usage

Display live resource usage statistics for the services:

```bash
# Show resource usage for all service containers
docker compose stats

# Show resource usage for the UI service
docker compose stats ui
```

The output includes metrics such as CPU usage, memory usage, network I/O, and block I/O.

---

## Step 10 – Display Processes Running Inside Containers

```bash
# Display processes in all service containers
docker compose top

# Display processes in the UI container
docker compose top ui

# Display processes in the checkout container
docker compose top checkout
```

---

## Step 11 – Update the UI Service Configuration and Redeploy

In this exercise, we will update the UI theme using an environment variable defined in `docker-compose.yaml`.

### 11.1 Review the UI service documentation

Reference: [Retail Store Sample App – GitHub](https://github.com/aws-containers/retail-store-sample-app)

Review the UI application's configuration documentation. We will update the `RETAIL_UI_THEME` environment variable to `green`.

### 11.2 Verify the current UI environment variables

Connect to the UI container:

```bash
docker compose exec ui sh
```

Inside the container, run:

```bash
env | grep RETAIL
```

Exit the container:

```bash
exit
```

### 11.3 Update the UI service in `docker-compose.yaml`

Locate the `ui` service and add the theme variable under its existing `environment` section.

The relevant configuration should look like this:

```yaml
environment:
  - JAVA_OPTS=-XX:MaxRAMPercentage=75.0 -Djava.security.egd=file:/dev/urandom
  - SERVER_TOMCAT_ACCESSLOG_ENABLED=true
  - RETAIL_UI_ENDPOINTS_CATALOG=http://catalog:8080
  - RETAIL_UI_ENDPOINTS_CARTS=http://carts:8080
  - RETAIL_UI_ENDPOINTS_ORDERS=http://orders:8080
  - RETAIL_UI_ENDPOINTS_CHECKOUT=http://checkout:8080
  - RETAIL_UI_THEME=green
```

Preserve the other existing settings in your Compose file. Add or update only the theme variable for this exercise.

### 11.4 Recreate the UI container

Apply the configuration change by recreating the UI service:

```bash
docker compose up -d --force-recreate ui
```

This recreates the UI container using the updated configuration. It does not require you to bring down the entire application stack.

Alternatively, you can recreate the full stack:

```bash
docker compose down
docker compose up -d
```

### 11.5 Verify the updated environment variable

Connect to the UI container:

```bash
docker compose exec ui sh
```

Run:

```bash
env | grep RETAIL
```

You should see the updated theme variable in the output:

```text
RETAIL_UI_THEME=green
```

You should also see the existing service endpoint variables:

```text
RETAIL_UI_ENDPOINTS_CATALOG=http://catalog:8080
RETAIL_UI_ENDPOINTS_CARTS=http://carts:8080
RETAIL_UI_ENDPOINTS_ORDERS=http://orders:8080
RETAIL_UI_ENDPOINTS_CHECKOUT=http://checkout:8080
```

Exit the container:

```bash
exit
```

### 11.6 Access the application and verify the change

Open the application:

```text
http://<EC2-INSTANCE-PUBLIC-IP>:8888
```

**Observation:** The UI should now display the green theme.

### 11.7 Assignment

Repeat the same exercise with:

```yaml
- RETAIL_UI_THEME=orange
```

Recreate only the UI service, verify the environment variable from inside the container, and access the application to confirm the theme change.

---

## Step 12 – Clean Up Docker Resources (Optional)

When you have completed the lab, stop and remove the Compose application:

```bash
docker compose down
```

Verify the containers:

```bash
docker ps
docker ps -a
```

Verify the images:

```bash
docker images
```

### Optional: Remove unused Docker resources

```bash
docker system prune -a --volumes -f
```

> **Warning:** This is a destructive cleanup command. It can remove unused images, networks, build cache, and volumes not currently used by containers. Data stored in removed volumes may be permanently lost. Do not run it on a shared or production Docker host. For this lab, use it only when you understand what will be removed.

Verify the remaining images:

```bash
docker images
```

---

## Additional References

- [Retail Store Sample App – GitHub](https://github.com/aws-containers/retail-store-sample-app)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Docker Compose CLI Reference](https://docs.docker.com/reference/cli/docker/compose/)

---

## Lab Completion Checklist

- [ ] Reviewed the Retail Store application architecture.
- [ ] Identified all 10 services and their Docker images.
- [ ] Installed or verified Docker Compose.
- [ ] Downloaded and reviewed `docker-compose.yaml`.
- [ ] Started the complete application using `docker compose up -d`.
- [ ] Accessed the UI and topology page.
- [ ] Listed, stopped, started, and restarted individual services.
- [ ] Viewed service logs.
- [ ] Executed commands inside the UI container.
- [ ] Monitored service resource usage and processes.
- [ ] Updated `RETAIL_UI_THEME` to `green` and verified the change.
- [ ] Completed the `orange` theme assignment.
- [ ] Cleaned up the lab resources safely.

**Outcome:** A running, multi-container retail application managed through Docker Compose, with hands-on experience in service orchestration, networking, configuration, troubleshooting, and lifecycle management.
