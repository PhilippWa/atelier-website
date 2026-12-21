# Peter Wallutis – Fotografie

Portfolio-Website von Peter Wallutis unter <https://peter.wallutis.com>. Reines HTML und CSS, ohne JavaScript und ohne Build-Schritt. Gehostet auf GitHub Pages.

## Aufbau

| Pfad | Inhalt |
| --- | --- |
| `index.html` | Startseite: Hero mit Kopf und Album-Kacheln, darunter Über mich |
| `datenschutz/index.html` | Datenschutzerklärung |
| `css/style.css` | gesamtes Styling |
| `fonts/` | Montserrat und IBM Plex Mono, selbst gehostet, mit Lizenzen (OFL) |
| `img/` | Titelbilder, Über-mich-Bild, Vorschaubild für Link-Vorschauen |
| `CNAME` | eigene Domain für GitHub Pages |
| `.nojekyll` | GitHub Pages liefert die Dateien unverändert aus |

Lokal ansehen: `index.html` im Browser öffnen.

## Neues Album hinzufügen

1. Titelbild auf 3:2 zuschneiden und zweimal speichern: `img/<name>-800.jpg` (800 × 533) und `img/<name>-1600.jpg` (1600 × 1067).
2. In `index.html` den auskommentierten Vorlage-Block über den Alben kopieren und darunter einfügen.
3. Link zum CaptureBook-Album, Bildnamen, alt-Text, laufende Nummer, Fotoanzahl und Titel anpassen.
4. Die Zahl in der Leiste „Alben“ erhöhen.

Auf Desktop und Tablet im Querformat füllen Kopf und Album-Kacheln genau den Bildschirm (Hero), die Kacheln stehen dort nebeneinander. Das trägt bis zu drei Alben. Ab dem vierten Album gehören die weiteren in einen eigenen Abschnitt unter dem Hero, damit die Kacheln oben nicht zu schmal werden.

## Platzhalter

Noch fehlende Texte stehen zwischen `<!-- PLATZHALTER -->` und `<!-- /PLATZHALTER -->`. Alle finden:

```bash
grep -rn PLATZHALTER --include=*.html .
```

## Veröffentlichen auf GitHub Pages

1. Repo auf GitHub anlegen und `main` pushen.
2. Repo → Settings → Pages: Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
3. Custom domain: `peter.wallutis.com` (steht schon in `CNAME`).
4. Bei IONOS für `wallutis.com` einen DNS-Eintrag anlegen: Typ `CNAME`, Host `peter`, Ziel `philippwa.github.io`.
5. Domain absichern: GitHub → Settings (Konto) → Pages → „Add a domain“ → `wallutis.com`. Den angezeigten TXT-Eintrag (`_github-pages-challenge-philippwa`) bei IONOS anlegen und verifizieren.
6. Sobald das Zertifikat ausgestellt ist: „Enforce HTTPS“ einschalten.

## Offene Punkte

- **Impressum:** Vorerst bewusst keins, da die Seite privat und nicht kommerziell betrieben wird. Sobald Fotolizenz oder Aufträge dazukommen: Impressum mit Anschrift über einen Impressum-Service ergänzen und im Fuß verlinken.
- **Über mich:** Text fehlt noch (Platzhalter).
