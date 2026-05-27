# MongoDB

## Inleiding tot MongoDB

**MongoDB** is een NoSQL-database die gegevens opslaat als flexibele JSON-achtige documenten (BSON). In tegenstelling tot traditionele SQL-databases werkt MongoDB niet met vaste tabelstructuren, maar met collecties van documenten die elk een eigen structuur kunnen hebben.

### Voordelen van een NoSQL database

| Voordeel | Beschrijving |
|----------|-------------|
| Flexibel schema | Geen vaste kolomstructuur vereist — elk document kan anders zijn |
| Horizontaal schaalbaar | Eenvoudig extra servers toevoegen bij meer data |
| Hoge prestaties | Snel lezen en schrijven van grote hoeveelheden data |
| Documentgebaseerd | Data wordt opgeslagen in JSON-achtige documenten, intuïtief voor ontwikkelaars |

### Praktische toepassingen van MongoDB

- **E-commerce** — Productcatalogi waarbij elk product verschillende eigenschappen heeft
- **Social media** — Gebruikersprofielen en posts opslaan
- **Real-time analytics** — Snel grote hoeveelheden data verwerken
- **IoT-toepassingen** — Sensordata bijhouden

---

## Installatie via Docker Compose

### Stap 1: docker-compose.yml aanmaken

Maak een nieuw bestand aan genaamd `docker-compose.yml` met de volgende inhoud:

```yaml
version: '3.8'

services:
  mongodb:
    image: mongo:latest
    container_name: mijn-mongodb
    restart: always
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: geheim
    volumes:
      - mongo_data:/data/db

  mongo-express:
    image: mongo-express:latest
    container_name: mongo-express
    restart: always
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: admin
      ME_CONFIG_MONGODB_ADMINPASSWORD: geheim
      ME_CONFIG_MONGODB_URL: mongodb://admin:geheim@mongodb:27017/
    depends_on:
      - mongodb

volumes:
  mongo_data:
```

### Stap 2: Containers opstarten

```bash
docker compose up -d
```

><img width="900" alt="image" src="https://github.com/user-attachments/assets/72e81573-34da-40e3-9d5a-7415c5a05944" />


- **MongoDB** draait op poort `27017`
- **Mongo Express** (beheerstool) is bereikbaar via `http://localhost:8081`

### Stap 3: Verbinding testen

```bash
docker exec -it mijn-mongodb mongosh -u admin -p geheim
```
><img width="600" alt="image" src="https://github.com/user-attachments/assets/6985c11b-0111-4e3a-bad2-3835e1b0eb7c" />


### Docker-commando's voor het beheren van de MongoDB container

| Commando | Beschrijving |
|----------|-------------|
| `docker stop mijn-mongodb` | Stop de MongoDB container |
| `docker start mijn-mongodb` | Start de MongoDB container opnieuw |
| `docker logs mijn-mongodb` | Bekijk de logs van de container |
| `docker rm mijn-mongodb` | Verwijder de container (data blijft via volume) |
| `docker exec -it mijn-mongodb mongosh` | Open de MongoDB shell in de container |

### Mongo Express — Beheerstool

> <img width="600" alt="image" src="https://github.com/user-attachments/assets/4a097ca6-55be-4643-bfb4-9e012348ffcf" />

**Mongo Express** is een webgebaseerde beheerstool voor MongoDB. Na het opstarten is het bereikbaar via `http://localhost:8081`.

Via Mongo Express kan je:
- Databases en collecties aanmaken en bekijken
- Documenten toevoegen, bewerken en verwijderen
- Eenvoudige queries uitvoeren via de webinterface

---

## Beheer

### Back-ups maken

**Back-up aanmaken:**

```bash
# Maak een back-up van alle databases in de container
docker exec mijn-mongodb mongodump \
  --username admin \
  --password geheim \
  --out /backup

# Kopieer de back-up naar je lokale machine
docker cp mijn-mongodb:/backup ./backup
```

**Back-up terugzetten:**

```bash
# Kopieer de back-up terug naar de container
docker cp ./backup mijn-mongodb:/backup

# Zet de back-up terug
docker exec mijn-mongodb mongorestore \
  --username admin \
  --password geheim \
  /backup
```

### Docker Volumes voor persistente opslag

In de Docker Compose configuratie is een **volume** (`mongo_data`) gedefinieerd. Dit volume koppelt de datadirectory van MongoDB (`/data/db`) aan een persistent opslaglocatie op de host. Hierdoor blijft alle data bewaard, ook als de container gestopt of verwijderd wordt.

```bash
# Bekijk alle beschikbare volumes
docker volume ls

# Inspecteer een specifiek volume
docker volume inspect mongo_data
```

**Zonder volume:**
> ❌ Data gaat verloren wanneer de container verwijderd wordt.

**Met volume:**
> ✅ Data blijft bewaard, ook na het verwijderen en opnieuw aanmaken van de container.

### Schaalbaarheid

MongoDB ondersteunt twee schaalbaarheidsstrategieën:

| Strategie | Beschrijving |
|-----------|-------------|
| **Replica Set** | Meerdere kopieën van de database voor redundantie en hoge beschikbaarheid |
| **Sharding** | Verdelen van data over meerdere servers voor horizontale schaalbaarheid |

Voor productieomgevingen wordt altijd een **replica set** aanbevolen om dataverlies te voorkomen bij een serveruitval.