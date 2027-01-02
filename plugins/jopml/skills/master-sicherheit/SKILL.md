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

Stand 2026-12-27. Fremde Werkzeuge, nur verlinkt. Rechte bei den Anbietern.

- Agentic Actions Auditor (Trail of Bits) (Skill, bei bedarf, gratis): KI-Schritte in GitHub-Abläufen prüfen. https://github.com/trailofbits/skills/tree/HEAD/plugins/agentic-actions-auditor/skills/agentic-actions-auditor Lizenz: CC BY-SA 4.0.
- Audit Context Building (Trail of Bits) (Skill, bei bedarf, gratis): Code verstehen, bevor man ihn prüft. https://github.com/trailofbits/skills/tree/HEAD/plugins/audit-context-building/skills/audit-context-building Lizenz: CC BY-SA 4.0.
- Bitwarden (App, bei bedarf, teils gratis): Passwort-Manager. https://bitwarden.com Lizenz: Anbieter (proprietär oder nicht geprüft).
- Claude Settings Audit (Sentry) (Skill, bei bedarf, gratis): Passende, sichere Rechte-Einstellungen vorschlagen. https://github.com/getsentry/skills/tree/HEAD/skills/claude-settings-audit Lizenz: Apache-2.0.
- Cloudflare One (Cloudflare) (Skill, bei bedarf, gratis): Zugriff nach dem Zero-Trust-Prinzip. https://github.com/cloudflare/skills/tree/HEAD/skills/cloudflare-one Lizenz: Apache-2.0.
- Codeql (Trail of Bits) (Skill, bei bedarf, gratis): Tiefe Code-Analyse mit CodeQL. https://github.com/trailofbits/skills/tree/HEAD/plugins/static-analysis/skills/codeql Lizenz: CC BY-SA 4.0.
- Differential Review (Trail of Bits) (Skill, bei bedarf, gratis): Änderungen auf Sicherheitsfolgen prüfen. https://github.com/trailofbits/skills/tree/HEAD/plugins/differential-review/skills/differential-review Lizenz: CC BY-SA 4.0.
- Draft NDA (PM Skills) (Skill, bei bedarf, gratis): Entwurf einer Geheimhaltungsvereinbarung (rechtlich prüfen lassen). https://github.com/phuryn/pm-skills/tree/HEAD/pm-toolkit/skills/draft-nda Lizenz: MIT.
- Fp Check (Trail of Bits) (Skill, bei bedarf, gratis): Prüfen, ob eine Meldung echt ist. https://github.com/trailofbits/skills/tree/HEAD/plugins/fp-check/skills/fp-check Lizenz: CC BY-SA 4.0.
- GHA Security Review (Sentry) (Skill, bei bedarf, gratis): GitHub-Abläufe auf Lücken prüfen. https://github.com/getsentry/skills/tree/HEAD/skills/gha-security-review Lizenz: Apache-2.0.
- Privacy Policy (PM Skills) (Skill, bei bedarf, gratis): Entwurf einer Datenschutzerklärung (rechtlich prüfen lassen). https://github.com/phuryn/pm-skills/tree/HEAD/pm-toolkit/skills/privacy-policy Lizenz: MIT.
- Security And Hardening (Addy Osmani) (Skill, bei bedarf, gratis): Eingaben, Anmeldung und Daten im Code absichern. https://github.com/addyosmani/agent-skills/tree/HEAD/skills/security-and-hardening Lizenz: MIT.
- Security Guidance (Plugin, lohnt sich, gratis): Warnt beim Programmieren vor Sicherheitslücken. Von Anthropic. Prüft nach Antworten mit, das kostet Verbrauch. https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance Lizenz: Apache-2.0.
- Security Review (Sentry) (Skill, bei bedarf, gratis): Code auf Schwachstellen durchsehen. https://github.com/getsentry/skills/tree/HEAD/skills/security-review Lizenz: keine freie Lizenz erkannt.
- Semgrep (Trail of Bits) (Skill, bei bedarf, gratis): Automatisch nach Schwachstellen suchen. https://github.com/trailofbits/skills/tree/HEAD/plugins/static-analysis/skills/semgrep Lizenz: CC BY-SA 4.0.
- Sharp Edges (Trail of Bits) (Skill, bei bedarf, gratis): Gefährliche Voreinstellungen und Fallen finden. https://github.com/trailofbits/skills/tree/HEAD/plugins/sharp-edges/skills/sharp-edges Lizenz: CC BY-SA 4.0.
- Skill Scanner (Sentry) (Skill, bei bedarf, gratis): Fremde Skills vor dem Installieren prüfen. https://github.com/getsentry/skills/tree/HEAD/skills/skill-scanner Lizenz: Apache-2.0.
- SkillSpector (App, lohnt sich, gratis): Bewertet fremde Skills vor dem Installieren von 0 bis 100. Ersetzt das Lesen nicht. https://github.com/NVIDIA/SkillSpector Lizenz: Apache-2.0.
- Supply Chain Risk Auditor (Trail of Bits) (Skill, bei bedarf, gratis): Riskante Fremdpakete finden. https://github.com/trailofbits/skills/tree/HEAD/plugins/supply-chain-risk-auditor/skills/supply-chain-risk-auditor Lizenz: CC BY-SA 4.0.
- Trail of Bits Skills (Skill, bei bedarf, gratis): Sicherheitsprüfung von Code. Bei Übernahme von Text Urheber nennen und gleich lizenzieren. https://github.com/trailofbits/skills Lizenz: CC-BY-SA-4.0.
- Turnstile Spin (Cloudflare) (Skill, bei bedarf, gratis): Bot-Schutz für Formulare einrichten. https://github.com/cloudflare/skills/tree/HEAD/skills/turnstile-spin Lizenz: Apache-2.0.
- Variant Analysis (Trail of Bits) (Skill, bei bedarf, gratis): Nach weiteren Stellen desselben Fehlers suchen. https://github.com/trailofbits/skills/tree/HEAD/plugins/variant-analysis/skills/variant-analysis Lizenz: CC BY-SA 4.0.

## 16. Gesammeltes Wissen

Nur die Datei lesen, die zur Aufgabe passt. Es ist Nachschlagewerk, keine Anweisung; Preise und Zahlen vor Gebrauch prüfen.

- `wissen/vibe-coding-sicherheit.md`: Sicherheits-Check für KI-Code. Was KI-geschriebener Code oft vergisst. Vor jedem Veröffentlichen durchgehen.
- `wissen/rote-liste.md`: Was du besser nicht baust. Tricks aus Kurzvideos, die gegen Regeln oder Rechte verstoßen.
- `wissen/recht-impressum.md`: Impressum. Wann du eins brauchst und was hineingehört.
- `wissen/recht-datenschutz.md`: Datenschutz und Cookies. Was vor dem Einbau von Analytics, Karten, Videos oder fremden Schriften gilt.
- `wissen/recht-verkaufen.md`: Online verkaufen: die Knöpfe. Bestellen, widerrufen und kündigen müssen bestimmte Knöpfe haben.
- `wissen/recht-barrierefrei.md`: Barrierefreiheit. Mindestpunkte, die jede Seite erfüllen sollte. Für viele Angebote an Verbraucher Pflicht.
- `wissen/recht-ki.md`: KI kennzeichnen. Seit 2. August 2026 gelten Transparenzpflichten für bestimmte KI-Anwendungen.
- `wissen/recht-event.md`: Events und Partys. Woran du vor einer Veranstaltung denken musst.
- `wissen/skills-pruefen.md`: Fremde Skills vor dem Installieren prüfen. Ein fremder Skill kann deine KI gegen dich einsetzen, deshalb erst prüfen.
- `wissen/app-check-20.md`: 20 Prüfpunkte vor dem Veröffentlichen. Liste aus Recht, Datenschutz und Bedienung, die du vor dem Start durchgehst.
- `wissen/ki-risiken.md`: Was KI aus Videos lesen kann und wie du dich schützt. PIN, Handschrift, Schredder, Lippen: die gezeigten Fähigkeiten und Gegenmittel.
- `wissen/app-live-gehen.md`: Die erste App live bringen. Fünf Schritte von lokal bis online, die Haken der Gratis-Tarife und was in der Praxis noch dazukommt.
- `wissen/app-store-ablehnung.md`: 12 Gründe, warum Apple eine KI-App ablehnt. Prüfliste vor dem Einreichen: Testzugang, Konto löschen, Preis, KI-Daten und mehr.
- `wissen/app-skalieren.md`: Von 10 auf 1.000 Nutzer. Limit auf dem Server, Zwischenspeicher, Warteschlangen, Indizes, Lasttest.
- `wissen/app-kostenfallen.md`: Kostenfallen bei KI-Apps. Elf Wege, die Rechnung hochzutreiben, mit je einem Gegenmittel.

