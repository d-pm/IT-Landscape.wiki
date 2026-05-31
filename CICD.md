# CI/CD

## Wat is CI/CD?

**CI/CD** staat voor **Continuous Integration** en **Continuous Delivery/Deployment**. Het is een reeks praktijken en tools die het softwareontwikkelingsproces automatiseren, van het schrijven van code tot het uitrollen naar productie.

### Continuous Integration (CI)

Bij Continuous Integration voegen ontwikkelaars regelmatig hun code samen in een gedeelde repository. Bij elke wijziging worden automatisch **builds** en **tests** uitgevoerd om te controleren of de nieuwe code geen problemen veroorzaakt. Zo worden fouten vroeg opgespoord.

### Continuous Delivery (CD)

Continuous Delivery gaat een stap verder: na succesvolle tests wordt de applicatie automatisch klaargezet voor uitrol. Een menselijke goedkeuring is nog vereist voor de effectieve uitrol.

### Continuous Deployment

Bij Continuous Deployment wordt de goedkeuringsstap overgeslagen en wordt elke succesvolle wijziging automatisch uitgerold naar productie.

### Voordelen van CI/CD

| Voordeel | Beschrijving |
|----------|-------------|
| Snellere foutopsporing | Bugs worden meteen na een wijziging ontdekt |
| Minder handmatig werk | Builds, tests en deploys verlopen automatisch |
| Consistente kwaliteit | Elke wijziging doorloopt dezelfde geautomatiseerde controles |
| Snellere doorlooptijd | Van code schrijven tot livegang gaat veel sneller |
| Meer vertrouwen | Ontwikkelaars kunnen vaker en met meer zekerheid code pushen |

---

## Deel 1: CI/CD Pipeline opzetten met GitHub Actions

> <img width="800" alt="image" src="https://github.com/user-attachments/assets/388140e7-7aea-4c11-8016-3f29979418ed" />

### Stap 1: Applicatie en Dockerfile klaarzetten

De applicatie die gebruikt wordt is gebaseerd op de voorbeeldapplicatie uit de Docker tutorial. De code staat in de GitHub repository.

**Dockerfile:**

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
```

Zorg ervoor dat deze bestanden in je GitHub repository staan.


### Stap 2: GitHub Action workflow aanmaken

Maak de volgende mappenstructuur aan in je repository:

```
.github/
  workflows/
    docker-publish.yml
```

Voeg de volgende inhoud toe aan `docker-publish.yml`:

```yaml
name: Docker Image CI

on:
  push:
    branches: [ "main" ]

jobs:
  build-and-push:
    runs-on: ubuntu-latest

    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v2
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push Docker image
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: ghcr.io/${{ github.repository }}:latest
```

><img width="800" alt="image" src="https://github.com/user-attachments/assets/9084d4b9-fac2-48b9-a5ce-2e69c4a74113" />

### Stap 3: Workflow controleren

1. Commit en push de bestanden naar de `main` branch
2. Ga naar het tabblad **Actions** in je GitHub repository
3. Controleer of de workflow succesvol uitgevoerd is (groene vinkje)
4. Ga naar **Packages** op je GitHub profiel om de gepubliceerde Docker image te zien

><img width="600" alt="image" src="https://github.com/user-attachments/assets/8bd1b855-b7ed-40bf-8961-99d5ef8c2b43" />

><img width="600" alt="image" src="https://github.com/user-attachments/assets/451f72d6-0b5d-4632-a792-b3e0639f9d77" />

><img width="600" alt="image" src="https://github.com/user-attachments/assets/0901238e-1ccf-486d-a8f0-c5ab98073b06" />


### Hoe de pipeline werkt

```
Code push naar main
       │
       ▼
GitHub Action getriggerd
       │
       ▼
Code uitgecheckt (checkout)
       │
       ▼
Inloggen op GitHub Container Registry
       │
       ▼
Docker image gebouwd
       │
       ▼
Image gepubliceerd naar GitHub Packages
```

Telkens wanneer een bestand aangepast wordt in de `main` branch, wordt de volledige pipeline automatisch opnieuw uitgevoerd en een nieuwe image gepubliceerd.

---

## Deel 2: Documentatie

### Referenties

- [GitHub Actions documentatie](https://docs.github.com/en/actions)
- [Docker images publiceren naar GitHub Packages](https://docs.github.com/en/actions/use-cases-and-examples/publishing-packages/publishing-docker-images#publishing-images-to-github-packages)
- [Docker get started tutorial](https://docs.docker.com/get-started/02_our_app/)