# Shared PostgreSQL + Adminer (Mobile & Web GUI)

Docker Compose setup for a shared PostgreSQL 16 database server + lightweight Adminer Web GUI (`~30 MB RAM`), bound safely to `127.0.0.1`.

## 1. Setup on Linux VPS / Server

```bash
cd ~/projects
git clone <your-github-repo-url> datacenter-postgres
cd datacenter-postgres
cp .env.example .env
nano .env   # Set a strong POSTGRES_PASSWORD
docker compose up -d
```

## 2. Create a Database for Any Project

```bash
docker exec -it shared-postgres psql -U postgres -c "CREATE DATABASE hotel_delta_dream;"
```

## 3. Connect Mobile / Web GUI via Caddy (`db.yourdomain.com`)

1. Generate password hash:
   ```bash
   docker exec caddy-proxy caddy hash-password --plaintext 'YourGuiPassword123'
   ```
2. Add to `~/projects/proxy/Caddyfile`:
   ```caddy
   db.yourdomain.com {
       basic_auth {
           admin PASTE_HASH_HERE
       }
       reverse_proxy localhost:8085
   }
   ```
3. Add DNS `A` record `db -> <YOUR_SERVER_IP>` in your DNS provider, then run:
   ```bash
   docker restart caddy-proxy
   ```
