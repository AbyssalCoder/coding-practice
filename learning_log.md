## Reverse Proxy

Sits in front of backend servers and forwards client requests.

### Benefits
- SSL termination
- Load balancing
- Caching static content
- Hiding backend topology
- Rate limiting

### Nginx reverse proxy config
```nginx
server {
    listen 80;
    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
    }
}
```

## 2026-08-27

Practiced Load Balancers with some exercises.

Going to revisit this topic next week for deeper understanding.


<!-- formatting -->

## 2026-09-04

Morning study session: Linear Search.

The hands-on practice made the theory click.

## Docker Volumes

Volumes persist data beyond container lifecycle.

```bash
# Named volume
docker volume create mydata
docker run -v mydata:/app/data nginx

# Bind mount (host directory)
docker run -v $(pwd)/data:/app/data nginx

# List volumes
docker volume ls

# Inspect
docker volume inspect mydata
```

Prefer named volumes over bind mounts in production.


<!-- indent fix -->

## Docker Compose

Define multi-container apps in a single YAML file.

```yaml
# docker-compose.yml
version: '3.8'
services:
  web:
    build: .
    ports:
      - '8080:8080'
    depends_on:
      - db
  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data
volumes:
  pgdata:
```

```bash
docker compose up -d
docker compose logs -f
docker compose down
```

## REST API Principles

1. **Client-Server** separation
2. **Stateless** — each request carries all needed info
3. **Uniform Interface** — standard HTTP methods
4. **Resource-based** — URIs identify resources

### Example endpoints
```
GET    /api/users          # List users
GET    /api/users/42       # Get user 42
POST   /api/users          # Create user
PUT    /api/users/42       # Replace user 42
DELETE /api/users/42       # Delete user 42
```

Always use nouns for resources, not verbs.


<!-- updated examples -->


<!-- formatting -->

## 2026-12-08

Practiced Docker Networking with some exercises.

Going to revisit this topic next week for deeper understanding.

## 2026-12-27

Revisited Reverse Number and took better notes.

Connecting this to what I learned last week about related concepts.
