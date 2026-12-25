# Wyvi Corporate Design

Stand: 23.12.2026 · Gilt für Wyvi, Wykal, Wyboard und alles, was später dazukommt. Alle Marken-Dateien liegen im Repo **wycore** und werden von den Projekten per URL eingebunden.

**Markenidee in einem Satz:** Wyvi ist ein ruhiges, warmes Dashboard. Natürliche Erdtöne, ein klares Grün, Code-Klammern als Erinnerung daran, dass es selbst gebaut ist.

---

## 0. Wo liegt was (Repo wycore)

Alles in `public/`. Basis-URL: `https://WYCORE` (deine Worker-URL nach dem Deploy, überall ersetzen).

| Datei | Zweck |
|---|---|
| `style.css` | Farben, Schrift, Buttons, Felder, Panels. **Einzige Stelle für das Aussehen.** |
| `fonts/poppins-latin-400-normal.woff2`, `…-700-…` | Schrift, wird von `style.css` geladen |
| `logo/*.svg` | Logos (Varianten siehe Abschnitt 1) |
| `icons/` | `icon.svg`, `favicon.svg`, `favicon.ico`, `favicon-16/32/48.png`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` |
| `pattern/muster.svg` | Pfeil-Muster für grüne Flächen |
| `social/og-image.png` | Vorschaubild für geteilte Links (1200 × 630) |
| `impressum.html`, `datenschutz.html`, `404.html` | Gemeinsame Seiten |

Nichts davon wird in Projekte kopiert. Einzige Ausnahme: PWA-Icons im `manifest.json` bleiben lokal im Projekt, weil Browser dort fremde Domains ungern mögen.

**Dateien nach dem Start nicht mehr umbenennen oder verschieben.** Sonst brechen die Links in allen Projekten.

---

## 1. Logo

Das Symbol ist ein **W aus Code-Klammern `< >`** mit einem Pfeil in der Mitte. Es sitzt in einer Kachel mit abgerundeten Ecken.

| Variante | Datei | Wann nutzen |
|---|---|---|
| Symbol | `logo/wyvi-symbol.svg` | Wenn wenig Platz ist (Profilbild, App-Icon, Menü) |
| Logo hell | `logo/wyvi-logo-full.svg` | Auf hellem Hintergrund (Beige, Weiß) |
| Logo dunkel | `logo/wyvi-logo-full-dark.svg` | Auf dunklem Hintergrund (`#102C21`, Dark Mode) |
| Schwarz | `logo/wyvi-logo-black.svg` | Einfarbig, z. B. Druck, Stempel. Symbol ist ausgeschnitten |
| Weiß | `logo/wyvi-logo-white.svg` | Einfarbig auf Fotos oder farbigen Flächen |

**Regeln**
- Schutzraum: rundherum mindestens die Höhe des „W" in der Kachel (ca. ¼ der Symbolbreite).
- Mindestgröße: Symbol 16 px (Favicon), komplettes Logo 100 px Breite.
- Nicht strecken, drehen, mit Schatten oder Verlauf versehen oder Farben ändern.
- Nicht das helle Logo auf Dunkelgrün setzen, die Kachel verschwindet. Dort das dunkle Logo nehmen.

---

## 2. Farben (60 / 30 / 10)

Im CSS steht jede Farbe als `light-dark(HELL, DUNKEL)`. Umgeschaltet wird über `color-scheme` (siehe Abschnitt 8).

| Rolle | Anteil | Hell | Dunkel | CSS-Variable |
|---|---|---|---|---|
| Hintergrund | 60 % | `#e1d7bd` Beige | `#102C21` | `--bg` |
| Flächen (Panels, Menüs) | 30 % | `#dbcdb1` Sand | `#1A4234` | `--surface` |
| Marke (Kopfzeilen, Buttons, Nav) | 10 % | `#1B5E38` Grün | `#2A6F46` | `--accent` |
| **Highlight** (Auswahl-Rahmen, Links, Highlight-Button) | Akzent | `#B86200` Orange | `#B86200` Orange (gleich) | `--accent-2` |
| Link | | `#B86200` | `#B86200` | `--link` |
| Text auf Orange | | `#FAF7F0` | `#FAF7F0` | `--text-on-accent-2` |
| Text | | `#1C2B21` | `#F3EBD8` | `--text` |
| Text gedämpft | | `#44544A` | `#BDB7A2` | `--text-dim` |
| Text auf Marke | | `#FAF7F0` | `#F3EBD8` | `--text-on-accent` |
| Marke als Schrift (Überschriften, Pillen) | | `#1B5E38` | `#FBBF24` Gelb | `--brand-text` |
| Rahmen | | `#CFC3A8` | `#2A5C49` | `--border` |
| Eingabefelder | | `#FAF7F0` | `#14352A` | `--field` |
| Navigation, aktives Element | | `#FBBF24` Gelb | `#FBBF24` Gelb | `--nav-active` |

**Status (Urlaub):** Offen `#EEF2F7` / `#6B7280` · Geplant `#fff8bb` / `#B8860B` · Genehmigt `#DDEFE2` / `#2F5D3A` · Pausiert `#F5D7DE` / `#871325` (Hintergrund / Text).
**Fehler:** `#c0392b`.

**Lesbarkeit (Kontrast, Ziel mind. 4,5 : 1 für Text; Orange-Werte von Hand gerechnet)**

| Kombination | Wert | Ok? |
|---|---|---|
| Text `#1C2B21` auf Beige | 10,3 | ja |
| Text auf Sand | 9,4 | ja |
| Helle Schrift auf Grün | 7,3 | ja |
| Grün auf Beige (z. B. Überschriften) | 5,4 | ja |
| Orange `#B86200` auf Beige | ca. 3,1 | knapp: Umrandungen und unterstrichene Links |
| Orange auf Dunkelgrün `#102C21` | ca. 3,4 | knapp: wie oben |
| Orange auf Sand / dunkler Fläche | ca. 2,9 / 2,5 | schwach |
| Orange auf Grün (Buttons, Navi) | ca. 1,8 | **nein** |
| Helle Schrift auf Orange | ca. 4,1 | ok für fette Button-Schrift |
| Gelb `#FBBF24` auf Dunkelgrün | 9,0 | ja |

**Merksatz:** Orange (`#B86200`) ist für Umrandungen bei Auswahl, Links (immer unterstrichen) und Highlight-Buttons. Nie auf Grün. Normaler Fließtext bleibt in der Textfarbe. Gelb gibt es nur für das aktive Element in der Navigation und für die Markenschrift im Dark Mode.

---

## 3. Schrift

**Poppins**, liegt im Repo wycore (`fonts/`), kein Google-Fonts-Link. `style.css` lädt sie selbst.

| Einsatz | Schnitt | Größe (Richtwert) |
|---|---|---|
| Seitentitel (h1) | Bold 700 | 1.6em mobil, 2em Desktop |
| Panel-Köpfe, Überschriften | Bold 700 | 1em bis 1.15em |
| Fließtext, Buttons, Eingaben | Regular 400 | 1em (16 px) |
| Kleine Hinweise, Labels | Regular 400 | 0.85em, ggf. Großbuchstaben mit Abstand |

Nur diese zwei Schnitte laden, mehr braucht Wyvi nicht. Zeilenhöhe Fließtext: 1.5 bis 1.6.

---

## 4. Formen und Muster

- **Radius:** 8 px für Panels, Buttons, Felder. Große Kacheln und Icons: 22 % der Kantenlänge (wie im Logo).
- **Muster:** `pattern/muster.svg`, dezente Pfeile aus dem Logo (Creme, 8 % Deckkraft). Nur auf grünen Flächen, z. B. Kopfzeilen und Social-Bild. Klasse `.header-pattern`.
- **Tiefe:** weicher „3D"-Schatten (`--shadow-3d`), Buttons werden beim Klick eingedrückt, Eingabefelder sind leicht eingedrückt. Nicht mehr Effekte dazu.
- **Navigation:** am Handy halbtransparentes Dunkelgrün (`rgba(16, 44, 33, 0.78)`) mit Glas-Effekt, am Desktop grüne Leiste.

---

## 5. Icons

**App-Icons** (aus dem Symbol): `icons/icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`. Quadratisch ohne Rundung, weil iOS und Android selbst runden. Das Symbol liegt komplett in der Sicherheitszone, deshalb passt `icon-512.png` auch als „maskable".

**Favicons:** `favicon.svg` (Browser-Tab, etwas dickere Linien), `favicon.ico` (16/32/48), `favicon-16/32/48.png`.

**Menü-Icons** (Dashboard, Urlaub, Wetter): reine Umrisse, Linienstärke 30 bis 36 bei 512 px Größe, runde Enden und Ecken, keine Füllung. Die Farbe kommt per CSS (`mask`), die Datei selbst bleibt grau `#64748B`. Neue Icons im selben Stil zeichnen. Die bestehenden Menü-Icons liegen noch in den Projekten (siehe Anleitung).

---

## 6. Fotos

Wenige, wenn dann natürlich: warmes Tageslicht, weiche Schatten, leicht warme Töne, die zu Beige und Grün passen. Keine harten Filter, keine Stockfoto-Posen. Eher Orte, Pflanzen, Alltag als Personen.

---

## 7. Stimme

**Per Du, kurz, freundlich, locker. Nie Behördendeutsch.**

| Statt | Besser |
|---|---|
| Keine Einträge vorhanden. | Noch nichts da. Leg los! |
| Fehler beim Speichern. | Speichern hat nicht geklappt. Probier's nochmal. |
| Sie sind nicht angemeldet. | Du bist nicht angemeldet. |
| Urlaubsantrag erfolgreich übermittelt. | Urlaub eingetragen. |

Leitlinien: ein Satz reicht, Fehler ohne Schuldzuweisung, keine Ausrufezeichen-Ketten, sparsam mit Emojis.
Tagline: **„Dein persönliches Dashboard"**

---

## 8. In ein Projekt einbinden

**Im `<head>` der `index.html`** (`WYCORE` durch die echte URL ersetzen). `style.css` kommt **vor** dem eigenen CSS:

```html
<html lang="de" data-theme="auto">
<link rel="stylesheet" href="https://WYCORE/style.css">
<link rel="icon" href="https://WYCORE/icons/favicon.svg" type="image/svg+xml">
<link rel="icon" href="https://WYCORE/icons/favicon.ico" sizes="48x48">
<link rel="apple-touch-icon" href="https://WYCORE/icons/apple-touch-icon.png">
<meta property="og:title" content="Wyvi">
<meta property="og:description" content="Dein persönliches Dashboard">
<meta property="og:image" content="https://WYCORE/social/og-image.png">
```

**Hell/Dunkel schalten**
- Standard ist hell.
- `data-theme="dark"` am `<html>` oder `class="darkmode"` am `<body>` schaltet auf dunkel.
- `data-theme="auto"` am `<html>` folgt der Einstellung des Geräts.

**Footer** (gemeinsame Rechtsseiten):
```html
<a href="https://WYCORE/impressum">Impressum</a>
<a href="https://WYCORE/datenschutz">Datenschutz</a>
```

---

## 9. Checkliste vor dem Veröffentlichen

- [ ] Projekt bindet `https://WYCORE/style.css` ein
- [ ] Alle Seiten in Hell und Dunkel angeschaut
- [ ] Orange nirgends auf Grün, Links unterstrichen
- [ ] Nur Poppins 400 und 700 im Einsatz
- [ ] Logo in der richtigen Variante (hell / dunkel)
- [ ] Icon auf dem iPhone vom Homescreen gelöscht und neu hinzugefügt
- [ ] Texte per Du und kurz
