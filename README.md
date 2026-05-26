# Docker Labs Documentation

This document provides a step-by-step guide to solving a series of Docker-related problems. Each problem is followed by a space to insert images illustrating the solution.

## Problem 1: Managing NGINX with Docker Volumes

- **Objective**: Run an NGINX container named `my-nginx` and attach two volumes for static HTML content and NGINX configuration.
- **Steps**:
    1. **Run the container**:
        - Use `docker run` to start the NGINX container.
        - Attach `Volume1` for the HTML file and `Volume2` for the NGINX configuration using volume mounts.
    2. **Modify content**:
        - Edit the HTML file within `Volume1`.
    3. **Remove the container**:
        - Use `docker rm` to delete the `my-nginx` container.
    4. **Run new containers**:
        - Launch two new containers, attaching the same volumes.
        - Map port `80` on the containers to port `8080` on the host machine.
        - Access the HTML content via a web browser.

---
**Image Placeholder for Problem 1**
  
 *** The Same As The Second Problem But The Difference :***
  ****Docker creates a dedicated folder within its own internal storage directory on your host machine (usually /var/lib/docker/volumes/ on Linux). Docker completely manages this space.****
---

## Problem 2: Persistent Data with Bind Mounts

- **Objective**: Run an NGINX container named `nginx-bind-mount` and attach two volumes using bind mounts.
- **Steps**:
    1. **Run the container**:
        - Start the `nginx-bind-mount` container with two bind-mounted volumes.
    2. **Remove the container**:
        - Delete the container.
    3. **Run a new container**:
        - Launch a new container and attach the same volumes to verify data persistence.

---
**Image Placeholder for Problem 2**

  The Same Like First Proble Put The Change  
      You point Docker to an exact, specific path on your host machine (like /Users/you/project/code).

![Image for step 1 Problem 2](images/p11.png)
![Image for step 2 Problem 2](images/p12.png)
![Image for step 3 Problem 2](images/p13.png)
![Image for step 4 Problem 2](images/p14.png)
![Image for step 5 Problem 2](images/p15.png)
![Image for step 6 Problem 2](images/p16.png)
![Image for step 7 Problem 2](images/p17.png)
![Image for step 8 Problem 2](images/p18.png)

---

## Problem 3: Inter-Container Communication with Bridge Networks

- **Objective**: Create two NGINX containers on separate bridge networks and test connectivity between them.
- **Steps**:
    1. **Create networks**:
        - Set up two different bridge networks.
    2. **Run containers**:
        - Launch one NGINX container on each network.
    3. **Test connectivity**:
        - Access one container and use `curl` to retrieve content from the other.

---
**Image Placeholder for Problem 3**

![Image for step 1 Problem 3](images/p21.png)
![Image for step 2 Problem 3](images/p22.png)
![Image for step 3 Problem 3](images/p23.png)
![Image for step 4 Problem 3](images/p24.png)
![Image for step 5 Problem 3](images/p25.png)
![Image for step 6 Problem 3](images/p26.png)

---

## Problem 4: Orchestrating Services with Docker Compose

- **Objective**: Use Docker Compose to define and run a multi-service application with NGINX and MySQL.
- **Steps**:
    1. **Create `docker-compose.yml`**:
        - Define two services: `nginx` and `mysql`.
    2. **Configure services**:
        - Set the necessary ports and environment variables for both services.
        - Establish a dependency, making the `nginx` service dependent on the `mysql` service.

---
**Image Placeholder for Problem 4**
-***Docker Compose File In DockerCompose\docker-compose.yml***

![Image for step 1 Problem 4](images/p31.png)
![Image for step 2 Problem 4](images/p32.png)
---
