# gaming

Multi-service Node.js application behind Nginx reverse proxy, managed via Docker Compose and fronted by Cloudflare DNS.

## Architecture

```
Cloudflare (DNS + Proxy)
        │
        ▼
   ┌─────────┐
   │  Nginx   │  :80 (→301 HTTPS)  /  :443 (SSL termination)
   └────┬─────┘
        │  Docker network
   ┌────┴──────────────────────┐
   │    │        │       │     │
  user  api     bo   affiliate
 :3000 :3001  :3002   :3003
```

| Subdomain                | Service     | Internal Port |
| ------------------------ | ----------- | ------------- |
| `user.bigslotz.net`      | user        | 3000          |
| `api.bigslotz.net`       | api         | 3001          |
| `bo.bigslotz.net`        | bo          | 3002          |
| `affiliate.bigslotz.net` | affiliate   | 3003          |

## Prerequisites

- Docker & Docker Compose
- Cloudflare Origin Certificate (or your own TLS cert/key)

## SSL Setup

Place your certificate and key in `nginx/ssl/`:

```bash
cp fullchain.pem nginx/ssl/bigslotz.crt
cp privkey.pem   nginx/ssl/bigslotz.key
chmod 600 nginx/ssl/bigslotz.key
```

If you use **Cloudflare Full (Strict)** SSL mode, generate an Origin Certificate from the Cloudflare dashboard and place it here. This is the recommended approach.

## Quick Start

```bash
# Place your Node.js app code in apps/user, apps/api, apps/bo, apps/affiliate

# Start everything
docker compose up -d

# Check logs
docker compose logs -f nginx

# Restart after config changes
docker compose restart nginx
```

## Cloudflare Configuration

1. **DNS**: Create A/AAAA records for each subdomain pointing to your server IP, with the orange cloud (Proxy) enabled.
2. **SSL/TLS Mode**: Set to **Full (Strict)** in the Cloudflare dashboard.
3. **Origin Certificate**: Generate one for `*.bigslotz.net` and `bigslotz.net` and place in `nginx/ssl/`.

## File Structure

```
.
├── docker-compose.yml
├── nginx/
│   ├── nginx.conf              # Main nginx config
│   ├── conf.d/
│   │   └── default.conf        # Server blocks, upstreams, SSL
│   └── ssl/
│       ├── bigslotz.crt        # Your TLS certificate (not committed)
│       └── bigslotz.key        # Your TLS private key (not committed)
└── apps/
    ├── user/                   # Node app on port 3000
    ├── api/                    # Node app on port 3001
    ├── bo/                     # Node app on port 3002
    └── affiliate/              # Node app on port 3003
```
