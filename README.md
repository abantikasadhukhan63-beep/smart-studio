# Smart Studio – Database Layer

This repository contains the PostgreSQL database schema for the Smart Studio project.  
It is designed to be run with Docker Compose.

## Getting Started

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/).
2. Clone this repository.
3. Run `docker-compose up -d` to start the database container.
4. Connect to the database using: docker exec -it smart-studio-db psql -U postgres -d smart_studio
5. The initial schema is automatically created from `db/01-init.sql`.

## Database Design

- **users**: stores user accounts.
- **projects**: containers for assets, owned by a user.
- **project_members**: many‑to‑many relationship between users and projects (with roles).
- **assets**: metadata for uploaded files, linked to a project and uploader.

All primary keys are UUIDs, generated via `pgcrypto`.

## Next Steps

Week 2 will add authentication columns and Row Level Security.