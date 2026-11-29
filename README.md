# 🏡 Zuhause – Haushalt gemeinsam

Eine kleine App, mit der Mitbewohner:innen ihren Haushalt zusammen organisieren: Haushalt erstellen, mit einem Code beitreten, Aufgaben und Einkaufszettel teilen. Die ganze App steckt in einer einzigen Datei (`index.html`), ohne Build-Schritt.

## Ausprobieren

`index.html` im Browser öffnen oder die Seite über GitHub Pages veröffentlichen (siehe unten).

## Auf GitHub Pages veröffentlichen

1. Im Repository auf **Settings** gehen und dann auf **Pages**.
2. Unter **Build and deployment** bei **Source** „Deploy from a branch“ wählen.
3. Als Branch `main` und den Ordner `/ (root)` wählen und speichern.
4. Nach ein bis zwei Minuten ist die App unter `https://DEIN-NAME.github.io/REPO-NAME/` erreichbar.

## Wichtig zu wissen

- Ohne eigenen Server läuft die App im **Offline-Modus**: Ein Haushalt gilt nur in dem Browser, in dem er erstellt wurde.
- Für mehrere Geräte braucht die App einen Server mit Datenbank. Die Anfragen der App gehen an `/api/household` (Erstellen, Lesen und Speichern mit Versionsnummer).
- Benachrichtigungen, Assistent und Profilfotos brauchen ebenfalls einen Server und sind hier nicht enthalten.
