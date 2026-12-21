# Todo Node App

A simple todo application built with Node.js, containerized with Docker.

## Tech Stack
- Node.js, Express
- HTML, JavaScript
- Docker

## Run with Docker
docker build -t todo-app .
docker run -p 3000:3000 todo-app

Open http://localhost:3000

## Planned
- Push image to Amazon ECR
- Deploy on EC2 / ECS
- Monitor logs with CloudWatch
