# HTML-Präsentation Template

Diese Datei beschreibt den Kerstner-Stil für Reveal.js oder andere HTML-Präsentationen.

## Zweck und Einsatz

Nutzen, wenn eine Präsentation als `.html` Datei erstellt wird, etwa für interne Demos, Web-Präsentationen oder KI-generierte Folien. HTML-Dateien immer mit `.html`-Endung speichern.

## Pflichtelemente

- Datei endet auf `.html`.
- Kerstner-Farben als CSS Custom Properties übernehmen.
- IBM Plex Sans oder Arial verwenden.
- Logo oben links oder im ruhigen Footer.
- Folien mit klarer Headline und begrenzter Textmenge.
- Responsive Darstellung für 16:9 und kleinere Viewports prüfen.

## Verbotene Elemente

- Keine Datei ohne `.html`-Endung.
- Keine externen Tracking- oder Font-CDNs ohne Freigabe.
- Keine überladenen Animationen.
- Keine Frigoline-Nennung für Kerstner-Innenisolierung.

## Positiv-Beispiel

```html
<!doctype html>
<html lang="de">
<head>
  <meta charset="utf-8">
  <title>Kerstner Kühlfahrzeuglösung</title>
  <style>
    :root {
      --ker-deep: #0a1628;
      --ker-navy: #123556;
      --ker-accent: #c57a35;
      --ker-soft: #f5f8fa;
      --ker-ink: #172231;
    }
    body { margin: 0; font-family: "IBM Plex Sans", Arial, sans-serif; color: var(--ker-ink); background: var(--ker-soft); }
    section { min-height: 100vh; padding: 64px; box-sizing: border-box; }
    h1 { color: var(--ker-navy); font-size: 56px; line-height: 1.08; font-weight: 500; }
    .accent { color: var(--ker-accent); }
  </style>
</head>
<body>
  <section>
    <p class="accent">Kühlfahrzeuge aus einer Hand seit 1983</p>
    <h1>Kühlfahrzeuglösung für Frischdienst und Filialbelieferung</h1>
  </section>
</body>
</html>
```

## Negativ-Beispiel

Datei: `praesentation.txt`

Inhalt: animierter Neonverlauf, viele Emojis, keine Kerstner-Farben, keine Logo-Regel und Behauptung "weltweit beste Kühllösung".

Warum falsch: falsche Dateiendung, falsche Gestaltung, Superlativ und nicht markenkonform.

## Copy-Paste-Prompt

```text
Erstelle eine Kerstner-HTML-Präsentation als vollständige .html Datei. Nutze Kerstner-Farben, IBM Plex Sans oder Arial, klare B2B-Tonalität, formale Sie-Ansprache und ruhige technische Layouts. Keine externen CDNs ohne Freigabe, keine Superlative und niemals Frigoline für Kerstner-Innenisolierung.
```
