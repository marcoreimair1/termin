# Termin buchen · Marco Reimair

Kleine Buchungsseite zum Weiterschicken an Kundinnen und Kunden.
Eine Datei (`index.html`), keine Abhängigkeiten, keine Cookies, keine externen Schriften.

| Termin | Status | Ziel |
|---|---|---|
| Sehtest inkl. SEH-Vorsorge (30 Min.) | buchbar | Timify-Link von Marco |
| Brillen-Abholtermin | Coming soon | – |

## Animation

- **Hintergrund:** Pixel-Auge mit Iris-Ringen und Lichtreflex (Canvas, ohne Bibliotheken). Atmet langsam,
  macht kleine Blicksprünge, folgt Maus bzw. Finger, zieht sich beim Tippen zusammen und schickt eine Pixel-Welle los.
- **Laden (≈ 5,5 s, Antippen überspringt, nur beim ersten Öffnen pro Sitzung):** eine kleine Sehtest-Geschichte.
  Unscharfer Punkt → **01 Präzision** (Pupille wird scharf, Fadenkreuz, TABO-Skala 0–180°, Achse fährt auf 175°) →
  **02 Medizin** (Placido-Ringe, Scanner macht das Auge zu Pixeln, Netzhaut · Hornhaut · Augendruck) →
  **03 Qualität** (Pixel stellen scharf, −1,25 → 0,00 dpt) → das Auge wächst nach oben und wird zum Hintergrund.
  Zeiten in `MS`, Texte in `BEATS` im Skript.
- **Buchen:** Beim Tippen schließt sich das Auge, „Kalender wird geöffnet …“, bis Timify da ist.
- Farben: Papier `#FBFBFB`, Tinte `#050505`, Grau `#766F6E`; die Töne der Ringe stehen im Skript unter `PAL`.
- Bei „Bewegung reduzieren“ (iOS/macOS) gibt es keine Animation, nur das ruhende Bild.

## Online stellen (GitHub Pages)

**Im Browser**
1. Auf github.com ein neues, öffentliches Repository anlegen (z. B. `termin`).
2. `index.html` und `favicon.svg` hochladen („Add file“ → „Upload files“).
3. Settings → Pages → Source: „Deploy from a branch“, Branch `main`, Ordner `/ (root)` → Save.
4. Nach 1–2 Minuten ist die Seite unter `https://<github-name>.github.io/termin/` erreichbar.

**Mit der GitHub-CLI** (im Projektordner)
```bash
git init && git add index.html favicon.svg README.md && git commit -m "Buchungsseite"
gh repo create termin --public --source=. --push
gh api -X POST repos/{owner}/termin/pages -f "source[branch]=main" -f "source[path]=/"
```

## Ändern

- **Sehtest-Link:** in `index.html` das `href` beim Sehtest-Eintrag.
- **Abholtermin freischalten:** das `<div class="option soon">` durch einen Link wie beim Sehtest ersetzen
  (`<a class="option" href="…">` mit Pfeil statt „Coming soon“).
- **Google-Suche:** Die Seite hat `noindex` (nur zum Verschicken gedacht). Zeile
  `<meta name="robots" content="noindex">` löschen, falls sie gefunden werden soll.
