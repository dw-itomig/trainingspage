# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Persönliche, statische HTML-Seite mit dem Fitness-Trainingsplan des Nutzers (deutsche Sprache, "2x Gym pro Woche"). Kein Build-System, keine Dependencies, kein Backend. Die ganze Anwendung lebt in einer einzelnen Datei mit Inline-CSS und Inline-JavaScript.

- `index.html` — die produktiv genutzte Seite

## Deployment

Die Seite wird live unter `/var/www/html/training/` auf dem persönlichen Server gehostet. SSH-Host-Alias `privat` ist bereits in `~/.ssh/config` konfiguriert.

```bash
# Vom Server holen
scp -r privat:/var/www/html/training/. ./

# Nach dem Bearbeiten zurückspielen
scp index.html privat:/var/www/html/training/index.html
```

Nach dem Upload kurz mit `ssh privat "md5sum /var/www/html/training/index.html"` gegen `md5 index.html` lokal vergleichen, um den Transfer zu verifizieren.

## Architektur-Konventionen

**Gewichts-Persistenz (localStorage):**
- Speicher-Key: `training-weights` (JSON-Objekt)
- Pro Übung ein `<input data-exercise="<id>">` innerhalb eines `.exercise-weight`-Containers, dazu ein `.saved-indicator`-Element für die "✓ gespeichert"-Bestätigung
- Das `data-exercise`-Attribut **ist** der Storage-Key — IDs müssen über die ganze Datei eindeutig bleiben. Übungen die in beiden Splits vorkommen verwenden Suffixe `-beine` / `-oberkoerper`, damit sie unabhängig getrackt werden können
- Beim Hinzufügen einer neuen Kraftübung: gleichen `.exercise-weight`-Block kopieren und neue eindeutige ID vergeben. Warm-Up- und Cool-Down-Übungen bekommen kein Eingabefeld
- Der Persistenz-Code ist ein einziger IIFE-Block direkt vor `</body>`

**Visuelle Konventionen:**
- Übungen sind innerhalb eines Splits durchnummeriert (`1.`, `2.`, …) — beim Einfügen neuer Übungen müssen folgende Übungen umnummeriert werden
- Farbschema und Layout sind bewusst **nicht** das ITOMIG-Corporate-Design (das gilt nur für ITOMIG-Projekte) — hier wird der bestehende Lila-Verlauf (`#667eea` → `#764ba2`) beibehalten

## Wichtige Hinweise

- Keine externen Dependencies, keine Frameworks — neue Funktionen mit Vanilla-JS und Inline-CSS umsetzen, nicht in separate Dateien aufsplitten
- Sprache der UI ist **Deutsch**; alle neuen Texte ebenfalls auf Deutsch verfassen
- Es gibt keine Tests und keinen Linter — Validierung erfolgt durch Öffnen der Datei im Browser
