# Shared PostgreSQL + Adminer (Mobile & Web GUI)

Docker Compose setup for a shared PostgreSQL 16 database server + lightweight Adminer Web GUI (`~30 MB RAM`), bound safely to `127.0.0.1`.

## 1. Setup on Linux VPS / Server

```bash
cd ~/projects
git clone <your-github-repo-url> datacenter-postgres
cd datacenter-postgres
cp .env.example .env
```

Generate a strong PostgreSQL password on your server (optional):
```bash
openssl rand -base64 24
```

Put that password in `.env` and start the containers:
```bash
nano .env   # Set POSTGRES_PASSWORD
docker compose up -d
```

## 2. Create a Database for Any Project

```bash
docker exec -it shared-postgres psql -U postgres -c "CREATE DATABASE my_project_db;"
```

## 3. Connect Mobile / Web GUI via Caddy (`db.yourdomain.com`)

1. Generate a Caddy `basic_auth` password hash on your server:
   ```bash
   docker run --rm caddy:alpine caddy hash-password --plaintext 'YourStrongGuiPassword'
   ```
   Copy the generated `$2a$14$...` hash.

2. Add this block to `~/projects/proxy/Caddyfile`:
   ```caddy
   db.yourdomain.com {
       header Content-Security-Policy "upgrade-insecure-requests"
       basic_auth {
           admin PASTE_HASH_HERE
       }
       reverse_proxy localhost:8085
   }
   ```

3. Add DNS `A` record `db -> <YOUR_SERVER_IP>` in your DNS provider, then restart Caddy:
   ```bash
   docker restart caddy-proxy
   ```

## 4. Login Steps in Browser / Mobile

1. **Browser Sign-In Popup (Caddy Lock):**
   - **Username:** `admin`
   - **Password:** `YourStrongGuiPassword` (the plain password used to generate the Caddy hash)

2. **Adminer Login Screen:**
   - **System:** `PostgreSQL`
   - **Server:** `postgres`
   - **Username:** `postgres`
   - **Password:** `POSTGRES_PASSWORD` from `.env`
   - **Database:** *(leave blank to view all databases)*
