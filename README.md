# ⚡ ForgeBase

**Selbstgehostete All-in-One-Plattform für 3D-Druck-Werkstätten, Maker & Kleingewerbe.**  
Verwalte Druckerflotte, Live-Monitoring, Kameras, Material- & Filamentlager, 3D-Modelldatenbank, Fertigungsplanung, Wartungen sowie Aufträge & Kalkulation zentral an einem Ort – direkt per Docker im eigenen Netzwerk.

![Sprache: Deutsch](https://img.shields.io/badge/Sprache-Nur%20Deutsch-blue?style=flat-square)
![Deployment: Docker / GHCR](https://img.shields.io/badge/Docker-GHCR-2496ED?style=flat-square&logo=docker&logoColor=white)
![Status: Aktive Entwicklung](https://img.shields.io/badge/Status-Aktive%20Entwicklung%20(dev)-f59e0b?style=flat-square)
![Design: Light & Dark Mode](https://img.shields.io/badge/UI-Light%20%26%20Dark%20Mode-334155?style=flat-square)

> [!NOTE]
> **Sprachhinweis:** ForgeBase ist aktuell **ausschließlich auf Deutsch** verfügbar (Weboberfläche, Kalkulation, PDF-Dokumente und Anleitungen).  
> Das Projekt befindet sich zudem in aktiver Weiterentwicklung – aktuelle Stände erscheinen laufend als `dev`-Releases über GitHub Container Registry (`ghcr.io/redimmortal895/forgebase:latest`).

---

## Inhaltsverzeichnis

- [Überblick & Kernidee](#überblick--kernidee)
- [Hauptfunktionen im Detail](#hauptfunktionen-im-detail)
  - [1. Geräteverwaltung, Live-Monitoring & Flotten-Auslastung](#1-geräteverwaltung-live-monitoring--flotten-auslastung)
  - [2. Material- & Filamentlager mit QR-/Barcode-Scanner](#2-material---filamentlager-mit-qr-barcode-scanner)
  - [3. Fertigungsplanung & Druck-Timeline](#3-fertigungsplanung--druck-timeline-plugin-aufträge--fertigung)
  - [4. Modellplattform / 3D-Modelldatenbank](#4-modellplattform--3d-modelldatenbank-plugin-modelldatenbank)
  - [5. Kalkulation, Gemeinkosten, Amortisation & Aufträge](#5-kalkulation-gemeinkosten-amortisation--aufträge)
  - [6. Dashboard 2.0, Home Assistant (Steckdosen-Kopplung) & Plugins](#6-dashboard-20-home-assistant-steckdosen-kopplung--plugins)
- [Verfügbare Plugins & Module (`PLUGINS.md`)](./PLUGINS.md)
- [Unterstützte Drucker & Integrationen](#unterstützte-drucker--integrationen)
- [Schnellstart mit Docker Compose](#schnellstart-mit-docker-compose)
- [Update](#update)

---

## Überblick & Kernidee

Wer mehr als einen 3D-Drucker betreibt, kennt das Problem: Druckerstatus in verschiedenen Weboberflächen, Filamentbestände in Tabellen, 3D-Dateien verstreut auf dem NAS und Preiskalkulationen aus dem Bauch heraus.

**ForgeBase** bündelt den gesamten Werkstatt-Workflow in einer modernen, selbstgehosteten Webanwendung – mit vollem **Light- & Dark-Mode** sowie responsiver Bedienung für **Desktop, Tablet und Smartphone**.

> [!TIP]
> **Modular durch Plugins:** Viele Bereiche (z. B. *Dashboard*, *Modelldatenbank*, *Wartung & Reparaturen*, *Aufträge & Fertigung*, *Home Assistant* oder *OrcaSlicer*) lassen sich jederzeit unter **Konfiguration → Plugins** nach Bedarf ein- und ausschalten – ohne Datenverlust.  
> 👉 **[Alle verfügbaren Plugins & Module im Überblick (`PLUGINS.md`)](./PLUGINS.md)**

---

## Hauptfunktionen im Detail

### 1. Geräteverwaltung, Live-Monitoring & Flotten-Auslastung

Alle 3D-Drucker (und optional weitere Werkstattgeräte) werden zentral mit Status, Betriebsstunden, Erfolgs-/Fehlerrate, Auslastung nach Kalenderwoche sowie Wartungsintervallen erfasst.

![Geräte-Übersicht und Flotten-Auslastung](docs/screenshots/uebersicht-geraete.png)

* **Flotten-Übersicht & Überwachungsmonitor:** Live-Status, Temperaturen (Düse, Bett, Bauraum), Fortschritt, Restzeit, AMS-/Materialstation-Slots sowie integrierte **Live-Kamerastreams** direkt im Browser.
* **Detaillierte Geräte-Stammdaten:** Werkzeugköpfe, Filamentdurchmesser (`1,75 mm` / `2,85 mm`), Hauptslicer, Bauraum- & Hardware-Ausstattung (Einhausung, Bauraumheizung, AMS/Multimaterial-Station, Filament-Trockner, gehärtete Düse, Luftfilter) sowie Temperatur-Limits.
* **Wartungspläne & Logbuch** *(optionales Plugin [Wartung & Reparaturen](./PLUGINS.md#optionale-funktions-module))*: Wartungsintervalle nach Betriebsstunden, Reparatur- & Wartungshistorie inkl. Ersatzteil- und Kosten-Dokumentation.

![Geräte-Details und Hardware-Ausstattung](docs/screenshots/geraet-hardware-details.png)

---

### 2. Material- & Filamentlager mit QR-/Barcode-Scanner

Behalte den Überblick über alle Filamente, Harze und Verbrauchsmaterialien – runter bis auf jede einzelne angebrochene Rolle.

![Materialliste und Filamentlager](docs/screenshots/materialliste.png)

* **Rollen- & Bestandsverwaltung:** Mehrere Rollen pro Material, prozentuale Restmengen-Anzeige, Verbrauchserfassung & Abwiegen sowie konfigurierbare Mindestbestands-Warnungen.
* **Technische Daten & Kosten:** Druck- & Betttemperaturen, Durchmesser, Lagerort, Durchschnittspreis pro Rolle und exakter Grammpreis (`€/g`) direkt für die Kalkulation.
* **QR-/Barcode-Workflow:** Etiketten direkt in ForgeBase erzeugen und per Smartphone-Kamera (inkl. lokalem HTTPS) scannen, um Rollen sekundenschnell zu finden oder Verbrauch zu buchen.

---

### 3. Fertigungsplanung & Druck-Timeline *(Plugin: Aufträge & Fertigung)*

Plane Druckaufträge und Fertigungsplatten übersichtlich über deine gesamte Druckerflotte *(über das Modul [Aufträge & Fertigung](./PLUGINS.md#kernmodule) aktivierbar – im Modus „Unternehmen“ standardmäßig an)*.

![Fertigungsplanung und Geräte-Timeline](docs/screenshots/fertigung-timeline.jpg)

* **Visuelle Geräte-Zeitleiste:** Umschaltbar zwischen **24 Std.**, **3 Tage** und **7 Tage** mit aktueller Zeitlinie und Auslastungsanzeige.
* **Drag & Drop & Auto-Planung:** Ungeplante Jobs direkt aus der Warteschlange auf freie Drucker ziehen oder automatisch verteilen lassen.
* **Durchgängiger Produktionsfluss:** Live-Fortschritt, Zuordnung zu Aufträgen und strukturierte **Teilemeldung** (Gutteile / Ausschuss) vor dem Übergang in den Versand.

---

### 4. Modellplattform / 3D-Modelldatenbank *(Plugin: Modelldatenbank)*

Organisiere deine `.stl`-, `.3mf`-, `.obj`- und Projektdateien wie auf einer eigenen, privaten Printables-/MakerWorld-Plattform – direkt auf deinem lokalen Speicher, **SMB/NAS** oder **WebDAV** *(aktivierbar unter Konfiguration → Plugins → [Modelldatenbank](./PLUGINS.md#optionale-funktions-module))*.

![Modellplattform und 3D-Modelldatenbank](docs/screenshots/modellplattform.jpg)

* **Saubere Trennung & 2-Ebenen-Kategorien:** Rohdateien (`raw/`), Slicer-Projekte (`projects/`), Bilder (`images/`) und Dokumente (`docs/`) pro Modellpaket, sortierbar in eigenen Haupt- & Unterkategorien.
* **Suche, Tags, Lizenzen & URL-Import:** Filter nach Namen, `#Tags`, Autor, Quelle, Druckart (Einfarbig / Mehrfarbig / Mehrteilig) und Lizenzstatus (Privat vs. Kommerziell); Metadaten lassen sich z. B. per Link importieren.
* **3D-Vorschau & `.3mf`-Werkzeuge:** Integrierte Browser-3D-Vorschau, Cover-Auswahl aus eingebetteten `.3mf`-Vorschauen, Auslesen von Slicer-Projektdaten (Drucker, Profil, Wände, Infill, Stützen, Fuzzy Skin) sowie ein **`.3mf`-Bereiniger** (entfernt Druckermodell-/Slicer-Daten aus Rohdateien).
* **Zukunftssicher ohne Lock-in:** Jedes Modell speichert seine Infos zusätzlich direkt als `model.json` & `INFO.md` (plus Offline-HTML-Übersicht) im Ordner – deine Sammlung bleibt auch ohne ForgeBase jederzeit lesbar.

---

### 5. Kalkulation, Gemeinkosten, Amortisation & Aufträge

Kalkuliere realistische Selbstkosten und Angebotspreise statt Pi-mal-Daumen – inkl. Strom, Verschleiß, Gemeinkosten und Maschinen-Amortisation.

![Kalkulation Basis und Energie](docs/screenshots/kalkulation-basis-energie.png)

* **Zentrale Kalkulationsbasis:** Globaler Strompreis (`€/kWh`), Standard-Gewinnaufschlag, Ausschuss-/Fehlerrisiko, Verschleißsätze, Maschinen-Preisklassen, Pauschalen sowie Stundensätze & Vorlagen (inkl. § 19 UStG / Mehrwertsteuer-Einstellungen).
* **Gemeinkosten & Software-Abos:** Fixkosten (Miete, Heizung, Versicherung, Bankgebühren, Drucker, Software-Lizenzen mit monatlicher/jährlicher/einmaliger Umlage) automatisch auf geplante Flottenstunden umlegen.
* **Geräte-Kalkulationsrechner & Flotten-Amortisation:** Live-Berechnung der Selbstkosten (Break-even), Übernahme von Wartung + anteiligen Gemeinkosten in die Amortisationsrechnung und Gesamt-Übersicht über den Tilgungsfortschritt aller Maschinen.
* **Auftragsverwaltung & Zeiterfassung:** Angebote & Aufträge mit Positionskalkulation, PDF-Export, Live-Arbeitszeiterfassung direkt am Auftrag sowie Status-Tracking bis zum Versand.

---

### 6. Dashboard 2.0, Home Assistant (Steckdosen-Kopplung) & Plugins

* **Frei konfigurierbares Dashboard 2.0** *(Plugin: [Dashboard](./PLUGINS.md#optionale-funktions-module))*: Frei positionierbare & skalierbare Kacheln, 8 Live-Widgets (Geräte-Multi-Status, Live-Druckstatus, Warteschlange, Deadlines, Nachbestell-Warnung, Wartungen, Werkstatt-Notiz/Checkliste, Schnellaktionen), eigene Kacheln und Bereichs-Rahmen mit Überschrift.
* **Home Assistant & gekoppelte Schaltsteckdosen** *(Plugin: [Home Assistant](./PLUGINS.md#-home-assistant-home_assistant))*:
  * Schalte **Smart-Steckdosen** für Hauptdrucker, AMS/Materialstation, Trockner oder Licht direkt aus ForgeBase.
  * **Steckdosen untereinander koppeln:** Verknüpfe z. B. die Drucker-Steckdose mit der AMS- oder Trockner-Steckdose (*Master → Folge* oder *bidirektional*, zyklusfrei gegen Schalt-Schleifen gesichert), sodass zusammengehörige Geräte gemeinsam schalten.
  * **Druckjob-Schutz & Live-Verbrauch:** Schützt laufende Drucke vor versehentlichem Abschalten (Bestätigungsdialog mit genauer Liste aller betroffenen Steckdosen) und bindet Leistungs- (`W`) sowie Energie-Sensoren (`kWh`) direkt ein.
* **Weitere Module & Integrationen:** z. B. **OrcaSlicer-Plugin**, **3D-Geometrie-Analyse** und **Wartung & Reparaturen** – 👉 **[komplette Übersicht in `PLUGINS.md`](./PLUGINS.md)**.
* **Benutzerverwaltung, Backups & Updates:** Rollenbasiertes Rechtesystem, automatische PostgreSQL-Backups und integrierte Software-Update-Prüfung gegen die öffentlichen Releases.
* **Desktop, Tablet & Smartphone:** Touch-optimiertes Tablet-Layout und fokussierter Werkstatt-Modus für Smartphones – inkl. automatisch erzeugter lokaler HTTPS-Zertifikate für Kamera-Scanner & Web-NFC.

---

## Unterstützte Drucker & Integrationen

| Integration / System | Unterstützte Funktionen (Auswahl) |
| :--- | :--- |
| **Bambu Lab (LAN / MQTTS)** | Single-, Dual-/Vortek- & Multi-Tool-Modelle (u. a. X1C, X1E, P2S, H2S, H2D, H2C), Live-Telemetrie, AMS / AMS 2 Pro / AMS HT, FTPS-Druckstart, RTSPS-Kamera-Proxy (Port 322) |
| **Klipper / Moonraker** | Live-Status, Temperaturen, Drucksteuerung, Job-Thumbnails & Kamera-Stream (u. a. Snapmaker U1, Voron, RatRig) |
| **OctoPrint & PrusaLink** | Live-Telemetrie, Druckstatus, Fortschritt & Job-Vorschauen |
| **Ultimaker** | Live-Status, Dual-Extruder, Material Station & Druckfortschritt |
| **FlashForge** | HTTP- & TCP-Anbindung inkl. Live-Status, Thumbnails & Kamera-Stream |
| **Anycubic** | Lokaler LAN-Modus sowie Anbindung über Home Assistant (inkl. Kamera) |
| **Home Assistant** | Schaltsteckdosen (inkl. Kopplung & Druckschutz), Strom-/Leistungssensoren & Umgebungssensoren |
| **Speicherorte** | Lokaler Ordner / Docker-Volume, **SMB/CIFS (NAS)** und **WebDAV** |

---

## Schnellstart mit Docker Compose

Das fertige All-in-One-Image (Frontend + Backend + Nginx + FFmpeg) liegt öffentlich unter `ghcr.io/redimmortal895/forgebase:latest`.

```bash
git clone https://github.com/redimmortal895/ForgeBase-public.git forgebase
cd forgebase
cp .env.example .env
# Jetzt in der .env kurz Passwort, SECRET_KEY & Server-IP eintragen
docker compose up -d
```

Danach im Browser öffnen:
* **HTTP:** `http://<SERVER-IP>:89`
* **HTTPS (z. B. für Smartphone-Scanner):** `https://<SERVER-IP>:8443`

👉 **[Zur ausführlichen Installations- & `.env`-Anleitung](./INSTALLATION.md)** *(inkl. `.env`-Erklärung, Smartphone-HTTPS, Portainer, NAS-Mounts & Updates)*

---

## Update

```bash
docker compose pull && docker compose up -d
```
