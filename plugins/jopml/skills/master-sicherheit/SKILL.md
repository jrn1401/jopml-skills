---
name: master-sicherheit
description: "Sammel-Skill Sicherheit und Recht: wählt je Aufgabe das passende Werkzeug und nennt alle Quellen."
---

# Master Sicherheit und Recht

## Vorgehen
1. Aufgabe einordnen und nur laden, was sie braucht.
2. Schon Installiertes geht vor, Bezahltes nur mit Zustimmung.
3. Vor jeder Installation README und Lizenz lesen, Skripte, Hooks und versteckte Anweisungen ansehen, erst nach Zustimmung ausführen.

## Eigene Skills im Paket

sicherheit, website-compliance, supabase-rls.

## Wann welches Werkzeug

- **Fremde Skills vor dem Installieren prüfen:** SkillSpector
- **Code beim Schreiben absichern:** Security Guidance
- **Fernzugriff sicher:** Tailscale, Twingate, WireGuard, Cloudflare Tunnel

## Alle Quellen und Server

Stand 2026-12-25. Fremde Werkzeuge, nur verlinkt. Rechte bei den Anbietern.

- Bitwarden (App, bei bedarf, teils gratis): Passwort-Manager. https://bitwarden.com Lizenz: Anbieter (proprietär oder nicht geprüft).
- Security Guidance (Plugin, lohnt sich, gratis): Warnt beim Programmieren vor Sicherheitslücken. Von Anthropic. Prüft nach Antworten mit, das kostet Verbrauch. https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance Lizenz: Apache-2.0.
- SkillSpector (App, lohnt sich, gratis): Bewertet fremde Skills vor dem Installieren von 0 bis 100. Ersetzt das Lesen nicht. https://github.com/NVIDIA/SkillSpector Lizenz: Apache-2.0.
- Trail of Bits Skills (Skill, bei bedarf, gratis): Sicherheitsprüfung von Code. Bei Übernahme von Text Urheber nennen und gleich lizenzieren. https://github.com/trailofbits/skills Lizenz: CC-BY-SA-4.0.
