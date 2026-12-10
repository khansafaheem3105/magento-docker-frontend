# Magento on Docker Compose with Custom Frontend and CI/CD

A Magento 2 backend and a custom storefront, deployed on AWS EC2 with Docker Compose and an automated GitHub Actions pipeline.

## Architecture

- Magento 2 (PHP-FPM, Nginx, MySQL 8, OpenSearch) in Docker Compose
- Custom frontend (HTML/JS) served by its own Nginx container, using Magento's GraphQL API
- Customer login and signup, products visible after login
- AWS EC2 (Ubuntu), security group with ports 22, 80 and 8080

## CI/CD pipeline (GitHub Actions)

1. **CI** runs on a self-hosted runner: builds the frontend Docker image and pushes it to Docker Hub, tagged with the commit ID and `latest`.
2. **CD** connects to the EC2 deployment VM over SSH, pulls the latest tagged image and runs `docker compose up -d`.

Every push to `main` updates the live site automatically.

## Run locally

    docker compose up -d --build

Create a `.env` file from `.env.example` first. Real secrets are never committed.

## Tech

Docker, Docker Compose, GitHub Actions, self-hosted runner, Docker Hub, AWS EC2, Nginx, Magento 2, GraphQL, Linux
