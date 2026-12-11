# CLAUDE.md – Sonic Lab

## Promo-Webseite (`site/`) synchronisieren

- Die Promo-Webseite liegt in diesem Repo unter `site/` (`pnpm site:build` baut nach `dist/deploy/sonic-lab/`, mit
  `--no-app` ohne Web-App) und wird auf `krocon.de` über das lokale Astro-CV-Projekt unter
  `/Users/marckronberg/dev.nosync/astro-krocon-de/public/products/sonic-lab/` ausgeliefert.
- **Pflicht bei jeder Änderung an `site/`:** Nach Änderungen `pnpm site:build` (bzw. `pnpm site:build -- --no-app`,
  wenn die Web-App unverändert bleibt) ausführen und den Inhalt von `dist/deploy/sonic-lab/` als Kopie nach
  `/Users/marckronberg/dev.nosync/astro-krocon-de/public/products/sonic-lab/` synchronisieren (sofern der Zielpfad lokal
  vorhanden ist):
  - Vollständig (inkl. `app/`):
    `rsync -a --delete dist/deploy/sonic-lab/ /Users/marckronberg/dev.nosync/astro-krocon-de/public/products/sonic-lab/`
  - Nur Promo-Seite (`--no-app`, `app/` im Ziel erhalten):
    `rsync -a --delete --exclude 'app' dist/deploy/sonic-lab/ /Users/marckronberg/dev.nosync/astro-krocon-de/public/products/sonic-lab/`
