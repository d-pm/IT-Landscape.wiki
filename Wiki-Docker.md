## Inleiding tot Docker

Docker is een open-source platform waarmee je applicaties kan verpakken in zogenaamde **containers**. Een container bevat alles wat een applicatie nodig heeft om te draaien: de code, de runtime, bibliotheken en configuratiebestanden. Hierdoor werkt een applicatie altijd op dezelfde manier, ongeacht op welk systeem ze draait.

### Waarom Docker?

Vroeger was het een veelvoorkomend probleem dat software op de ene computer wel werkte, maar op een andere niet. Dit kwam door verschillen in besturingssysteem, geïnstalleerde softwareversies of configuraties. Docker lost dit op door alles in één portable eenheid te stoppen.

**Voordelen van Docker:**
- Consistente omgeving op elk systeem
- Snellere deployments
- Efficiënter gebruik van systeembronnen dan virtuele machines
- Eenvoudig te schalen

### Historische context

Docker werd in 2013 gelanceerd door Solomon Hykes bij het bedrijf dotCloud. Het was gebaseerd op Linux-technologieën zoals **namespaces** en **cgroups**. Sindsdien is Docker uitgegroeid tot de standaard voor containerisatie in de IT-wereld. Vandaag de dag gebruiken grote bedrijven zoals Google, Netflix en Spotify Docker om hun applicaties te beheren.

---

## Installatie-instructies

> <img width="600" alt="image" src="https://github.com/user-attachments/assets/31b16810-2bc2-4a18-8381-bfd40e342301" />

1. Ga naar [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
2. Download de versie voor jouw besturingssysteem (Windows / Mac / Linux)
3. Voer het installatieprogramma uit en volg de stappen op het scherm
4. Start Docker Desktop op na de installatie
5. Controleer de installatie door een terminal te openen en het volgende commando in te geven:

```bash
docker --version
```


><img width="300" alt="image" src="https://github.com/user-attachments/assets/710b5542-aff0-492d-94ac-6eb7fac32166" />

## Basiscommando's

><img width="600" alt="image" src="https://github.com/user-attachments/assets/b3aaa24b-c3d6-4e8e-9700-e753048d7dfa" />

### Images

| Commando | Beschrijving |
|----------|-------------|
| `docker pull <image>` | Download een image van Docker Hub |
| `docker images` | Toon alle lokaal geïnstalleerde images |
| `docker rmi <image>` | Verwijder een image |
| `docker build -t <naam> .` | Bouw een image op basis van een Dockerfile |

### Containers

| Commando | Beschrijving |
|----------|-------------|
| `docker run <image>` | Maak en start een nieuwe container |
| `docker run -d <image>` | Start een container op de achtergrond (detached) |
| `docker run -p 8080:80 <image>` | Koppel poort 8080 van de host aan poort 80 van de container |
| `docker ps` | Toon alle actieve containers |
| `docker ps -a` | Toon alle containers (ook gestopte) |
| `docker stop <container>` | Stop een actieve container |
| `docker rm <container>` | Verwijder een gestopte container |
| `docker exec -it <container> bash` | Open een terminal binnenin een container |
| `docker logs <container>` | Bekijk de logs van een container |

**Voorbeeld:**

```bash
docker run -d -p 8080:80 --name mijn-website nginx
```

Dit start een Nginx webserver op de achtergrond, bereikbaar via `http://localhost:8080`.

---

## Dockerfile

Een **Dockerfile** is een tekstbestand dat instructies bevat om een Docker image te bouwen. Docker leest dit bestand en voert de instructies stap voor stap uit.

**Voorbeeld van een Dockerfile:**

```dockerfile
# Gebruik een officiële Node.js image als basis
FROM node:18

# Stel de werkmap in de container in
WORKDIR /app

# Kopieer package.json naar de container
COPY package.json .

# Installeer de afhankelijkheden
RUN npm install

# Kopieer de rest van de broncode
COPY . .

# Stel de poort in waarop de app luistert
EXPOSE 3000

# Commando om de applicatie te starten
CMD ["node", "server.js"]
```

**Uitleg per instructie:**

| Instructie | Beschrijving |
|------------|-------------|
| `FROM` | Bepaalt de basisimage waarop verder gebouwd wordt |
| `WORKDIR` | Stelt de werkmap in binnen de container |
| `COPY` | Kopieert bestanden van de host naar de container |
| `RUN` | Voert een commando uit tijdens het bouwen van de image |
| `EXPOSE` | Geeft aan welke poort de container gebruikt |
| `CMD` | Het commando dat uitgevoerd wordt wanneer de container start |

---

## Docker Compose

**Docker Compose** is een tool waarmee je meerdere Docker-containers tegelijk kan definiëren en beheren via één YAML-bestand (`docker-compose.yml`). Dit is handig wanneer een applicatie uit meerdere diensten bestaat, zoals een webserver én een database.

**Voorbeeld van een docker-compose.yml:**

```yaml
version: '3.8'

services:
  web:
    image: nginx
    ports:
      - "8080:80"
    depends_on:
      - db

  db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: geheim
      MYSQL_DATABASE: mijndb
    volumes:
      - db-data:/var/lib/mysql

volumes:
  db-data:
```

**Uitleg van de onderdelen:**

| Onderdeel | Beschrijving |
|-----------|-------------|
| `services` | Definieert de verschillende containers |
| `web` | Een Nginx webserver bereikbaar op poort 8080 |
| `db` | Een MySQL database met omgevingsvariabelen |
| `depends_on` | Zorgt dat de webserver pas start nadat de database klaar is |
| `volumes` | Persistente opslag zodat data bewaard blijft na het stoppen |

**Handige commando's:**

```bash
docker compose up -d       # Start alle services op de achtergrond
docker compose down        # Stop en verwijder alle containers
docker compose logs        # Bekijk de logs van alle services
docker compose ps          # Overzicht van draaiende services
```

