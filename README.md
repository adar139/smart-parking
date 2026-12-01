# Smart Parking License Plate Tracker

## Project Overview

Smart Parking License Plate Tracker is a lightweight parking management dashboard that displays vehicles currently parked and provides access to their images.

This project is built using Docker and Docker Compose and consists of two separate services: a web dashboard and an image storage server.

## Architecture

The application consists of two services:

- **Web:** Nginx serves the parking dashboard.
- **Storage:** Apache HTTP Server serves vehicle images.

The browser accesses the dashboard through port `8080`. Vehicle images are served separately through port `8081`.

## Technologies Used

- HTML and CSS
- Docker
- Docker Compose
- Nginx
- Apache HTTP Server
- Git
- GitHub

## Project Structure

```text
smart-parking/
├── web/
│   ├── index.html
│   └── Dockerfile
├── storage/
│   ├── Dockerfile
│   └── images/
│       ├── car1.jpg
│       ├── car2.jpg
│       └── car3.jpg
├── docker-compose.yml
└── README.md
```

## Services and Ports

| Service | Technology | Host Port | Container Port |
|---|---|---:|---:|
| Web | Nginx | 8080 | 80 |
| Storage | Apache | 8081 | 80 |

## Data Persistence

Vehicle images are stored on the host machine in `storage/images` and mounted into the Apache container using a bind mount.

The mount is configured as read-only (`ro`), allowing Apache to serve the images without modifying the host files.

Because the images are stored on the host machine, they remain available even when the containers are removed and recreated.

## Running the Project

Make sure Docker Desktop is running.

Build the images and start the services:

```bash
docker compose up -d --build
```

Open the dashboard:

http://localhost:8080

Access vehicle images directly:

http://localhost:8081/images/car1.jpg

## Useful Docker Compose Commands

View running services:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs
```

Follow logs in real time:

```bash
docker compose logs -f
```

Stop and remove the containers:

```bash
docker compose down
```

## Git Workflow

The project is version-controlled using Git and hosted on GitHub.

Typical workflow for committing changes:

```bash
git add .
git commit -m "Describe your changes"
git push
```

## Project Goals

- Containerize the web dashboard and image storage service.
- Use Docker Compose to manage multiple services.
- Implement persistent image storage.
- Use Git and GitHub for version control and collaboration.
- Implement automated Docker build checks using GitHub Actions.
