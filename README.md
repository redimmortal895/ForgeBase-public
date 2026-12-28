# ForgeBase

**ForgeBase** ist eine selbstgehostete Verwaltungsplattform für 3D-Druck, Geräte, Material & Lager, Modelldatenbank, Wartungen sowie Aufträge & Kalkulation.

Das fertige Docker-Image liegt unter `ghcr.io/redimmortal895/forgebase:latest`.

## Schnellstart

```bash
git clone https://github.com/redimmortal895/ForgeBase-public.git forgebase
cd forgebase
cp .env.example .env
# Jetzt in der .env kurz Passwort, SECRET_KEY & Server-IP eintragen
docker compose up -d
```

Danach im Browser öffnen: `http://<SERVER-IP>:89` (oder HTTPS über Port `8443`).

## Anleitung

👉 **[Zur Installations- & `.env`-Anleitung](./INSTALLATION.md)** *(inkl. `.env`-Erklärung, Smartphone-HTTPS, Portainer & Updates)*

## Update

```bash
docker compose pull && docker compose up -d
```