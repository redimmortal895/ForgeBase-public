# ForgeBase – Installations- & `.env`-Anleitung

Voraussetzung: **Docker** inkl. **Docker Compose** (`linux/amd64`).

---

## 1. Dateien herunterladen

```bash
git clone https://github.com/redimmortal895/ForgeBase-public.git forgebase
cd forgebase
```

*(Alternativ einfach oben auf **Code → Download ZIP** klicken und entpacken.)*

---

## 2. `.env`-Datei erstellen (nur 3 wichtige Werte)

Kopiere die Vorlage:

```bash
cp .env.example .env
```

Öffne `.env` und passe diese **3 Zeilen** an:

```env
POSTGRES_PASSWORD=DeinSicheresPasswort123
SECRET_KEY=HierEinenLangenZufaelligenTextEintragenMindestens32Zeichen
HTTPS_HOSTS=192.168.1.50,localhost
```

- **`POSTGRES_PASSWORD`**: Ein eigenes Passwort für die Datenbank *(am besten nur Buchstaben & Zahlen, keine Zeichen wie `@`, `:`, `/`, `#`, `?`)*.
- **`SECRET_KEY`**: Ein beliebiger langer, zufälliger Schlüssel (mind. 32 Zeichen) für die Login-Sitzungen.
  - Schnell erzeugen unter Linux/macOS: `openssl rand -hex 32`
  - Oder einfach selbst eine lange zufällige Buchstaben-/Zahlenfolge eintippen.
- **`HTTPS_HOSTS`**: Die lokale IP-Adresse deines Servers (damit das lokale HTTPS-Zertifikat auf Handy & PC passt).

Alle anderen Werte in der `.env` sind bereits sinnvoll vorbelegt und müssen nur bei Bedarf geändert werden:

| Variable | Standard | Wann ändern? |
| :--- | :--- | :--- |
| `FRONTEND_PORT` | `89` | Falls Port 89 schon belegt ist (HTTP) |
| `FRONTEND_HTTPS_PORT` | `8443` | Falls Port 8443 schon belegt ist (HTTPS) |
| `TZ` | `Europe/Berlin` | Andere Zeitzone |
| `FORGEBASE_EXTERNAL_STORAGE` | *(auskommentiert)* | Nur wenn ein Host-Ordner (z. B. USB-Stick `/mnt/usb`) unter `/app/external` eingebunden werden soll |

> **Tipp:** Das `POSTGRES_PASSWORD` vor dem allerersten Start setzen – danach speichert PostgreSQL es fest im Datenbank-Volume.

---

## 3. Starten

```bash
docker compose up -d
```

Fertig! ForgeBase läuft jetzt unter:
- **HTTP:** `http://<SERVER-IP>:89`
- **HTTPS:** `https://<SERVER-IP>:8443`

---

## Optional: Portainer

1. In Portainer unter **Stacks → Add stack** den Inhalt von `docker-compose.yml` einfügen.
2. Unter **Environment variables** mindestens `POSTGRES_PASSWORD`, `SECRET_KEY` und `HTTPS_HOSTS` eintragen (oder `.env` hochladen).
3. **Deploy the stack** klicken.

---

## Optional: Lokales HTTPS am Smartphone (Kamera-Scanner / NFC)

ForgeBase erstellt automatisch ein lokales Zertifikat. Um die Browser-Warnung loszuwerden, kannst du das öffentliche Zertifikat direkt im Browser laden und auf dem Handy installieren:

- **Android / Windows / Linux:** `http://<SERVER-IP>:89/forgebase-ca.crt`
- **iPhone / iPad:** `http://<SERVER-IP>:89/forgebase-ca.cer`

---

## Updates & Daten

Neue Version laden und neu starten – alle Daten, Uploads & Einstellungen bleiben in den Docker-Volumes erhalten:

```bash
docker compose pull
docker compose up -d
```