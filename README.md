# ForgeBase

**ForgeBase** ist eine selbstgehostete Verwaltungsplattform für 3D-Druck, Werkstatt, Geräte, Material- & Lagerbestände, Modelldatenbank, Wartungspläne sowie Aufträge & Kalkulation.

Dieses Repository stellt die fertige **Docker-Compose-Konfiguration** samt `.env`-Vorlage bereit. Das fertige Container-Image wird über die GitHub Container Registry bereitgestellt:

```text
ghcr.io/redimmortal895/forgebase:latest
```

---

## Voraussetzungen

- **Docker** (inkl. Docker Compose v2, `docker compose`)
- Architektur: **`linux/amd64`**
- Empfohlen: mindestens 1–2 GB freier RAM und ausreichend Speicherplatz für Uploads & 3D-Modelle

---

## Schnellstart

### 1. Dateien herunterladen

Repository klonen (oder `docker-compose.yml` und `.env.example` in einen eigenen Ordner herunterladen):

```bash
git clone https://github.com/redimmortal895/ForgeBase-public.git forgebase
cd forgebase
```

### 2. `.env`-Datei erstellen & anpassen

Kopiere die Vorlage `.env.example` nach `.env`:

```bash
cp .env.example .env
```

Öffne die `.env` anschließend in einem Editor (z. B. `nano .env`) und passe mindestens folgende drei Werte an:

1. **`POSTGRES_PASSWORD`** – eigenes sicheres Datenbankpasswort
2. **`SECRET_KEY`** – langer, zufälliger Schlüssel für Login-Tokens
3. **`HTTPS_HOSTS`** – lokale IP-Adresse und/oder Hostname deines Servers (z. B. `192.168.1.50,forgebase.local,localhost`)

*(Alle Details zu jeder Variable findest du unten in der [`.env`-Anleitung](#env-anleitung).)*

### 3. ForgeBase starten

```bash
docker compose up -d
```

Danach ist ForgeBase im Browser erreichbar unter:

- **HTTP:** `http://<SERVER-IP>:89`
- **HTTPS:** `https://<SERVER-IP>:8443`

Status und Logs prüfen:

```bash
docker compose ps
docker compose logs -f forgebase
```

---

## `.env`-Anleitung

Die `.env`-Datei liegt im selben Ordner wie `docker-compose.yml` und wird von Docker Compose automatisch eingelesen.

| Variable | Pflicht | Standardwert | Beschreibung |
| :--- | :---: | :--- | :--- |
| `POSTGRES_PASSWORD` | **Ja** | *(Platzhalter)* | Passwort für die PostgreSQL-Datenbank. **Hinweis:** Am besten Buchstaben & Zahlen verwenden und URL-Sonderzeichen (`@`, `:`, `/`, `#`, `?`, `%`) vermeiden, da es direkt in `DATABASE_URL` eingebunden wird. |
| `POSTGRES_DB` | Nein | `forgebase` | Name der PostgreSQL-Datenbank. |
| `SECRET_KEY` | **Ja** | *(Platzhalter)* | Geheimer Schlüssel zum Signieren der Login-Sitzungen (JWT). Mindestens 32 zufällige Zeichen verwenden und **nach Inbetriebnahme nicht unnötig ändern** (sonst werden aktive Logins ungültig). |
| `ALGORITHM` | Nein | `HS256` | Signatur-Algorithmus für Login-Tokens (Standard beibehalten). |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Nein | `10080` | Dauer, wie lange ein Login gültig bleibt (in Minuten; `10080` = 7 Tage). |
| `FRONTEND_PORT` | Nein | `89` | Externer HTTP-Port für die Weboberfläche. |
| `FRONTEND_HTTPS_PORT` | Nein | `8443` | Externer HTTPS-Port für die Weboberfläche. |
| `HTTPS_HOSTS` | Empfohlen | `localhost,forgebase.local` | Kommagetrennte Liste aller IP-Adressen und Hostnamen, über die du ForgeBase im Netzwerk aufrufst (z. B. `192.168.1.50,forgebase.local,localhost`). Daraus erzeugt ForgeBase automatisch passende lokale HTTPS-Zertifikate. |
| `TZ` | Nein | `Europe/Berlin` | Zeitzone für Zeitstempel, Wartungspläne, Zeiterfassung und automatische Backups. |
| `FORGEBASE_EXTERNAL_STORAGE` | Optional | *(Docker-Volume)* | Nur nötig, wenn du einen Host-Ordner (z. B. `/mnt/usb-daten` oder einen NAS-Mount auf dem Server) direkt unter `/app/external` im Container einhängen möchtest. Für SMB/WebDAV direkt aus den ForgeBase-Einstellungen ist kein Eintrag nötig. |
| `COMPOSE_PROJECT_NAME` | Optional | *(Ordnername)* | Nützlich, wenn mehrere getrennte ForgeBase-Instanzen (z. B. Produktiv + Test) auf demselben Server laufen sollen. |

### Sicheren `SECRET_KEY` erzeugen

- **Linux / macOS:**
  ```bash
  openssl rand -hex 32
  ```
- **Windows (PowerShell):**
  ```powershell
  -join ((1..32) | ForEach-Object { '{0:x2}' -f (Get-Random -Max 256) })
  ```

### Beispiel für eine fertige `.env`

```env
FRONTEND_PORT=89
FRONTEND_HTTPS_PORT=8443
HTTPS_HOSTS=192.168.1.50,forgebase.local,localhost

POSTGRES_DB=forgebase
POSTGRES_PASSWORD=MeinSicheresDbPasswort2026

SECRET_KEY=hier_deinen_64_zeichen_hex_schluessel_eintragen
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=10080

TZ=Europe/Berlin
```

> **Wichtig:** Wenn du `POSTGRES_PASSWORD` nachträglich änderst, nachdem die Datenbank bereits einmal initialisiert wurde, übernimmt PostgreSQL das neue Passwort im bestehenden Volume `forgebase_db_data` nicht automatisch. Setze das Passwort daher idealerweise direkt **vor dem ersten Start**.

---

## Lokales HTTPS (für Smartphone, Kamera-Scanner & Web NFC)

Für Funktionen wie Barcode-/QR-Scanner oder Web NFC am Smartphone verlangen moderne Browser eine HTTPS-Verbindung.

- ForgeBase erstellt beim ersten Start automatisch eine **lokale Root-CA** und ein passendes Server-Zertifikat für alle in `HTTPS_HOSTS` eingetragenen IPs/Hostnamen (persistent gespeichert im Volume `forgebase_certs`).
- Das **öffentliche** CA-Zertifikat lässt sich direkt über den Browser herunterladen und am Gerät installieren:
  - **Android / Windows / Linux:** `http://<SERVER-IP>:89/forgebase-ca.crt`
  - **iOS / iPadOS:** `http://<SERVER-IP>:89/forgebase-ca.cer`
- Alternativ kannst du eigene Zertifikate (`fullchain.pem` und `privkey.pem`) als Volume nach `/etc/nginx/custom-certs:ro` einbinden (siehe Kommentar in `docker-compose.yml`) oder ForgeBase hinter einem eigenen Reverse Proxy (Nginx Proxy Manager, Caddy, Traefik, Tailscale) betreiben.

---

## Persistente Daten & Backups

Alle wichtigen Daten liegen in benannten Docker-Volumes und bleiben bei Container-Updates vollständig erhalten:

| Volume | Container-Pfad | Inhalt |
| :--- | :--- | :--- |
| `forgebase_db_data` | `/var/lib/postgresql/data` | PostgreSQL-Datenbank |
| `forgebase_uploads` | `/app/uploads` | Hochgeladene Bilder, 3D-Modelle, Dokumente & Backups |
| `forgebase_data` | `/app/data` | Optionale Anwendungsdaten |
| `forgebase_certs` | `/etc/nginx/certs` | Lokale Root-CA & HTTPS-Zertifikate |
| `forgebase_external` | `/app/external` | Optionaler externer Speicher / Host-Mount |

---

## Updates einspielen

Um auf die neueste Version von ForgeBase zu aktualisieren:

```bash
docker compose pull
docker compose up -d
```

Datenbank-Migrationen werden beim Start automatisch ausgeführt.

---

## Nutzung mit Portainer

1. In Portainer unter **Stacks → Add stack** den Inhalt der `docker-compose.yml` einfügen.
2. Im Abschnitt **Environment variables** die gewünschten Variablen aus `.env.example` eintragen (oder `.env` per *Load variables from .env file* hochladen).
3. Auf **Deploy the stack** klicken.