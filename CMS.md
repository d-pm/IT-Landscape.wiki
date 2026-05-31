# CMS

## Inleiding tot CMS

### Wat is WordPress?

**WordPress** is het meest gebruikte Content Management Systeem (CMS) ter wereld. Het laat toe om websites te bouwen en te beheren zonder technische kennis van webontwikkeling. Meer dan **40% van alle websites** op het internet draait op WordPress.

WordPress bestaat in twee varianten:
- **WordPress.com** — gehoste versie, geen installatie nodig
- **WordPress.org** — zelf te hosten, volledige controle over de website

Voor deze opdracht gebruiken we de zelf-gehoste versie via Docker.

### Waarom WordPress?

WordPress werd gekozen omdat het de grootste community heeft, de meeste documentatie beschikbaar is, en het eenvoudig op te zetten is via Docker. Bovendien biedt het een uitgebreid systeem van **thema's** en **plugins** waarmee je een professionele website kan bouwen zonder zelf code te schrijven.

### Belangrijkste concepten

| Concept | Beschrijving |
|---------|-------------|
| **Posts** | Blogberichten, gesorteerd op datum |
| **Pages** | Statische pagina's zoals een CV of contactpagina |
| **Themes** | De visuele stijl van de website |
| **Plugins** | Uitbreidingen die extra functionaliteit toevoegen |
| **Widgets** | Kleine blokken inhoud in de zijbalk of footer |
| **Gutenberg editor** | De blokgebaseerde editor van WordPress |

### Bekende websites op WordPress

- TechCrunch
- The New Yorker
- Sony Music
- BBC America

### Achterliggende technologie

WordPress is geschreven in **PHP** en gebruikt een **MySQL** database voor de opslag van alle inhoud.

---

## Opstart via Docker

WordPress vereist twee containers: één voor WordPress zelf en één voor de MySQL database.

### docker-compose.yaml

```yaml
version: '3.8'

services:
  wordpress:
    image: wordpress:latest
    container_name: wordpress
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress_data:/var/www/html
    depends_on:
      - db

  db:
    image: mysql:8.0
    container_name: wordpress-db
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
      MYSQL_ROOT_PASSWORD: rootpassword
    volumes:
      - db_data:/var/lib/mysql

volumes:
  wordpress_data:
  db_data:
```

### Opstarten

Voer het volgende commando uit in de map waar je `docker-compose.yaml` staat:

```bash
docker compose up -d
```

> <img width="1099" height="329" alt="image" src="https://github.com/user-attachments/assets/3cafb3cc-2230-440a-b9e7-0e35fb855c76" />


WordPress is daarna bereikbaar via **http://localhost:8080**

### Installatie voltooien

1. Ga naar `http://localhost:8080` in je browser
2. Kies je taal
3. Vul de sitename, gebruikersnaam en wachtwoord in
4. Klik op **WordPress installeren**
5. Log in via `http://localhost:8080/wp-admin`

> <img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/c400d3f1-230d-4929-9a01-facc47d9ade5" />

### Hulpbronnen

- [Officiële WordPress Docker documentatie](https://hub.docker.com/_/wordpress)
- [WordPress beginnersgids](https://wordpress.org/documentation/)

---

## CV-pagina

### Custom thema

Om de CV-pagina er professioneler te laten uitzien werd een custom thema geïnstalleerd.

**Stappen:**
1. Ga naar **Weergave > Thema's** in het dashboard
2. Klik op **Nieuw thema toevoegen**
3. Zoek naar een thema (bv. **Astra** of **Kadence**)
4. Klik op **Installeren** en daarna **Activeren**

> <img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/40352f43-9d79-4ab7-a524-9f96248b8a27" />

> <img width="600" alt="image" src="https://github.com/user-attachments/assets/710769a3-ec08-435d-b615-408e6ef90230" />

### Stappen

**Stap 1 — Nieuwe pagina aanmaken**

Ga in het WordPress dashboard naar **Pagina's > Nieuwe pagina toevoegen**.

**Stap 2 — Pagina opbouwen**

De pagina werd opgebouwd met de volgende inhoud:

---

#### David Pereira Monteiro
**Mechelen** | davidpmonteiro@outlook.com | +32 490 10 68 42

**Profiel**

Als 20-jarige ben ik vastbesloten om uitdagende nieuwe ervaringen op te doen en mijn kennis en vaardigheden te verbreden om toekomstige kansen te vergroten. Met vloeiend Nederlands, Portugees en Engels en een passie voor IT en economie, ben ik flexibel en open om in verschillende rollen te werken.

**Opleiding**

- Graduaat Programmeren *(lopende studie, September 2025 – Heden)*
  - Focus op softwareontwikkeling en IT-beheer
  - Doel is om in bachelor toegepaste informatica af te studeren
- 6 Boekhouden Informatica — Sint-Ursula-Instituut, Mechelen

**Vaardigheden**

Talen:
- Nederlands — C2
- Portugees — C2
- Engels — B2
- Frans — A2

Overige:
- Sterk in organiseren van taken en verantwoordelijkheden
- Analytisch denken en problemen oplossen
- Stressbestendig in moeilijke situaties
- Ervaring met het ontwikkelen van websites en werken met databases
- Kennis van UML voor het modelleren van softwaretoepassingen

**Werkervaring**

- **Junior IT Support** — Fortes BVBA 
  - Ondersteunen bij IT-taken zoals het opzetten van een netwerk en basis softwarebeheer
  - Geautomatiseerde oplossingen ontwikkeld voor bedrijfsprocessen met webapplicaties
- **Magazijnier** — Greenyard 
  - Efficiënt beheren van het magazijn en verwerken van bestellingen


**Extra ervaring**

- **Leiding** — Chiro Libertus Mechelen 
  - Organiseren van wekelijkse activiteiten voor groepen kinderen en jongeren
  - Fondsenwervende evenementen organiseren en logistieke planning coördineren

---

><img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/92abb5c1-c6b2-47d4-8375-c0de4e3f830d" />

**Stap 3 — Pagina publiceren**

Klik op **Publiceren** rechtsboven in de editor.

><img width="700" alt="image" src="https://github.com/user-attachments/assets/f55622b4-2133-47bf-ae95-3dccfb92e467" />


