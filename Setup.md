# Jotihunt website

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
      - MYSQL_ROOT_PASSWORD=${MYSQL_PASSWORD}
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
      - "traefik.http.routers.phpmyadmin.rule=Host(`phpmyadmin.scouting-ijsselgroep.nl`)"
      - "traefik.http.routers.phpmyadmin.entrypoints=websecure"
      - "traefik.http.routers.phpmyadmin.tls.certresolver=myresolver"
      - "traefik.http.services.phpmyadmin-service.loadbalancer.server.port=80"
  jotihunt:
    image:  tristandb/jotihunt:latest
    container_name: jotihunt
    restart: always
    volumes:
      - ${PWD}/${KML_FILENAME}:/reactapp/maps/${KML_FILENAME}
    environment:
      - DATABASE_URL=mysql://root:${MYSQL_PASSWORD}@mysql/jotihunt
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
      - "traefik.http.routers.jotihunt.rule=Host(`jotihunt.scouting-ijsselgroep.nl`)"
      - "traefik.http.routers.jotihunt.entrypoints=websecure"
      - "traefik.http.services.jotihunt-service.loadbalancer.server.port=3000"
      - "traefik.http.routers.jotihunt.tls.certresolver=myresolver"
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
      - "--certificatesresolvers.myresolver.acme.email=${CLOUDFLARE_API_EMAIL}"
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
AUTH0_CLIENT_ID= # Auth0 one page application client id
AUTH0_DOMAIN= # Auth0 one page application domain
TELEGRAM_TOKEN= # Create a new Telegram Auth Token
GOOGLE_AUTH_TOKEN= # Create a new Server API key, limited to Google Maps Directions & Geocode API
GOOGLE_SERVER_AUTH_TOKEN= # Create a new Server API key, limited to Google Maps Directions & Geocode API
GOOGLE_CLIENT_AUTH_TOKEN= # Create a new Server API key, limited to Google Maps Javascript API
KML_FILENAME= # KML file used as overlay. Not needed since 2019.
POLLER_INTERVAL_SECONDS=61
JOTIHUNT_POLLER_API_KEY=  # Found at jotihunt.net
CLOUDFLARE_API_EMAIL= # Cloudflare API email
CLOUDFLARE_API_KEY= # Cloudflare API global key
MYSQL_PASSWORD=
```

Spin up the database, create a database, and spinup the entire stack.
```
docker-compose up -d MySQL
docker exec -it db bash
mysql -p 
CREATE DATABASE jotihunt;
docker-compose up -d
```

```
INSERT INTO `ApiTypes` (`id`, `name`) VALUES
(1, 'Opdracht'),
(2, 'Hint'),
(3, 'Nieuws');

INSERT INTO `HintTypes` (`id`, `name`, `icon`, `color`) VALUES
(1, 'hint', NULL, '655215'),
(2, 'hunt', NULL, 'BA521E'),
(3, 'message', NULL, '0000FF');

INSERT INTO `Statuses` (`id`, `status`, `statuscolor`, `description`) VALUES
(1, 'groen', 'success', '008000'),
(2, 'oranje', 'warning', 'FFA500'),
(3, 'rood', 'danger', 'FF0000');

INSERT INTO `Subareas` (`id`, `name`, `color`, `latCenter`, `lonCenter`) VALUES
(1, 'Alpha', 'FD0100', 52.2987, 5.62962),
(2, 'Bravo', 'EEDE04', 52.2661, 6.15522),
(3, 'Charlie', 'A0D636', 51.965, 6.28889),
(4, 'Delta', '2fa236', 51.9294, 6.07696),
(5, 'Echo', 'F76915', 51.8883, 5.60556),
(6, 'Foxtrot', '333ED4', 52.0286, 5.55891),
(7, 'Niet ingesteld', 'FFFFFF', NULL, NULL);

INSERT INTO `SubareaStatuses` (`id`, `createdAt`, `updatedAt`, `StatusId`, `SubareaId`) VALUES
(1, '2021-10-12 17:33:19', '2021-10-12 17:33:19', 1, 1),
(3, '2021-10-12 17:33:19', '2021-10-12 17:33:19', 1, 2),
(4, '2021-10-12 17:33:19', '2021-10-12 17:33:19', 1, 3),
(5, '2021-10-12 17:33:19', '2021-10-12 17:33:19', 1, 4),
(6, '2021-10-12 17:33:19', '2021-10-12 17:33:19', 1, 5),
(12, '2021-10-12 17:33:19', '2021-10-12 17:33:19', 1, 6),

INSERT INTO `Users` (`id`, `name`) VALUES
(1, 'Gebruiker\r\n');
```
