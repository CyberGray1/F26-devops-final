# URL Shortener – DevOps Final Project

## Project Overview

This project is a URL shortener application built using Node.js and Express. Docker is used to containerize the application, and Ansible is used to automate deployment to a Google Cloud virtual machine.

## 1. Build and Run the Docker Container

Navigate to the project directory containing the Dockerfile.

Build the Docker image:

```bash
docker build -t url-shortener .
```

Run the Docker container:

```bash
docker run -d -p 3000:3000 --name url-shortener url-shortener
```

To configure the base URL for external access, use:

```bash
docker run -d -p 3000:3000 \
  -e BASE_URL=http://YOUR_EXTERNAL_IP:3000 \
  --name url-shortener url-shortener
```

Replace `YOUR_EXTERNAL_IP` with the external IP address of the deployment server. Use this command instead of the previous run command when external access is required.

Verify that the container is running:

```bash
docker ps
```

## 2. Configure the Ansible Inventory

On the Ansible control machine, create a file named `inventory.ini` in the same directory as the Ansible playbook.

Add the following configuration:

```ini
[ubuntu]
YOUR_EXTERNAL_IP ansible_user=graya
```

Replace `YOUR_EXTERNAL_IP` with the external IP address of the GCP virtual machine. Replace `graya` with the appropriate SSH username if necessary.

Ensure that Ansible is installed on the control machine and that the control machine has SSH access to the deployment server.

The built-in Ansible modules do not require additional collections. If the playbook uses modules from the `community.docker` collection, install it using:

```bash
ansible-galaxy collection install community.docker
```

Test the connection to the deployment server:

```bash
ansible -i inventory.ini all -m ping --private-key ~/.ssh/laptop_to_gcp
```

A successful connection will return `pong`.

## 3. Execute the Ansible Playbook

From the Ansible control machine, navigate to the directory containing `inventory.ini` and `deploy.yml`.

Execute the following command:

```bash
ansible-playbook -i inventory.ini --private-key ~/.ssh/laptop_to_gcp deploy.yml
```

The playbook automates the deployment process, including installing Docker and Git, starting and enabling the Docker service, and deploying the application when the corresponding deployment tasks are configured.

After execution, verify that the play recap contains no failed or unreachable hosts.

## 4. Verify the Deployed Application

Connect to the GCP virtual machine using SSH.

Verify that the Docker container is running:

```bash
docker ps
```

Verify that the application responds to HTTP requests using curl:

```bash
curl http://localhost:3000
```

To view the HTTP response headers as well, use:

```bash
curl -i http://localhost:3000
```

A successful request to the application's home page should return an HTTP status code of `200 OK` and the application's HTML content.

If external access is required, ensure the GCP firewall allows incoming TCP traffic on port 3000.


## Use of Large Language Models

ChatGPT was used throughout this project as a learning and troubleshooting resource. It provided assistance with selecting an appropriate Node.js base image, constructing the Dockerfile, configuring the Ansible playbook and inventory file, setting environment variables, and understanding Docker and Ansible commands.

ChatGPT also assisted with troubleshooting errors involving Docker permissions, inventory configuration, and network connectivity. It provided explanations of individual commands and configuration parameters to help me understand their purpose rather than simply copying the generated code.

I verified the functionality of the Ansible playbook by executing it against my GCP virtual machine and reviewing the play recap for errors. I also used `systemctl is-active docker` and `systemctl is-enabled docker` to confirm that Docker was running and configured to start automatically at boot.
