# Chart-Farbreihenfolge

Diese Datei definiert die Reihenfolge der Kerstner-Farben für Diagramme.

## Zweck und Einsatz

Nutzen für Balken-, Linien-, Kreis-, Wasserfall- und Prozessdiagramme in PowerPoint, Word, Excel, HTML oder Social Media.

## Pflichtelemente

- Farben immer in dieser Reihenfolge nutzen.
- Text und Achsen in `--ker-ink` oder `--ker-muted`.
- Hintergrund weiß oder `--ker-soft`.
- Warnungen oder Fehler nur mit `--ker-error`.

## Farbreihenfolge

1. `--ker-navy` - `#123556`
2. `--ker-accent` - `#c57a35`
3. `--ker-blue` - `#1e5c86`
4. `--ker-cyan` - `#77c7da`
5. `--ker-gold` - `#d4a574`
6. `--ker-green` - `#4caf50`
7. `--ker-muted` - `#5d6d7e`

## Verbotene Elemente

- Keine Regenbogenpaletten.
- Keine zufälligen Excel-Standardfarben.
- Keine Rot-Grün-Aussage ohne Textlabel.
- Keine neuen Hex-Codes ohne Freigabe.

## Positiv-Beispiel

Balkendiagramm "Servicefälle nach Ursache": Kühlaggregat in `--ker-navy`, Isolation in `--ker-accent`, Dokumentation in `--ker-blue`, Bedienung in `--ker-cyan`. Achsen in `--ker-muted`, Titel in `--ker-navy`.

## Negativ-Beispiel

Kreisdiagramm mit grellen Standardfarben, ohne Legende und mit rotem Segment für "gut".

Warum falsch: nicht Kerstner-konform, semantisch verwirrend und schlecht lesbar.

## Copy-Paste-Prompt

```text
Erstelle ein Kerstner-Diagramm mit dieser Farbreihenfolge: --ker-navy, --ker-accent, --ker-blue, --ker-cyan, --ker-gold, --ker-green, --ker-muted. Nutze weißen oder sehr hellen Hintergrund, klare Achsen und Textlabels. Keine Standard-Regenbogenfarben und keine neuen Hex-Codes.
```
