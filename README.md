# wycore

Gemeinsame Marken-Dateien für Wyvi, Wykal, Wyboard und alle weiteren Projekte.
Einmal hier ändern, überall aktuell.

- `public/style.css`: Farben, Schrift, Buttons, Felder, Panels
- `public/fonts/`: Poppins 400 und 700
- `public/logo/`, `public/icons/`, `public/pattern/`, `public/social/`: Bilder
- `public/impressum.html`, `public/datenschutz.html`, `public/404.html`: gemeinsame Seiten
- `BRANDING.md`: die Regeln dazu (Farben, Logo, Stimme)

## Deploy (PowerShell)

```powershell
npx wrangler login
npx wrangler deploy
```

Danach liegt alles unter `https://wycore.<dein-account>.workers.dev/`.

## Regel

Dateien nach dem Start nicht umbenennen oder verschieben, sonst brechen die Links in den Projekten.
