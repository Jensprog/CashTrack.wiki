# Docker Compose Driftsättning

Detta dokument beskriver driftsättningen av CashTrack-applikationen med Docker Compose på en Ubuntu-server.

## Översikt

Driftsättningen använder:
- **Docker Compose** för att orchestrera containrar
- **Next.js** för frontend och backend
- **MySQL** för databas
- **Nginx** som reverse proxy
- **Let's Encrypt / Certbot** för SSL-certifikat

## Arkitektur

## Docker-filer

Driftsättningen använder följande filer:

### Dockerfile

```dockerfile
FROM node:18-alpine AS base

# Installera beroenden som behövs för Prisma
RUN apk add --no-cache libc6-compat openssl

# Sätt arbetskatalogen i containern
WORKDIR /app

# Kopiering av pakethanteraren för installation av beroenden
COPY package.json package-lock.json* ./

# Produktionsbyggen
FROM base AS builder
WORKDIR /app
COPY --from=base /app/package.json /app/package-lock.json* ./
RUN npm ci
COPY . .
RUN npx prisma generate
RUN npm run build

# Produktionskörning
FROM base AS runner
WORKDIR /app

ENV NODE_ENV production

# Skapa en icke-root-användare för att köra applikationen
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs
USER nextjs

# Kopiera byggda filer från byggsteget
COPY --from=builder --chown=nextjs:nodejs /app/.next ./.next
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json
COPY --from=builder /app/public ./public
COPY --from=builder /app/prisma ./prisma

# Exponera porten som applikationen lyssnar på
EXPOSE 3000

# Starta applikationen
CMD ["npm", "start"]
```

### docker-compose.yml (Bas)

```yaml
version: '3.8'

services:
  nextjs:
    container_name: cashtrack-nextjs
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=${NODE_ENV:-development}
      - DATABASE_URL=${DATABASE_URL}
      - JWT_SECRET=${JWT_SECRET}
    depends_on:
      - mysql
    networks:
      - cashtrack-network

  mysql:
    container_name: cashtrack-mysql
    image: mysql:8
    ports:
      - "3306:3306"
    environment:
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD:-password}
      - MYSQL_DATABASE=${MYSQL_DATABASE:-cashtrack}
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - cashtrack-network

volumes:
  mysql-data:

networks:
  cashtrack-network:
    driver: bridge
```

### docker-compose.development.yml

```yaml
version: '3.8'

services:
  nextjs:
    build:
      target: base
    command: npm run dev
    volumes:
      - .:/app
      - /app/node_modules
      - /app/.next
    environment:
      - NODE_ENV=development
      - DATABASE_URL=mysql://root:password@cashtrack-mysql:3306/cashtrack
      - JWT_SECRET=dev_secret
    restart: unless-stopped

  mysql:
    environment:
      - MYSQL_ROOT_PASSWORD=password
      - MYSQL_DATABASE=cashtrack
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    restart: unless-stopped
```

### docker-compose.production.yml

```yaml
version: '3.8'

services:
  nextjs:
    restart: always
    environment:
      - NODE_ENV=production
      - DATABASE_URL=mysql://root:${MYSQL_ROOT_PASSWORD:-password}@cashtrack-mysql:3306/${MYSQL_DATABASE:-cashtrack}
      - JWT_SECRET=${JWT_SECRET:-secure_production_secret}

  mysql:
    restart: always
    environment:
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD:-password}
      - MYSQL_DATABASE=${MYSQL_DATABASE:-cashtrack}
    volumes:
      - mysql-data:/var/lib/mysql

  nginx:
    container_name: cashtrack-nginx
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/conf:/etc/nginx/conf.d
      - ./nginx/ssl:/etc/nginx/ssl
      - ./nginx/certbot/conf:/etc/letsencrypt
      - ./nginx/certbot/www:/var/www/certbot
    restart: always
    depends_on:
      - nextjs
    networks:
      - cashtrack-network

  certbot:
    container_name: cashtrack-certbot
    image: certbot/certbot
    volumes:
      - ./nginx/certbot/conf:/etc/letsencrypt
      - ./nginx/certbot/www:/var/www/certbot
    command: certonly --webroot --webroot-path=/var/www/certbot --email student@example.com --agree-tos --no-eff-email --force-renewal -d cscloud8-35.lnu.se
    depends_on:
      - nginx
```

## Nginx-konfigurationer

### nginx/conf/default.conf

```nginx
server {
    listen 80;
    server_name cscloud8-35.lnu.se;
    
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }
    
    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name cscloud8-35.lnu.se;
    
    ssl_certificate /etc/letsencrypt/live/cscloud8-35.lnu.se/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/cscloud8-35.lnu.se/privkey.pem;
    
    location / {
        proxy_pass http://nextjs:3000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
    
    location /api/ {
        proxy_pass http://nextjs:3000/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

### nginx/conf/init.conf

```nginx
server {
    listen 80;
    server_name cscloud8-35.lnu.se;
    
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }
    
    location / {
        proxy_pass http://nextjs:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

## Let's Encrypt Initieringsskript

### init-letsencrypt.sh

```bash
#!/bin/bash

set -e

# Kopiera init.conf till nginx/conf/default.conf för att starta med
cp nginx/conf/init.conf nginx/conf/default.conf

echo "Startar nginx för att hantera certbot-verifiering..."
docker-compose -f docker-compose.yml -f docker-compose.production.yml up -d nginx

# Vänta på att nginx ska starta
echo "Väntar på att nginx ska starta..."
sleep 10

echo "Försöker skaffa SSL-certifikat med certbot..."
docker-compose -f docker-compose.yml -f docker-compose.production.yml run --rm certbot certonly --webroot --webroot-path=/var/www/certbot --email student@example.com --agree-tos --no-eff-email --force-renewal -d cscloud8-35.lnu.se --non-interactive

# Kontrollera om certifikaten skapades
if [ -d "nginx/certbot/conf/live/cscloud8-35.lnu.se" ]; then
  echo "Certifikatet skapades framgångsrikt! Byter till HTTPS-konfiguration."
  cp nginx/conf/default.conf nginx/conf/default.conf.bak
  docker-compose -f docker-compose.yml -f docker-compose.production.yml restart nginx
else
  echo "Certifikat skapades inte. Kontrollera felen och försök igen."
fi

echo "Startar övriga tjänster..."
docker-compose -f docker-compose.yml -f docker-compose.production.yml up -d

echo "Initieringsprocessen är klar!"
```

## Driftsättningssteg

### 1. Serverförberedelser

```bash
# Anslut till servern via SSH
ssh -i ~/.ssh/cscloud_key.pem ubuntu@cscloud8-35.lnu.se

# Uppdatera paketlistan
sudo apt update

# Installera Docker och nödvändiga beroenden
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt update
sudo apt install -y docker-ce
sudo usermod -aG docker ${USER}

# Installera Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/download/v2.20.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Logga ut och in igen för att docker-grupp-ändringarna ska träda i kraft
exit
ssh -i ~/.ssh/cscloud_key.pem ubuntu@cscloud8-35.lnu.se
```

### 2. Klona och förbereda projektet

```bash
# Skapa projektmapp
mkdir -p ~/cashtrack
cd ~/cashtrack

# Klona Git-repositoriet
git clone -b main git@gitlab.lnu.se:1dv613/student/jk224vx/projects/cashtrack.git .

# Konfigurera Git (om det inte är gjort)
git config --global user.email "jk224vx@student.lnu.se"
git config --global user.name "Jens Karlsson"

# Skapa mappar för Nginx och Certbot
mkdir -p nginx/conf nginx/certbot/conf nginx/certbot/www nginx/ssl
```

### 3. Applikationsstart

```bash
# Starta docker-compose första gången
docker-compose -f docker-compose.yml -f docker-compose.production.yml up -d

# Kör Prisma-migreringar för att sätta upp databasen
docker-compose -f docker-compose.yml -f docker-compose.production.yml exec nextjs npx prisma migrate deploy

# Kör Let's Encrypt-initialiseringsskriptet för att få SSL-certifikat
./init-letsencrypt.sh
```

### 4. Verifiering

```bash
# Kontrollera status för containrar
docker-compose -f docker-compose.yml -f docker-compose.production.yml ps

# Se loggar
docker-compose -f docker-compose.yml -f docker-compose.production.yml logs
```

## Underhåll och uppdatering

### Hämta uppdateringar

```bash
# Hämta senaste ändringarna från Git
git pull origin main

# Starta om containrarna
docker-compose -f docker-compose.yml -f docker-compose.production.yml down
docker-compose -f docker-compose.yml -f docker-compose.production.yml up -d --build
```

### Databasmigrering

```bash
# Kör nya Prisma-migreringar
docker-compose -f docker-compose.yml -f docker-compose.production.yml exec nextjs npx prisma migrate deploy
```

### Felsökning

```bash
# Se loggar från alla tjänster
docker-compose -f docker-compose.yml -f docker-compose.production.yml logs

# Se loggar från en specifik tjänst
docker-compose -f docker-compose.yml -f docker-compose.production.yml logs nextjs

# Kontrollera databasanslutning
docker-compose -f docker-compose.yml -f docker-compose.production.yml exec nextjs npx prisma db pull

# Starta om en specifik tjänst
docker-compose -f docker-compose.yml -f docker-compose.production.yml restart nextjs
```

## Server-detaljer

- **IP-adress**: 194.47.178.35
- **Domännamn**: cscloud8-35.lnu.se
- **Öppna portar**: 22 (SSH), 80 (HTTP), 443 (HTTPS)
- **URL**: https://cscloud8-35.lnu.se

---

*Uppdaterad: April 2025*