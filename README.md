# Docker Lab: Containerizing a Three-Tier Application
**INET 4031 - Introductions to Systems**

This lab introduces Docker and Docker Compose by having you containerize a
real, multi-service application. You will package three components: Apache,
Flask, and MariaDB. These will be packaged into separate containers and wired together so they function as a complete application.

The application code and scaffolding are provided. Your job is to complete the Dockerfiles, verify the stack runs correctly, and document your work below.

> **Directions and explanations for this lab are on the repository Wiki.**
> Refer to the Wiki pages for step-by-step instructions.

---

*The sections below are for you to fill out. Replace each placeholder with your own content before submitting. Having a detailed README is the best practice for showing your work in future GitHub repositories.*

---

# Project Overview

<!-- Briefly describe what this application does in your own words.
     What problem does it solve? What does a user interact with? -->
This application uses Kubernetes to automate a failure-proof system to maintain the database. The transition from the previous 
compose to Kuberenetes, such that the Latter is a deployment system that allows users to claim a desired amount of apps and the system 
will maintain such app.
# Prerequisites

<!-- List what needs to be installed or configured on the VM before this lab
     will work. Include Docker, Docker Compose, and anything else required. -->

Needs VM with a Ubuntu. Needs a docker desktop and docker compose.
Needs to set up dhcp client and ssh from the terminal to access a better terminal.


# Getting Started

<!-- Explain how a new teammate would bring this stack up from a fresh clone.
     Walk through every command they need to run, in order. -->
```bash
git clone <this repo's URL>
```

```bash
rl -sfL https://get.k3s.io | sh -
```
for you can use kubectl
```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER ~/.kube/config
echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc
source ~/.bashrc
```
This is for not making kubectl conflicting with root. This is heavily recommeneded to do.
```bash
kubectl get nodes
kubectl get pods -A
```
Verification above.

As well create a Docker Hub account in any time available.

```bash


docker build -t YOUR_USERNAME/flask-app:latest ./app
docker build -t YOUR_USERNAME/apache-web:latest ./apache
```
Giving k3s your docker image

```bash
cker images | grep -E "flask-app|apache-web"
```
another around of verification; this is for checking if the images above exists.

Lastly, Login and push those images (be aware to put your username):

```bash
docker login

docker push YOUR_USERNAME/flask-app:latest
docker push YOUR_USERNAME/apache-web:latest
```


# Configuration

<!-- Explain the .env file: what it is, what variables it contains,
     and what a teammate needs to provide that is not in this repository. -->
.env file is a user-end work that for security reasons it is not given.
Create one of your own and follow the guided credentials.
# Verification

<!-- Describe how to confirm the stack is running correctly.
     Reference the check script and what a passing run looks like. -->
If everything works well:

```bash

mod +x check-lab13.sh
./check-lab13.sh
```

you will see a clear indication of pass if you have.


# Feedback (Optional)

It is nice to implement, and this lab is very interactive!

<!-- Do you have any feedback you would like to give us after completing this lab? What are some things you enjoyed? What about others that you felt was lackluster? Or maybe there was something that we missed that you'd love for us to touch on! This will help us improve the INET 4031 lab experience. We appreciate everything we can get!  -->
