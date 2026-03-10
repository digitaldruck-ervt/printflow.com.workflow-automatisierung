# PrintFlow · digitaldruck-er

Ein einfaches, browserbasiertes Auftragsmanagement-System für digitaldruck-er.de — keine Installation, kein Server, kein Build-Prozess nötig.

![PrintFlow Screenshot](https://img.shields.io/badge/PrintFlow-CRM-D4006A?style=flat-square)
![HTML](https://img.shields.io/badge/Tech-HTML%20%2F%20CSS%20%2F%20JS-informational?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-222?style=flat-square&logo=github)

---

## 🚀 Live-Demo

Nach dem Einrichten von GitHub Pages ist die App direkt unter folgender URL erreichbar:

```
https://<dein-username>.github.io/digitaldruck-er/
```

---

## 📦 Funktionen

- **Auftragsübersicht** – Tabelle mit Suche, Filter nach Material & Status, Sortierung aller Spalten
- **Neuer Auftrag** – Formular mit Kunde, Format, Datum, Material, Status, Druckdaten, Konfektion, Notizen, Auftragsnummer, Dateipfad
- **Bearbeiten & Löschen** – direkt aus Tabelle oder Detailansicht
- **Status-Workflow** – Undefiniert → In Planung → Im Druck → Konfektion → Versand → Abgeschlossen
- **Archiv** – abgeschlossene Aufträge werden automatisch archiviert, können wiederhergestellt werden
- **Kalender** – Monatskalender mit allen NRW-Feiertagen, Liefer- und Startdaten der Aufträge
- **NRW-Feiertage** – werden automatisch für jedes Jahr berechnet (inkl. beweglicher Feiertage)

---

## 🗂️ Projektstruktur

```
digitaldruck-er/
├── index.html       # Komplette App (HTML + CSS + JS in einer Datei)
└── README.md        # Diese Datei
```

Die gesamte Anwendung befindet sich in einer einzigen `index.html` — kein Framework, keine Abhängigkeiten, keine Build-Tools.

---

## 🌐 Deployment auf GitHub Pages

### 1. Repository erstellen

Gehe auf [github.com](https://github.com) → **New repository**

- Name: `digitaldruck-er`
- Sichtbarkeit: Public (für kostenloses GitHub Pages) oder Private (mit GitHub Pro)
- **Kein** README beim Erstellen anhaken

### 2. Dateien hochladen

**Option A – per Browser (einfachste Methode):**

1. Öffne dein neues Repository
2. Klicke auf **„Add file"** → **„Upload files"**
3. Lade `index.html` und `README.md` hoch
4. Klicke auf **„Commit changes"**

**Option B – per Git (Kommandozeile):**

```bash
git clone https://github.com/<dein-username>/digitaldruck-er.git
cd digitaldruck-er
# Kopiere index.html und README.md in diesen Ordner
git add .
git commit -m "Initial commit: PrintFlow CRM"
git push origin main
```

### 3. GitHub Pages aktivieren

1. Gehe im Repository zu **Settings** → **Pages**
2. Unter **Source**: Branch `main`, Ordner `/ (root)`
3. Klicke **Save**
4. Nach 1–2 Minuten ist die App unter `https://<dein-username>.github.io/digitaldruck-er/` erreichbar

---

## 💻 Lokal öffnen

Die App funktioniert auch komplett offline — einfach `index.html` im Browser öffnen:

```bash
# Einfach doppelklicken auf index.html
# oder:
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

---

## 🎨 Materialien & Farben

| Material | Farbe |
|---|---|
| Dekotex Subil | 🟡 Gelb |
| Backlit Subil | 🩷 Pink |
| Blockout Subil | 🔵 Blau |
| Alle anderen | ⚪ Grau |

## 📋 Status-Übersicht

| Status | Farbe |
|---|---|
| Undefiniert | 🟠 Orange |
| In Planung | ⚪ Grau |
| Im Druck | 🔴 Rot |
| Konfektion | 🟢 Grün |
| Versand | 🟩 Hellgrün |
| Abgeschlossen | → Archiv |

---

## 🗓️ NRW-Feiertage (automatisch berechnet)

- Neujahr · Heilige Drei Könige · Karfreitag · Ostersonntag · Ostermontag
- Tag der Arbeit · Christi Himmelfahrt · Pfingstsonntag · Pfingstmontag · Fronleichnam
- Tag der Deutschen Einheit · Allerheiligen · 1. & 2. Weihnachtstag

---

## ⚠️ Hinweis zu Daten

Die App speichert Daten **nur im Arbeitsspeicher des Browsers** (kein LocalStorage, keine Datenbank). Beim Neuladen der Seite werden die Beispieldaten wiederhergestellt. Für persistente Datenspeicherung wäre eine Backend-Anbindung notwendig.

---

*PrintFlow · digitaldruck-er.de*
