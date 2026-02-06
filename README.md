# Workout App – Dockerized Flask App with Nginx on AWS EC2

## Project Overview
This project is a Flask-based workout web application deployed on an AWS EC2 instance using Docker.
Nginx is used as a reverse proxy to forward incoming HTTP requests to the Flask application.

The objective of this project is to understand real-world deployment concepts such as containerization,
reverse proxying, cloud deployment, and version control.

---

## Tech Stack
- Python (Flask)
- Docker
- Nginx
- AWS EC2 (Ubuntu)
- Git and GitHub

---

## Application Architecture

Client (Browser)
→ Nginx (Port 80)
→ Flask Application (Port 8000)
→ Docker Network

Nginx acts as a reverse proxy and forwards traffic to the Flask container.

---

## Project Structure
## Project Structure

```
workout-app/
├── app/
│   ├── app.py
│   ├── requirements.txt
│   ├── templates/
│   └── Dockerfile
├── nginx/
│   ├── default.conf
│   └── Dockerfile
├── docker-compose.yml
├── README.md
└── .gitignore
```

---

## Why Nginx is Used
- Handles incoming HTTP requests
- Acts as a reverse proxy
- Exposes only port 80 to the internet
- Routes traffic to the Flask application
- Simulates production-grade architecture

---

## Docker Setup

Two Docker containers are used:
1. Flask application container
2. Nginx container

Both containers communicate using a custom Docker network.

---

## Steps to Run the Project

1. Create Docker Network
docker network create workout-network

2. Build Flask App Image
docker build -t workout-app .

3. Run Flask Container
docker run -d --name workout-container \
--network workout-network \
-p 8000:8000 workout-app

4. Build Nginx Image
cd nginx
docker build -t workout-nginx .

5. Run Nginx Container
docker run -d --name nginx-container \
--network workout-network \
-p 80:80 workout-nginx

---

## Accessing the Application
Open a browser and visit:
http://<EC2_PUBLIC_IP>

---

## Version Control
The project is tracked using Git and pushed to GitHub for version control and collaboration.

---

## Learning Outcomes
- Understood Docker images and containers
- Learned Nginx reverse proxy concepts
- Deployed an application on AWS EC2
- Gained hands-on DevOps experience
- Learned Git and GitHub workflows

---

## Conclusion
This project demonstrates a complete DevOps workflow using Docker, Nginx, AWS EC2, and GitHub,
representing a real-world deployment scenario.
