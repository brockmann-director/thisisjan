# Status thisisjan.com (Stand 22.11.2026)

Die Seite ist fertig und läuft unter https://thisisjan.com (ohne Adobe).

## Wie es läuft
- Code und Inhalte: dieses Repo `brockmann-director/thisisjan` (öffentlich), Branch `main`.
- Jeder Push auf `main` baut die Seite neu (`.github/workflows/seite.yml` → `bauen.py` → GitHub Pages). Läuft auf Linux, kostet keine macOS-Minuten.
- Anleitung zum Ändern von Filmen, About, Impressum: siehe `LIESMICH.md`.

## Inhalt
- 24 Projekte in `inhalt/projekte.json`. Reihenfolge: „Neulich bei Roy“ zuerst, „SAP the coach“ (`kopie-von-directed-by-muller`) erste Kachel in Reihe 3, „Troye“ (`tush-troye`) als Platzhalter ganz unten (noch kein Video).
- Bilder: Jan sortiert sie auf dem Mac in `~/Desktop/Ablage/01_Arbeit/_Website_Profil/_neue_webseite_bilder/<projekt>/1_stills` und `2_making-of`, Kacheln in `kacheln/`. Claude verkleinert sie (1400 px JPG, Kacheln 1000×800, 5:4) und legt sie in `bilder/<slug>/` ab. Ungerade Anzahl Stills: das letzte wird breit.
- Videos: nur YouTube, laden erst nach Klick (youtube-nocookie), deshalb kein Cookie-Banner.
- Datenschutz nennt GitHub Pages als Hoster.

## Design
- Schwarz, Neongrün #79fb71. Modak nur für Name, Menü, Kacheltitel, grünen Satz und grüne Kontaktzeilen. Alles andere DM Sans 300 (Namen 500), weiß, klein geschrieben. Name bleibt groß.
- Schriften liegen selbst gehostet in `schrift/` (OFL).

## Domain (Strato)
- A: `185.199.108.153` (vorher Adobe/Fastly `151.101.192.119`, für den Notfall)
- AAAA: `2606:50c0:8000::153`
- CNAME `www` → `brockmann-director.github.io`
- MX/E-Mail (hello@thisisjan.com), DMARC, SPF: unverändert lassen.
- GitHub › Settings › Pages: Custom domain `thisisjan.com`, DNS check erfolgreich (16.11.2026).

## DIs unter /di/ (Passwort)
- Der Build holt `published/` und `tools/` aus dem privaten Repo DI-Studio, Zweig `main` (Secret `DI_STUDIO_TOKEN`), und verschlüsselt jede DI aus `published/sites.json` mit ihrem Passwort-Secret. `robots.txt` sperrt `/di/`.
- Live: Deutsche Bahn „Team Bahnhof“ `/di/db-team-bahnhof-54ldd9/` (`DI_PW_DB_TEAM_BAHNHOF`), Geki „Caught on Cam“ `/di/geki-8rdik0/` (`DI_PW_GEKI`, seit 30.11.2026).
- Neue DI: Secret anlegen und in `.github/workflows/seite.yml` im Schritt „DIs verschlüsseln“ unter `env:` eintragen.

## Offen
- „Enforce HTTPS“ in GitHub › Settings › Pages anhaken, falls noch nicht geschehen.
- Adobe Portfolio kündigen, sobald https://thisisjan.com und www.thisisjan.com die neue Seite zeigen.
- Später: echtes Video für „Troye“ eintragen.
- Empfehlung: GitHub-2FA aktivieren.
