# GenoEasy - Professioneller Genogramm-Editor

Genogramm-Editor für Therapeuten, Sozialarbeiter und Berater. Erstellen Sie Familienstammbäume nach McGoldrick & Gerson Standards mit intuitiver Bedienung.

## Features

- **Genogramm-Symbole** nach McGoldrick & Gerson (Mann, Frau, Verstorben, Index-Person)
- **Beziehungslinien** mit Qualitäten (eng, distanziert, Konflikt, abgebrochen)
- **Drag & Drop** Bearbeitung mit Undo/Redo (50 Schritte)
- **Auto-Layout** mit automatischer Generationen-Ausrichtung
- **Export** als PDF, PNG, SVG und Druckfunktion
- **Verschlüsselung** (AES-256-GCM) für sensible Daten
- **GEDCOM** Import/Export (5.5.1)
- **GenoTimeline** - Interaktive Zeitleiste für Lebensereignisse
- **Medizinische Daten** mit ICD-10, Kategorien und Segment-Färbung
- **Externe Entitäten** (Institutionen, Therapeuten) mit Beziehungslinien
- **Freihand-Zeichnung** und **Lasso-Tool**
- **Auto-Update** via Tauri Updater
- **Mehrsprachig** (DE/EN/FR/ES)

## Technologie-Stack

| Komponente | Technologie |
|------------|-------------|
| Framework | Tauri 2.x |
| Frontend | React 19 + TypeScript |
| Canvas | Konva / react-konva |
| Backend | Rust |
| Styling | CSS Custom Properties |

## Entwicklung

### Voraussetzungen

- Node.js 24+
- Rust 1.93+ (MSVC)
- VS Build Tools 2022

### App starten

```powershell
powershell.exe -ExecutionPolicy Bypass -File "start-dev.ps1"
```

### Build erstellen

```bash
npm run tauri build
```

### Tests ausführen

```bash
npm run test:run
```

## Lizenz

Proprietär - Copyright 2026 GenoEasy
