# Traefik

```sh
sudo apt-get install -y apache2-utils
```

Create a file `traefik.toml`:

```toml
[entryPoints]
  [entryPoints.web]
    address = ":80"
    [entryPoints.web.http.redirections.entryPoint]
      to = "websecure"
      scheme = "https"
  [entryPoints.websecure]
    address = ":443"

[api]
  dashboard = true
[certificatesResolvers.lets-encrypt.acme]
  email = "tristan@scouting-ijsselgroep.nl"
  storage = "acme.json"
  [certificatesResolvers.lets-encrypt.acme.tlsChallenge]

[providers.docker]
  watch = true
  network = "web"

```

Create an `acme.json` file:
```sh
touch acme.json
chmod 600 acme.json
```




# Jotihunt app

Create a file for Docker compose, using the following configuration: 
```yaml
version: "3.7"

services:
  mysql:
    image: mysql:5.7
    container_name: db
    restart: always
    volumes:
      - /var/lib/mysql:/var/lib/mysql
    environment:
      - MYSQL_ROOT_PASSWORD=random-password
    networks:
      - jotihunt
    labels:
      - traefik.enable = false
  phpmyadmin:
    image: phpmyadmin/phpmyadmin:latest
    container_name: phpmyadmin
    restart: always
    networks:
      - jotihunt
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.whoami.rule=Host(`phpmyadmin.scouting-ijsselgroep.nl`)"
      - "traefik.http.routers.whoami.entrypoints=websecure"
      - "traefik.http.routers.whoami.tls.certresolver=myresolver"
  jotihunt:
    image:  tristandb/jotihunt:production
    container_name: jotihunt
    restart: always
    environment:
      - DATABASE_URL=mysql://root:random-password@mysql/jotihunt
      - RUN_COUNTER=9
      - PORT=3000
      - AUTH0_CLIENT_ID=${AUTH0_CLIENT_ID}
      - AUTH0_DOMAIN=${AUTH0_DOMAIN}
      - TELEGRAM_TOKEN=${TELEGRAM_TOKEN}
      - GOOGLE_AUTH_TOKEN=${GOOGLE_AUTH_TOKEN}
      - GOOGLE_SERVER_AUTH_TOKEN=${GOOGLE_AUTH_TOKEN}
      - GOOGLE_CLIENT_AUTH_TOKEN=${GOOGLE_CLIENT_AUTH_TOKEN}
      - KML_FILENAME=${KML_FILENAME}
      - POLLER_INTERVAL_SECONDS=61
      - POLLER_API_KEY=${JOTIHUNT_POLLER_API_KEY}
    networks:
      - jotihunt
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.whoami.rule=Host(`jotihunt.scouting-ijsselgroep.nl`)"
      - "traefik.http.routers.whoami.entrypoints=websecure"
      - "traefik.http.routers.whoami.tls.certresolver=myresolver"
  clairvoyance:
    image: tristandb/clairvoyance:latest
    container_name: clairvoyance
    restart: always
    environment:
      - AUTH0_CLIENT_ID=${AUTH0_CLIENT_ID}
      - AUTH0_DOMAIN=${AUTH0_DOMAIN}
      - TELEGRAM_TOKEN=${TELEGRAM_TOKEN}
      - GOOGLE_AUTH_TOKEN=${GOOGLE_AUTH_TOKEN}
      - GOOGLE_SERVER_AUTH_TOKEN=${GOOGLE_AUTH_TOKEN}
      - GOOGLE_CLIENT_AUTH_TOKEN=${GOOGLE_CLIENT_AUTH_TOKEN}
      - KML_FILENAME=${KML_FILENAME}
      - POLLER_INTERVAL_SECONDS=61
      - POLLER_API_KEY=${JOTIHUNT_POLLER_API_KEY}
    volumes:
      - ${PWD}/${KML_FILENAME}:/pythonapp/${KML_FILENAME}
    networks:
      - jotihunt
    labels:
      - traefik.enable = false
  divinity:
    image: tristandb/divinity:latest
    container_name: divinity
    restart: always
    environment:
      - AUTH0_CLIENT_ID=${AUTH0_CLIENT_ID}
      - AUTH0_DOMAIN=${AUTH0_DOMAIN}
      - TELEGRAM_TOKEN=${TELEGRAM_TOKEN}
      - GOOGLE_AUTH_TOKEN=${GOOGLE_AUTH_TOKEN}
      - GOOGLE_SERVER_AUTH_TOKEN=${GOOGLE_AUTH_TOKEN}
      - GOOGLE_CLIENT_AUTH_TOKEN=${GOOGLE_CLIENT_AUTH_TOKEN}
      - KML_FILENAME=${KML_FILENAME}
      - POLLER_INTERVAL_SECONDS=61
      - POLLER_API_KEY=${JOTIHUNT_POLLER_API_KEY}
    networks:
      - jotihunt
    labels:
      - traefik.enable = false
  traefik:
    image: traefik:v2.5
    restart: always
    command:
      - "--log.level=DEBUG"
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"
      - "--certificatesresolvers.myresolver.acme.dnschallenge=true"
      - "--certificatesresolvers.myresolver.acme.dnschallenge.provider=cloudflare"
      #- "--certificatesresolvers.myresolver.acme.caserver=https://acme-staging-v02.api.letsencrypt.org/directory"
      - "--certificatesresolvers.myresolver.acme.email=postmaster@example.com"
      - "--certificatesresolvers.myresolver.acme.storage=/letsencrypt/acme.json"
    ports:
      - 80:80
      - 443:443
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - "./letsencrypt:/letsencrypt"
    container_name: traefik
    environment:
      # Cloudflare Global API Key for Let's Encrypt
      - CF_API_EMAIL=${CLOUDFLARE_API_EMAIL}
      - CF_API_KEY=${CLOUDFLARE_API_KEY}
      - C_COUNTER=1
    networks:
      - jotihunt
networks:
    jotihunt:
         name: jotihunt
```

Create a `.env` file, and fill the parameters:
```
AUTH0_CLIENT_ID=${AUTH0_CLIENT_ID}
AUTH0_DOMAIN=${AUTH0_DOMAIN}
TELEGRAM_TOKEN=${TELEGRAM_TOKEN}
GOOGLE_AUTH_TOKEN=${GOOGLE_AUTH_TOKEN}
GOOGLE_SERVER_AUTH_TOKEN=${GOOGLE_AUTH_TOKEN}
GOOGLE_CLIENT_AUTH_TOKEN=${GOOGLE_CLIENT_AUTH_TOKEN}
KML_FILENAME=${KML_NAME}
POLLER_INTERVAL_SECONDS=61
JOTIHUNT_POLLER_API_KEY=${JOTIHUNT_POLLER_API_KEY}
CLOUDFLARE_API_EMAIL=${CLOUDFLARE_API_EMAIL}
CLOUDFLARE_API_KEY=${CLOUDFLARE_API_KEY}
```

Spin up the database, create a database, and spinup the entire stack.
```
docker-compose up -d MySQL
docker exec -it db bash
mysql -p 
CREATE DATABASE jotihunt;
docker-compose up -d
```
