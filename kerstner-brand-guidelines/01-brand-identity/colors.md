# Farben

Diese Datei dokumentiert die aus dem finalen Kerstner-Theme abgeleitete Farbpalette.

## Maßgebliche CSS-Quelle

Die Website enthält einen früheren und einen späteren Variablenblock. Für diese Guidelines gilt der spätere Block aus `style.css` mit dem Kommentar "Premium V2: ruhigere Typografie, klarere B2B-Flächen und neue Seitentemplates."

## Kernpalette

| Token | Rolle | Hex | RGB | HSL | CMYK | Pantone |
|---|---|---:|---:|---:|---:|---|
| `--ker-deep` | Dunkle Flächen, Footer, starke Hintergründe | `#0a1628` | 10, 22, 40 | 216°, 60%, 10% | 75, 45, 0, 84 | <!-- TODO: bitte verifizieren --> |
| `--ker-navy` | Primärfarbe, Headlines, Navigation, CTA-Alternative | `#123556` | 18, 53, 86 | 209°, 65%, 20% | 79, 38, 0, 66 | <!-- TODO: bitte verifizieren --> |
| `--ker-blue` | Sekundärblau, Fokuszustände, technische Akzente | `#1e5c86` | 30, 92, 134 | 204°, 63%, 32% | 78, 31, 0, 47 | <!-- TODO: bitte verifizieren --> |
| `--ker-cyan` | Kühler Akzent, Hero-Details, Eis-Anmutung | `#77c7da` | 119, 199, 218 | 192°, 57%, 66% | 45, 9, 0, 15 | <!-- TODO: bitte verifizieren --> |
| `--ker-ice` | Helle Kältefläche, Infoboxen | `#eef6f9` | 238, 246, 249 | 196°, 48%, 95% | 4, 1, 0, 2 | <!-- TODO: bitte verifizieren --> |
| `--ker-soft` | Seitenhintergrund für ruhige Abschnitte | `#f5f8fa` | 245, 248, 250 | 204°, 33%, 97% | 2, 1, 0, 2 | <!-- TODO: bitte verifizieren --> |
| `--ker-paper` | Weiß, Karten, Dokumentflächen | `#ffffff` | 255, 255, 255 | 0°, 0%, 100% | 0, 0, 0, 0 | <!-- TODO: bitte verifizieren --> |
| `--ker-line` | Linien, Tabellen, Kartenrahmen | `#d9e4eb` | 217, 228, 235 | 203°, 31%, 89% | 8, 3, 0, 8 | <!-- TODO: bitte verifizieren --> |
| `--ker-accent` | CTA, Markierung, Kerstner-Wärmeakzent | `#c57a35` | 197, 122, 53 | 29°, 58%, 49% | 0, 38, 73, 23 | <!-- TODO: bitte verifizieren --> |
| `--ker-gold` | Sekundärer Premium-Akzent | `#d4a574` | 212, 165, 116 | 31°, 53%, 64% | 0, 22, 45, 17 | <!-- TODO: bitte verifizieren --> |
| `--ker-green` | Status positiv, Freigaben, verfügbar | `#4caf50` | 76, 175, 80 | 122°, 39%, 49% | 57, 0, 54, 31 | <!-- TODO: bitte verifizieren --> |
| `--ker-ink` | Haupttext | `#172231` | 23, 34, 49 | 215°, 36%, 14% | 53, 31, 0, 81 | <!-- TODO: bitte verifizieren --> |
| `--ker-muted` | Sekundärtext, Meta-Informationen | `#5d6d7e` | 93, 109, 126 | 211°, 15%, 43% | 26, 13, 0, 51 | <!-- TODO: bitte verifizieren --> |

## Ergänzende Zustände

| Token | Rolle | Hex | RGB | HSL | CMYK | Pantone |
|---|---|---:|---:|---:|---:|---|
| `--ker-accent-hover` | CTA Hover | `#a76329` | 167, 99, 41 | 28°, 61%, 41% | 0, 41, 75, 35 | <!-- TODO: bitte verifizieren --> |
| `--ker-error` | Formularfehler | `#a13f28` | 161, 63, 40 | 11°, 60%, 39% | 0, 61, 75, 37 | <!-- TODO: bitte verifizieren --> |

## Einsatzregeln

- Primärflächen: `--ker-deep` oder `--ker-navy` mit weißer Schrift.
- Haupt-CTA: `--ker-accent` mit weißer Schrift.
- Helle Arbeitsflächen: `--ker-paper` oder `--ker-soft`.
- Linien und Tabellen: `--ker-line`.
- Charts: Reihenfolge aus `02-templates/diagramme-charts/farbreihenfolge.md` nutzen.
- Keine neuen Blau-, Braun- oder Beigevarianten ohne Freigabe hinzufügen.
