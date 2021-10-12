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
-- phpMyAdmin SQL Dump
-- version 5.1.1
-- https://www.phpmyadmin.net/
--
-- Host: db
-- Gegenereerd op: 12 okt 2021 om 18:18
-- Serverversie: 5.7.35
-- PHP-versie: 7.4.20

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Database: `jotihunt`
--

-- --------------------------------------------------------

--
-- Tabelstructuur voor tabel `Apis`
--

CREATE TABLE `Apis` (
  `id` int(11) NOT NULL,
  `messageId` varchar(255) DEFAULT NULL,
  `title` varchar(255) DEFAULT NULL,
  `content` varchar(5000) DEFAULT NULL,
  `start` datetime DEFAULT NULL,
  `end` datetime DEFAULT NULL,
  `points` int(11) DEFAULT NULL,
  `createdAt` datetime NOT NULL,
  `updatedAt` datetime NOT NULL,
  `ApiTypeId` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Gegevens worden geëxporteerd voor tabel `Apis`
--

INSERT INTO `Apis` (`id`, `messageId`, `title`, `content`, `start`, `end`, `points`, `createdAt`, `updatedAt`, `ApiTypeId`) VALUES
(1, '10', 'Test API', NULL, '2021-10-07 21:09:00', NULL, NULL, '2021-10-12 17:32:16', '2021-10-12 17:32:16', 2),
(2, '9', 'Corona richtlijnen Jotihunt', 'Corona protocol Jotihunt 2021\n\nOmdat de Jotihunt 2021 wordt georganiseerd tijdens de corona pandemie gelden er een aantal richtlijnen. Inmiddels zijn het grootste deel van de corona richtlijnen van de overheid komen te vervallen. Om een veilige Jotihunt te kunnen organiseren hebben wij wel een aantal richtlijnen en adviezen:\n\nRichtlijnenVoor de basis richtlijnen verwijzen wij naar het factsheet van Scouting Nederland. Kom je tijdens de Jotihunt iemand tegen die aangeeft nog wel graag 1,5 meter afstand houden, heb hier dan respect voor en houd afstand. Vorm niet onnodig grote groepen onderweg. Aanvullend op deze richtlijnen hebben we een aantal adviezen specifiek op de jotihunt gericht.\n\nAdviezenVanuit de organisatie van de Jotihunt adviseren wij de deelnemende groepen om na te denken over de volgende maatregelen:\n\ngebruik mondkapjes als je samen langer dan 15 minuten in een auto zitzorg voor goede hygiene maatregelen. neem bijvoorbeeld desinfectiemiddel mee om handen te desinfecteren voor/na contact met vossen en/of andere deelnemers\n\nTot slotDe organisatie van de Jotihunt gaat er vanuit dat alle deelnemende groepen en deelnemers zijn/haar gezond verstand gebruiken en zelf hierin verantwoordelijkheid nemen. Verder gaan we er vanuit dat mensen met klachten thuis blijven en hooguit vanuit huis deelnemen aan de Jotihunt activiteiten. Immers kan je ook vanuit huis helpen met puzzelen of creatief denken\n\n\n', '2021-10-07 20:42:00', '2021-10-07 23:07:10', NULL, '2021-10-12 17:32:16', '2021-10-12 17:32:16', 3),
(3, '8', 'Jotihunt in 80 woorden', 'Hoe\ngaan we het doen?\n\nDe klassieke Jotihunt elementen zitten er gewoon in: hunten,\ntegenhunt en opdrachten.\n\nHet spel begint zaterdagochtend 16 oktober 09.00u en eindigt zondag 17 oktober\n00.00u (zaterdagnacht dus eigenlijk).\nPunten insturen kan tot 00.15u en dan gaan we tellen. Omdat we dit jaar\nallemaal werken op onze jaren \'80 MSX computers, doen we daar wel een nachtje\nover.\nDus voor de prijsuitreiking hoef je niet wakker te blijven, die doen we lekker\nde zondagochtend om 12.00u.\n', '2021-10-04 21:36:00', '2021-10-04 21:38:17', NULL, '2021-10-12 17:32:16', '2021-10-12 17:32:16', 3),
(4, '7', 'Lekker shoppen', 'Vet cool te gek gaaf.\n\nHup bestellen die handel, de webshop is vanaf nu open voor badges &amp; t-shirts\n\nBadge: 1,00 euro p.stte bestellen t/m do 14 oktober\n\nT-shirts zijn niet meer te bestellen, dit kon tot uiterlijk 6 oktober.De bestellingen zijn nu naar de drukker.\n\nBestellingen kunnen vrijdagavond 15 oktober en/of zaterdag 16 oktober afgehaald worden in Arnhem.De webshop is te vinden in het menu als je ingelogd bent.\n\n\n\n\n', '2021-09-27 21:43:00', '2021-10-07 20:45:00', NULL, '2021-10-12 17:32:16', '2021-10-12 17:32:16', 3),
(5, '2', 'Daar zijn we weer! Inschrijving Jotihunt 2021 is open.', 'Daar zijn er weer!\n\nInschrijving voor Jotihunt 2021 kan van start. 16 oktober laten we onze vossen weer los in Gelderland en kan de hunt weer beginnen.Nog wel in een aangepaste vorm, we denken dat op deze manier de grootste kans is dat we met de huidige richtlijnen alles door kunnen laten gaan.Jotihunt 2021 duurt 15 uur, eigenlijk dus 1 speelhelft. We spelen van zaterdag 16 oktober 09.00uur tot zondag 17 oktober 00.00uur. Uiteraard hebben we genoeg verrassingen in petto om het 15 spannende uren te laten zijn.\n\nVoor het thema duiken we terug naar de jaren \'80, dus naai maar alvast schoudervullingen in je uniform, doe alvast batterijen in je walkman, oefen Miami Vice tunes op de synthesizer en bouw jullie huntauto om tot A-team busje!\n\nExtra leuk: Deelname is dit jaar gratis, we vragen geen deelnemersbijdrage.De webshop zal binnenkort opengaan voor het bestellen van de badge en t-shirts (niet gratis)\n\nVossenteams kunnen zich ook weer aanmelden via de link op deze website.En mocht je de organisatie willen ondersteunen met vervoer en toezicht houden op het spel (Jachtopzichters / steunteam) mail dan naar info@jotihunt.nl\n\nInschrijving staat open tot en met vrijdag 1 oktober 2021\n', '2021-09-13 18:26:00', '2021-09-13 18:28:11', NULL, '2021-10-12 17:32:16', '2021-10-12 17:32:16', 3),
(6, '11', 'Hollywood Pictures', 'Who you gonna call..\n\nOm dit jaar goed te kunnen hunten, heb je een echte huntmobiel nodig. Dit voertuig met snufjes spoort vossen binnen no-time op!\n\nGenoeg inspiratie: KITT van Knight Rider, The A-team en Back to the Future.\n\nWij vinden alles best, zolang het maar uit de 80s komt.\n\nMinimumeisen: (10 punten)\n\nZorg dat je tenminste aan de onderstaande eisen voldoet, anders wordt de opdracht niet beoordeeld.\n\nEen driedimensionaal rijdend object waarvan tenminste twee wielen zichtbaar zijn. De wielen zijn net zo groot als een echte autoband.Het is duidelijk welk voertuig jullie uit de serie/film hebben nagemaakt.De carrosserie van het object is in verhouding met de realiteit. Gebruik de autobanden maar als referentie.Tenminste twee figuranten in de stijl uit de serie/film waar jullie het voertuig uit na hebben gemaakt.Het (groeps)logo van jullie groep is duidelijk zichtbaar op het voertuig.\n\nOverige punten (15 punten)\n\nEen nagebouwd decor in stijl van je huntmobiel.We zijn op zoek naar fotogenieke pracht, goede belichting en een echte 80s sfeer.De titel van de serie/film hebben jullie nagemaakt met karton en is te zien op de foto, zodat het net een echte poster lijkt.\n\nBonus (5 punten)\n\nHoe meer 80s sfeer, hoe meer punten, wees creatief en leef je uit!\n\nLET OP!\n\nGebruik van Photoshop of andere bewerkingsprogramma\'s is niet toegestaan! Dit geldt voor alle opdrachten, tenzij iets anders uitdrukkelijk vermeld is.\n\n\n', '2021-10-07 22:50:00', '2021-10-16 09:00:00', 30, '2021-10-12 17:32:16', '2021-10-12 17:32:16', 1),
(7, '6', 'We banner d\'r weer!', 'Hier staat een flitsend plaatje.Dit gifje willen we terug zien op de social media en/of website van jullie groep. Stuur ons de directe link naar het bericht.Uiteraard met beeldige caption over hoe dolgelukkig jullie zijn dat je deel gaat nemen aan Jotihunt 2021.Taggen vinden we leuk (maar levert geen extra punten op).De eerste 5 punten zijn binnen te halen en de leukste onderschriften krijgen extra puntje!\n\n\n', '2021-09-14 21:17:00', '2021-10-15 20:00:00', 6, '2021-10-12 17:32:16', '2021-10-12 17:32:16', 1);

-- --------------------------------------------------------

--
-- Tabelstructuur voor tabel `ApiTypes`
--

CREATE TABLE `ApiTypes` (
  `id` int(11) NOT NULL,
  `name` varchar(255) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Gegevens worden geëxporteerd voor tabel `ApiTypes`
--

INSERT INTO `ApiTypes` (`id`, `name`) VALUES
(1, 'Opdracht'),
(2, 'Hint'),
(3, 'Nieuws');

-- --------------------------------------------------------

--
-- Tabelstructuur voor tabel `CarHistories`
--

CREATE TABLE `CarHistories` (
  `id` int(11) NOT NULL,
  `name` varchar(255) DEFAULT NULL,
  `latitude` float DEFAULT NULL,
  `longitude` float DEFAULT NULL,
  `createdAt` datetime NOT NULL,
  `updatedAt` datetime NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Tabelstructuur voor tabel `Cars`
--

CREATE TABLE `Cars` (
  `id` int(11) NOT NULL,
  `name` varchar(255) DEFAULT NULL,
  `latitude` float DEFAULT NULL,
  `longitude` float DEFAULT NULL,
  `createdAt` datetime NOT NULL,
  `updatedAt` datetime NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Tabelstructuur voor tabel `Groups`
--

CREATE TABLE `Groups` (
  `id` int(11) NOT NULL,
  `name` varchar(255) DEFAULT NULL,
  `town` varchar(255) DEFAULT NULL,
  `location` varchar(255) DEFAULT NULL,
  `latitude` float DEFAULT NULL,
  `longitude` float DEFAULT NULL,
  `visits` int(11) DEFAULT NULL,
  `SubareaId` int(11) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Tabelstructuur voor tabel `Hints`
--

CREATE TABLE `Hints` (
  `id` int(11) NOT NULL,
  `latitude` float DEFAULT NULL,
  `longitude` float DEFAULT NULL,
  `rdx` int(11) DEFAULT NULL,
  `rdy` int(11) DEFAULT NULL,
  `address` varchar(255) DEFAULT NULL,
  `createdAt` datetime NOT NULL,
  `updatedAt` datetime NOT NULL,
  `SubareaId` int(11) NOT NULL,
  `HintTypeId` int(11) NOT NULL,
  `UserId` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Tabelstructuur voor tabel `HintTypes`
--

CREATE TABLE `HintTypes` (
  `id` int(11) NOT NULL,
  `name` varchar(255) DEFAULT NULL,
  `icon` varchar(255) DEFAULT NULL,
  `color` varchar(255) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Gegevens worden geëxporteerd voor tabel `HintTypes`
--

INSERT INTO `HintTypes` (`id`, `name`, `icon`, `color`) VALUES
(1, 'hint', NULL, '655215'),
(2, 'hunt', NULL, 'BA521E'),
(3, 'message', NULL, '0000FF');

-- --------------------------------------------------------

--
-- Tabelstructuur voor tabel `Statuses`
--

CREATE TABLE `Statuses` (
  `id` int(11) NOT NULL,
  `status` varchar(255) DEFAULT NULL,
  `statuscolor` varchar(255) DEFAULT NULL,
  `description` varchar(255) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Gegevens worden geëxporteerd voor tabel `Statuses`
--

INSERT INTO `Statuses` (`id`, `status`, `statuscolor`, `description`) VALUES
(1, 'groen', 'success', '008000'),
(2, 'oranje', 'warning', 'FFA500'),
(3, 'rood', 'danger', 'FF0000');

-- --------------------------------------------------------

--
-- Tabelstructuur voor tabel `Subareas`
--

CREATE TABLE `Subareas` (
  `id` int(11) NOT NULL,
  `name` varchar(255) DEFAULT NULL,
  `color` varchar(255) DEFAULT NULL,
  `latCenter` float DEFAULT NULL,
  `lonCenter` float DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Gegevens worden geëxporteerd voor tabel `Subareas`
--

INSERT INTO `Subareas` (`id`, `name`, `color`, `latCenter`, `lonCenter`) VALUES
(1, 'Alpha', 'FD0100', 52.2987, 5.62962),
(2, 'Bravo', 'EEDE04', 52.2661, 6.15522),
(3, 'Charlie', 'A0D636', 51.965, 6.28889),
(4, 'Delta', '2fa236', 51.9294, 6.07696),
(5, 'Echo', 'F76915', 51.8883, 5.60556),
(6, 'Foxtrot', '333ED4', 52.0286, 5.55891),
(7, 'Niet ingesteld', 'FFFFFF', NULL, NULL);

-- --------------------------------------------------------

--
-- Tabelstructuur voor tabel `SubareaStatuses`
--

CREATE TABLE `SubareaStatuses` (
  `id` int(11) NOT NULL,
  `createdAt` datetime NOT NULL,
  `updatedAt` datetime NOT NULL,
  `StatusId` int(11) DEFAULT NULL,
  `SubareaId` int(11) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Gegevens worden geëxporteerd voor tabel `SubareaStatuses`
--

INSERT INTO `SubareaStatuses` (`id`, `createdAt`, `updatedAt`, `StatusId`, `SubareaId`) VALUES
(1, '2021-10-12 17:33:19', '2021-10-12 17:33:19', 1, 1),
(3, '2021-10-12 17:33:19', '2021-10-12 17:33:19', 1, 2),
(4, '2021-10-12 17:33:19', '2021-10-12 17:33:19', 1, 3),
(5, '2021-10-12 17:33:19', '2021-10-12 17:33:19', 1, 4),
(6, '2021-10-12 17:33:19', '2021-10-12 17:33:19', 1, 5),
(7, '2021-10-12 17:34:18', '2021-10-12 17:34:18', 3, 2),
(8, '2021-10-12 17:34:18', '2021-10-12 17:34:18', 3, 1),
(9, '2021-10-12 17:34:18', '2021-10-12 17:34:18', 3, 3),
(10, '2021-10-12 17:34:18', '2021-10-12 17:34:18', 3, 4),
(11, '2021-10-12 17:34:18', '2021-10-12 17:34:18', 3, 5),
(12, '2021-10-12 17:33:19', '2021-10-12 17:33:19', 1, 6),
(13, '2021-10-12 17:35:19', '2021-10-12 17:35:19', 3, 6);

-- --------------------------------------------------------

--
-- Tabelstructuur voor tabel `Users`
--

CREATE TABLE `Users` (
  `id` int(11) NOT NULL,
  `name` varchar(255) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Gegevens worden geëxporteerd voor tabel `Users`
--

INSERT INTO `Users` (`id`, `name`) VALUES
(1, 'Gebruiker\r\n');

--
-- Indexen voor geëxporteerde tabellen
--

--
-- Indexen voor tabel `Apis`
--
ALTER TABLE `Apis`
  ADD PRIMARY KEY (`id`),
  ADD KEY `ApiTypeId` (`ApiTypeId`);

--
-- Indexen voor tabel `ApiTypes`
--
ALTER TABLE `ApiTypes`
  ADD PRIMARY KEY (`id`);

--
-- Indexen voor tabel `CarHistories`
--
ALTER TABLE `CarHistories`
  ADD PRIMARY KEY (`id`);

--
-- Indexen voor tabel `Cars`
--
ALTER TABLE `Cars`
  ADD PRIMARY KEY (`id`);

--
-- Indexen voor tabel `Groups`
--
ALTER TABLE `Groups`
  ADD PRIMARY KEY (`id`),
  ADD KEY `SubareaId` (`SubareaId`);

--
-- Indexen voor tabel `Hints`
--
ALTER TABLE `Hints`
  ADD PRIMARY KEY (`id`),
  ADD KEY `SubareaId` (`SubareaId`),
  ADD KEY `HintTypeId` (`HintTypeId`),
  ADD KEY `UserId` (`UserId`);

--
-- Indexen voor tabel `HintTypes`
--
ALTER TABLE `HintTypes`
  ADD PRIMARY KEY (`id`);

--
-- Indexen voor tabel `Statuses`
--
ALTER TABLE `Statuses`
  ADD PRIMARY KEY (`id`);

--
-- Indexen voor tabel `Subareas`
--
ALTER TABLE `Subareas`
  ADD PRIMARY KEY (`id`);

--
-- Indexen voor tabel `SubareaStatuses`
--
ALTER TABLE `SubareaStatuses`
  ADD PRIMARY KEY (`id`),
  ADD KEY `StatusId` (`StatusId`),
  ADD KEY `SubareaId` (`SubareaId`);

--
-- Indexen voor tabel `Users`
--
ALTER TABLE `Users`
  ADD PRIMARY KEY (`id`);

--
-- AUTO_INCREMENT voor geëxporteerde tabellen
--

--
-- AUTO_INCREMENT voor een tabel `Apis`
--
ALTER TABLE `Apis`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=8;

--
-- AUTO_INCREMENT voor een tabel `ApiTypes`
--
ALTER TABLE `ApiTypes`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=4;

--
-- AUTO_INCREMENT voor een tabel `CarHistories`
--
ALTER TABLE `CarHistories`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;

--
-- AUTO_INCREMENT voor een tabel `Cars`
--
ALTER TABLE `Cars`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;

--
-- AUTO_INCREMENT voor een tabel `Groups`
--
ALTER TABLE `Groups`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=139;

--
-- AUTO_INCREMENT voor een tabel `Hints`
--
ALTER TABLE `Hints`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=6;

--
-- AUTO_INCREMENT voor een tabel `HintTypes`
--
ALTER TABLE `HintTypes`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=4;

--
-- AUTO_INCREMENT voor een tabel `Statuses`
--
ALTER TABLE `Statuses`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=4;

--
-- AUTO_INCREMENT voor een tabel `Subareas`
--
ALTER TABLE `Subareas`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=8;

--
-- AUTO_INCREMENT voor een tabel `SubareaStatuses`
--
ALTER TABLE `SubareaStatuses`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=14;

--
-- AUTO_INCREMENT voor een tabel `Users`
--
ALTER TABLE `Users`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=2;

--
-- Beperkingen voor geëxporteerde tabellen
--

--
-- Beperkingen voor tabel `Apis`
--
ALTER TABLE `Apis`
  ADD CONSTRAINT `Apis_ibfk_1` FOREIGN KEY (`ApiTypeId`) REFERENCES `ApiTypes` (`id`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Beperkingen voor tabel `Groups`
--
ALTER TABLE `Groups`
  ADD CONSTRAINT `Groups_ibfk_1` FOREIGN KEY (`SubareaId`) REFERENCES `Subareas` (`id`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Beperkingen voor tabel `Hints`
--
ALTER TABLE `Hints`
  ADD CONSTRAINT `Hints_ibfk_1` FOREIGN KEY (`SubareaId`) REFERENCES `Subareas` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
  ADD CONSTRAINT `Hints_ibfk_2` FOREIGN KEY (`HintTypeId`) REFERENCES `HintTypes` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
  ADD CONSTRAINT `Hints_ibfk_3` FOREIGN KEY (`UserId`) REFERENCES `Users` (`id`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Beperkingen voor tabel `SubareaStatuses`
--
ALTER TABLE `SubareaStatuses`
  ADD CONSTRAINT `SubareaStatuses_ibfk_1` FOREIGN KEY (`StatusId`) REFERENCES `Statuses` (`id`) ON DELETE SET NULL ON UPDATE CASCADE,
  ADD CONSTRAINT `SubareaStatuses_ibfk_2` FOREIGN KEY (`SubareaId`) REFERENCES `Subareas` (`id`) ON DELETE SET NULL ON UPDATE CASCADE;
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
```
