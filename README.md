# 💪 Trainingsplan – 2x Gym pro Woche

Persönliche, statische HTML-Seite mit meinem Fitness-Trainingsplan: zwei Trainingstage pro Woche, aufgeteilt in **Beintraining** und **Oberkörper**, inklusive Warm-Up, Haupttraining und Cool-Down.

## Features

- 🦵 **Split 1: Beine** – Squats, Lunges, Deadlifts & Co.
- 💪 **Split 2: Oberkörper** – Push, Pull, Core
- 🔥 Warm-Up und 🏃 Cool-Down für jede Einheit
- 💾 **Gewichts-Tracking pro Übung** – wird im Browser via `localStorage` (Key: `training-weights`) gespeichert; nach Eingabe erscheint kurz ein „✓ gespeichert"
- 📋 Trainings-Tipps am Ende der Seite

## Aufbau

Das ganze Projekt lebt in einer einzigen Datei:

- `index.html` – Markup, Inline-CSS und Inline-JavaScript

Keine Build-Tools, keine Dependencies, kein Backend. Einfach die Datei im Browser öffnen.

## Lokale Nutzung

```bash
open index.html      # macOS
xdg-open index.html  # Linux
```

Die eingegebenen Gewichte werden ausschließlich lokal im Browser gespeichert – kein Server, kein Tracking.

## Deployment

Die Seite wird auf einem persönlichen Server unter `/var/www/html/training/` gehostet. Der SSH-Host-Alias `privat` ist in `~/.ssh/config` konfiguriert:

```bash
# Upload
scp index.html privat:/var/www/html/training/index.html

# Transfer verifizieren
ssh privat "md5sum /var/www/html/training/index.html"
md5 index.html
```

## Hinweis

Privater Trainingsplan – keine professionelle Trainings- oder Gesundheitsberatung. Vor neuen Belastungen im Zweifel ärztlich abklären lassen.
