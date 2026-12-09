# Termin buchen · Marco Reimair

Kleine Buchungsseite zum Weiterschicken an Kundinnen und Kunden.
Eine Datei (`index.html`), keine Abhängigkeiten, keine Cookies, keine externen Schriften.

| Termin | Status | Ziel |
|---|---|---|
| Sehtest inkl. SEH-Vorsorge (30 Min.) | buchbar | Timify-Link von Marco |
| Brillen-Abholtermin | Coming soon | – |

Unten steht ein kurzer Datenschutz-Hinweis: Die Seite fragt keine Daten ab, die Termindaten verwaltet TIMIFY (Kalender von Miller United Optics) DSGVO-konform.

## Animation

- **Hintergrund:** Pixel-Auge mit Iris-Ringen und Lichtreflex (Canvas, ohne Bibliotheken). Atmet langsam,
  macht kleine Blicksprünge, folgt Maus bzw. Finger, zieht sich beim Tippen zusammen und schickt eine Pixel-Welle los.
  Die Ringe enden knapp über „Termin buchen“; ab dem Titel abwärts reagiert der Hintergrund nicht (ruhiger Lesebereich).
- **Eine Bildschirmseite:** kein Scrollen, kein Gummiband. Nur bei sehr niedrigen Bildschirmen (unter 520 px, Handy quer)
  darf gescrollt werden, damit nichts abgeschnitten wird.
- **Start:** Die Ringe wachsen in ≈ 1,3 s Ring für Ring aus der Pupille, danach blendet der Inhalt ein
  (alles nach ≈ 2 s da). Kein Text, keine Lade-Geschichte. Dauer in `BUILD`, Einblend-Start in `--base`.
- **Buchen:** Beim Tippen wächst der schwarze Pfeil-Kreis über die ganze Karte, „Weiter zu TIMIFY →“, nach ≈ 0,5 s
  öffnet sich Timify. Beim Zurückkommen ist die Karte wieder normal.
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
