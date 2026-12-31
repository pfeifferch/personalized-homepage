# Custom Chrome New-Tab Startseite / Custom Chrome New-Tab Dashboard

![HTML5](https://img.shields.io/badge/HTML5-Single--File-orange?logo=html5)
![IndexedDB](https://img.shields.io/badge/Storage-IndexedDB-blue)
![License](https://img.shields.io/badge/License-MIT-green)

[🇩🇪 Deutsch](#-deutsch) | [🇬🇧 English](#-english)

---

## Disclaimer / Haftungsausschluss

> **Deutsch:** Dieses Projekt befindet sich noch in der aktiven Entwicklung und wird ohne jegliche Garantie oder Gewährleistung („wie besehen“) bereitgestellt. Es kann jederzeit zu Datenverlust kommen – unter anderem durch Umstellungen von Datenbanken, Änderungen an Konfigurationen oder Anpassungen des Dienstes. Bitte erstelle daher regelmäßig eigene Backups (z. B. über den JSON-Export). Der Dienst, die Domain und/oder dieses Repository können jederzeit und ohne Vorankündigung geändert oder eingestellt werden. Da es sich um ein Projekt für private Zwecke handelt, besteht keinerlei Anspruch oder Recht auf Verfügbarkeit.
>
> **English:** This project is still under active development and is provided "as is", without any warranty or guarantee of any kind. Data loss may occur at any time—including due to database migrations, configuration changes, or service updates. Please create regular backups (e.g., via JSON export). The service, domain, and/or this repository may be modified or discontinued at any time without notice. As this is a project for private purposes, there is no right or entitlement to availability.

---

## 🇩🇪 Deutsch

Da Google Chrome ab Werk auf der Startseite („Neuer Tab“) leider stark limitiert ist (nur 8 anpinnbare Verknüpfungen), bietet dieses Tool eine schlanke, eigenständige Alternative als **einzelne HTML-Datei (`index.html`)**.

### ✨ Features
- **4×6-Lesezeichen-Raster (24+ Slots):** Genug Platz für alle wichtigen Webseiten – responsiv auf Desktop und Mobilgeräten.
- **Automatische Favicons:** Logos werden automatisch von den Webseiten gezogen; bei Bedarf kann auch eine eigene Icon-URL oder ein farbiges Buchstaben-Fallback genutzt werden.
- **Aufgeräumte Oberfläche:** Bearbeiten-Werkzeuge sowie Import/Export sind standardmäßig **ausgeblendet** (umschaltbar über das Zahnrad-Symbol oben rechts).
- **Anpassbare Begrüßung:** Frei definierbarer Begrüßungstext – wird er gelöscht, verschwindet er samt überflüssigem Abstand nach oben.
- **Leere Felder ausblendbar:** Option in den Einstellungen, um ungenutzte Slots im Normalmodus auszublenden und die Nachrichten ohne unnötiges Scrollen im Blick zu haben.
- **Drag & Drop + Pfeiltasten:** Lesezeichen lassen sich im Bearbeiten-Modus intuitiv umsortieren.
- **Integrierter Newsfeed (RSS):** Da Chrome den direkten Zugriff auf den internen „Chrome Discover“-Feed aus Sicherheitsgründen (Same-Origin-Policy / Sandbox) blockiert, ist ein anpassbarer RSS-Reader mit deutschen Presets (z. B. Tagesschau, Heise, Golem, Spiegel) integriert.
- **Hell- / Dunkelmodus:** Direkt in der Kopfzeile umschaltbar.

### 💾 Speicherung & Synchronisation (Wichtiger Hinweis)
Alle Lesezeichen und Einstellungen werden **ausschließlich lokal im Browser in der `IndexedDB`** gespeichert – es gibt keinen Cloud-Server, kein Tracking und keinen Account-Zwang.

> **Keine automatische Geräte-Synchronisation:**  
> Da die Daten rein lokal in deiner jeweiligen Browser-Instanz liegen, ist eine automatische Synchronisation zwischen verschiedenen Geräten (z. B. PC ↔ Smartphone) **technisch nicht möglich**.  
> Um deinen Stand zu übertragen, nutze einfach die **„Exportieren“- und „Importieren“-Funktion (JSON)** im Bearbeiten-Modus, um deine Lesezeichen „manuell zu synchronisieren“ oder ein Backup anzulegen.

### 🚀 Einrichtung
1. Lade die Datei `index.html` herunter.
2. Öffne sie direkt im Browser (oder lege sie auf einem lokalen/eigenen Webserver ab).
3. Optional: Nutze in Chrome eine Erweiterung wie *Custom New Tab URL*, um die Datei automatisch bei jedem neuen Tab zu öffnen.
4. Optional: Anstelle eines eigenen Webservers kannst du auch [http://homepage.pfeifferch.eu/](http://homepage.pfeifferch.eu/) nutzen. Lege jedoch regelmäßig Backups an – wenn der Dienst eingestellt wird, kommst du sonst an deine Sachen nicht mehr ran.

### 🤖 Co-Authored
> `git commit -m "feat: bypassed Chrome's 8-pin limitation"`  
> Dieses Projekt wurde im **Pair-Programming-Modus mit Gemini (LLM-Copilot)** aus dem Äther compiliert: Mensch liefert die Vision, Edge-Cases und UX-Anforderungen – KI spuckt sauberes Single-File-HTML, Tailwind-Utility-Klassen und asynchrone `IndexedDB`-Promises aus. Kein einziger `node_modules`-Ordner musste für diese Datei leiden.

---

## 🇬🇧 English

Since Google Chrome's default New Tab page is quite limited out of the box (only 8 pinned shortcuts), this tool provides a clean, self-contained alternative packed into a **single HTML file (`index.html`)**.

### ✨ Features
- **4×6 Bookmark Grid (24+ Slots):** Plenty of room for your daily drivers – fully responsive across desktop and mobile.
- **Automatic Favicons:** Icons are automatically fetched from each website's domain, with support for custom icon URLs and colored letter fallbacks.
- **Distraction-Free UI:** Editing tools and Import/Export controls are **hidden by default** (toggleable via the gear icon in the top-right corner).
- **Customizable Greeting:** Set a personal greeting message – leave it empty to hide it completely and tighten the top spacing.
- **Hide Empty Slots:** Option in the settings to collapse unused bookmark slots in view mode, bringing the news feed straight into view without unnecessary scrolling.
- **Drag & Drop + Arrow Controls:** Easily reorder your tiles in edit mode.
- **Built-in News Feed (RSS):** Because Chrome's sandbox / Same-Origin Policy prevents web pages from accessing the native "Chrome Discover" feed, a customizable RSS reader is included with quick presets.
- **Light / Dark Mode:** Toggleable right from the header bar.

### 💾 Storage & Synchronization (Important Note)
All bookmarks and preferences are stored **100% locally in your browser via `IndexedDB`** – no cloud servers, no tracking, no accounts required.

> **No Automatic Cross-Device Sync:**  
> Because everything lives strictly inside your local browser storage, automatic synchronization between devices (e.g., PC ↔ smartphone) is **not possible**.  
> To keep multiple devices in sync or create backups, simply use the **"Export" and "Import" (JSON)** feature inside edit mode to "manually sync" your setup.

### 🚀 Setup
1. Download the `index.html` file.
2. Open it directly in your browser (or host it locally / on your own server).
3. Optional: Use a Chrome extension like *Custom New Tab URL* to automatically load this file on every new tab.
4. Optional: Instead of your own web server, you can also use [http://homepage.pfeifferch.eu/](http://homepage.pfeifferch.eu/). Just back up your data before the day comes, or when this service shuts down, your links will be gone!

### 🤖 Co-Authored
> `git commit -m "feat: bypassed Chrome's 8-pin limitation"`  
> This project was **pair-programmed into existence with Gemini (LLM Copilot)**: human provided the vision, edge cases, and UX specs – AI streamed back clean single-file HTML, Tailwind utility classes, and async `IndexedDB` promises. Zero `node_modules` folders were harmed in the making of this app.
