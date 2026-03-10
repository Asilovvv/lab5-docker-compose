# Docker Compose Lab5

Multi-container application using Docker Compose.

Services:
- Flask API
- PostgreSQL
- Redis

Run project:

docker compose up --build -d

Test API:

curl http://localhost:5001/health
curl http://localhost:5001/db-test
curl http://localhost:5001/cache-test
