# Kerstner Brand Guidelines

Diese Datei erklärt den Zweck dieses Repositorys als zentrale Marken- und Kommunikationsquelle für Kerstner.

Dieses Repository ist die Single Source of Truth für externe Kerstner-Kommunikation mit KI-Tools. Es bündelt Designregeln, Tonalität, Produktbegriffe, Vorlagen und Prompt-Bausteine, damit Präsentationen, E-Mails, Dokumente, Diagramme, Social Posts und Briefe konsistent im Kerstner-Stil entstehen.

## Grundlage

Die erste Version basiert auf der Analyse des WordPress-Themes `kerstner-native` für `kerstner.info`, Theme-Version `1.4.20`, Stand 2026-05-02. Maßgeblich sind der spätere Premium-V2-CSS-Block, die Website-Texte, die Fahrzeug- und Kühlmaschinen-Seiten sowie die Projektentscheidungen.

## Für Kolleginnen und Kollegen

1. Vor jeder neuen Ausgabe zuerst eine passende Instruktionsdatei öffnen: `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursorrules` oder `.github/copilot-instructions.md`.
2. Für Gestaltung zuerst `01-brand-identity/` prüfen.
3. Für konkrete Formate die passende Datei in `02-templates/` nutzen.
4. Für KI-Aufträge einen Prompt aus `04-prompts/` kopieren und mit den Projektdaten ergänzen.
5. Am Ende jede Ausgabe gegen die Checkliste in der Instruktionsdatei prüfen.

## KI-Tools anbinden

Claude.ai Project: Alle Dateien aus diesem Ordner als Project Knowledge hochladen oder das GitHub-Repository als Referenz nennen. `CLAUDE.md` ist die Startdatei.

ChatGPT Custom GPT oder ChatGPT Project: Dieses Repository als Wissensquelle hinzufügen. `AGENTS.md` ist die Startdatei.

Gemini Gem: Die Dateien hochladen oder per Repository-Link referenzieren. `GEMINI.md` ist die Startdatei.

GitHub Copilot: Die Datei `.github/copilot-instructions.md` im Repository belassen, damit Copilot die Kerstner-Regeln automatisch einliest.

Cursor IDE: `.cursorrules` im Projektwurzelordner belassen.

## Updates

Änderungen erfolgen per Pull Request. Inhaltliche Änderungen an Tonalität, Produktbegriffen oder Claim-Logik sollten durch Marketing/Vertrieb geprüft werden. Technische Angaben, Produktnamen, Kühlmaschinen-Daten und rechtliche Hinweise sollten durch die fachlich verantwortliche Person geprüft werden.

Unklare Angaben werden nicht geraten. Sie bleiben mit `<!-- TODO: bitte verifizieren -->` markiert, bis sie fachlich bestätigt sind.

## Versionierung

Versionen werden im `CHANGELOG.md` geführt. Große Regeländerungen erhalten eine neue Hauptversion, kleinere Ergänzungen eine Neben- oder Patch-Version.
