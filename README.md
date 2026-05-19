# SSL/TLS helper for Nginx and Certbot

## Description

This repo is for simply get SSL certificates to your domain. You can use it, when you set up your project with Nginx. For me, it was difficult to set up in first time SSL certificates, and now I want to show you faster way to get it

## Step-by-step guide

1. Rename .env.example to .env and open it

```bash
# Copy's .env.example and names it .env
cp .env.example.env
# Open .env with your preferred editor (for me, it's nano)
nano .env
```

2. Setup in .env your domains and email for certbot. You can use variable `APPS_ENTRYPOINT` to faster setup. Example:

```text
# Entrypoint
APPS_ENTRYPOINT=example.com

# Your domains
APPS_BASE_DOMAIN="${APPS_ENTRYPOINT}"
APPS_WWW_DOMAIN="www.${APPS_ENTRYPOINT}"
APPS_API_DOMAIN="api.${APPS_ENTRYPOINT}"

# Email, which using for certbot
CERTBOT_EMAIL=example@example.com
```

3. Run docker-compose in your server. Before it, ensure that 80 port is open:

```bash
# Check port (Windows)
netstat -an | find «:80»
# Check port (Linux/MacOS)
sudo lsof -i -P | grep LISTEN | grep :22
# Run docker container
docker compose up -d
```

4. Load your .env file:
```bash
source .env
```

5. Execute certbot to get certificates to your domain:
```bash
# There you should only add your domains, which you setup in .env
docker run --rm -it \
  -v $(pwd)/ssl/conf:/etc/letsencrypt \
  -v $(pwd)/ssl/www:/var/www/certbot \
  certbot/certbot certonly --webroot \
  --webroot-path=/var/www/certbot \
  --email ${CERTBOT_EMAIL} \
  --agree-tos \
  --no-eff-email \
  --domains ${APPS_MAIN_DOMAIN} \
  --domains ${APPS_WWW_DOMAIN} \
  --domains ${APPS_API_DOMAIN} \
```

6. Remove docker compose

```bash
docker compose down -v
```

7. Then, you get in `ssl` folder your certificates. You can just copy it in your project, setup nginx and use:

```bash
# Copy your ssl folder to project
cp -r ssl /your-project-folder/
# Then configure nginx
```