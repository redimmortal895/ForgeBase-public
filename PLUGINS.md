# 🧩 Verfügbare Plugins & Module in ForgeBase

ForgeBase ist bewusst **modular** aufgebaut: Du schaltest unter **Konfiguration → Plugins** nur die Bereiche und Integrationen ein, die du in deiner Werkstatt wirklich brauchst.  
Beim Deaktivieren eines Plugins gehen **keine gespeicherten Daten verloren** – die jeweiligen Ansichten und Menüs werden einfach sauber ausgeblendet.

> [!NOTE]
> **Betriebsmodus (Privat vs. Unternehmen):**  
> ForgeBase unterscheidet beim Start zwischen **Privat** und **Unternehmen**. Im Modus *Privat* ist das Modul **Aufträge & Fertigung** bewusst deaktiviert, damit die Oberfläche schlank bleibt.

---

## Kernmodule

| Plugin | Standard | Beschreibung |
| :--- | :--- | :--- |
| **3D-Druck** (`3d_printing`) | Immer aktiv | Kernbereich für 3D-Drucker (FDM, SLA / MSLA, SLS), Geräteverwaltung, Überwachungsmonitor, Materiallager und native Drucker-Schnittstellen (Bambu Lab, Klipper/Moonraker, OctoPrint, PrusaLink, Ultimaker, FlashForge, Anycubic). |
| **Aufträge & Fertigung** (`orders`) | Aktiv *(Modus Unternehmen)* | Kompletter Auftrags- und Fertigungs-Workflow: Angebote, Kalkulation, Maschinen-Preisklassen, Fertigungs-Timeline, Teilemeldung, Live-Arbeitszeiterfassung, PDF-Export und Archivierung. |

---

## Optionale Funktions-Module

Alle folgenden Module sind beim ersten Start **aus** und lassen sich jederzeit mit einem Klick unter **Konfiguration → Plugins** einschalten:

| Plugin | Was wird freigeschaltet? |
| :--- | :--- |
| **Dashboard** (`dashboard`) | Schaltet das frei positionierbare **Dashboard 2.0** in der Hauptnavigation frei – mit 8 Live-Widgets (Geräte-Status, Live-Druckstatus, Warteschlange, Deadlines, Nachbestell-Warnung, Wartungen, Werkstatt-Notiz/Checkliste, Schnellaktionen), eigenen Kacheln und Bereichs-Rahmen. |
| **Wartung & Reparaturen** (`maintenance`) | Aktiviert den Wartungsplan-Manager (nach Betriebsstunden), die Wartungsübersicht sowie Wartungs- und Reparatur-Logbücher (inkl. Ersatzteile & Kosten) an allen Geräten. |
| **Modelldatenbank** (`model_library`) | Aktiviert den Speicherort *„Objektdateien (STLs / 3MF)“* (Lokal, SMB/NAS, WebDAV) und blendet die **Modellplattform** in der Hauptnavigation ein – inkl. 2-Ebenen-Kategorien, Suche, Tags, Lizenzen, 3D-Vorschau, `.3mf`-Bereiniger und Offline-HTML-Katalog. |
| **3D-Geometrie-Analyse** (`stl_geometry_analysis`) | Analysiert `.stl`- und `.3mf`-Dateien auf Klick (Abmessungen `X × Y × Z`, Volumen, Oberfläche, Polygone, Mesh-Status & 3D-Vorschau). |
| **DEV / Test-Modus** (`dev_test_mode`) | Schaltet Testfunktionen frei (z. B. *„Druck simulieren“* in der Fertigung), um Abläufe schnell ohne echten Druckjob durchzuspielen. |

---

## Optionale Integrationen

Zu finden unter **Konfiguration → Plugins → Integrationen** (jeweils mit eigenem Einstellungs-Zahnrad):

### 🏠 Home Assistant (`home_assistant`)
Verbindet ForgeBase zentral mit deiner Home-Assistant-Instanz (URL & Long-Lived Access Token):
* **Schaltsteckdosen pro Gerät:** Hinterlege beliebig viele Schaltsteckdosen (z. B. Hauptdrucker, AMS/Materialstation, Filamenttrockner, Beleuchtung) und schalte sie direkt aus ForgeBase.
* **Steckdosen-Kopplung:** Kopple Steckdosen gezielt miteinander (z. B. *Master → Folge-Steckdose* oder *bidirektional*), sodass etwa der Drucker zusammen mit AMS oder Trockner ein- bzw. ausgeschaltet wird – technisch gegen Schalt-Schleifen abgesichert.
* **Automatischer Druckjob-Schutz:** Läuft gerade ein Druck, verhindert ForgeBase das versehentliche Abschalten der Drucker-Steckdose sowie gekoppelter AMS-/Materialstation-Steckdosen ohne expliziten Bestätigungsdialog (mit genauer Liste aller betroffenen Steckdosen).
* **Live-Sensoren:** Bindet Leistungs- (`W`), Energie- (`kWh`) und Umgebungssensoren direkt in Geräteansichten und Verbrauchssummen ein.
* **Anycubic Cloud (`hass-anycubic`):** Anbindung von Anycubic-Druckern inkl. Kamera über Home Assistant.

### 🖨️ OrcaSlicer Integration (`orca_slicer`)
Natives ForgeBase-Plugin für **OrcaSlicer (ab v2.5)**:
* Integriert FDM-Monitor, Aufträge und automatische G-Code-Zuordnung direkt als eigenen Tab in OrcaSlicer.
* Hochgeladene Druckdateien werden automatisch unter *„Fertigungsdaten“* am jeweiligen Auftrag verknüpft (inkl. G-Code-Header-Auswertung).

---

## Geplante Maschinenbereiche (in Vorbereitung)

Diese Bereiche sind im Plugin-System bereits angelegt, aktuell aber noch zum Einschalten gesperrt:
* **Laser-Cutter** (`laser_cutter`) – Dioden-, CO2- und Faserlasersysteme
* **Fräse / CNC** (`cnc`) – 3-Achs- und 5-Achs-CNC-Fräsen
* **Sonstige Peripherie** (`other_peripherals`) – Trocknungsstationen, Wash & Cure Systeme und weitere Werkstatt-Peripherie

---

← [Zurück zur Hauptübersicht (README.md)](./README.md)
