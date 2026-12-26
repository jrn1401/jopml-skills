---
name: master-homelab
description: "Sammel-Skill Homelab: wählt je Aufgabe das passende Werkzeug und nennt alle Quellen."
---

# Master Homelab

## Vorgehen
1. Aufgabe einordnen und nur laden, was sie braucht.
2. Schon Installiertes geht vor, Bezahltes nur mit Zustimmung.
3. Vor jeder Installation README und Lizenz lesen, Skripte, Hooks und versteckte Anweisungen ansehen, erst nach Zustimmung ausführen.

## Wann welches Werkzeug

- **Überwachen:** Uptime Kuma, Beszel
- **Eigene Cloud und Fotos:** Nextcloud, OpenCloud, Immich, Syncthing
- **Zugriff von unterwegs:** Tailscale, Twingate, WireGuard, Cloudflare Tunnel, FRP, NetBird
- **Server und Container:** Proxmox VE, Docker, Coolify, Komodo
- **Werbung und DNS:** Pi-hole

## Alle Quellen und Server

Stand 2026-12-25. Fremde Werkzeuge, nur verlinkt. Rechte bei den Anbietern.

- Apache Guacamole (App, bei bedarf, gratis): Remote-Desktop im Browser. https://github.com/apache/guacamole-server Lizenz: Apache-2.0.
- Beszel (App, lohnt sich, gratis): CPU, Speicher, Platte und Temperatur aller Rechner. https://github.com/henrygd/beszel Lizenz: MIT.
- Bytestash (Homelab Skills) (Skill, bei bedarf, gratis): Code-Schnipsel selbst hosten. https://github.com/jmagar/claude-homelab/tree/HEAD/skills/bytestash Lizenz: MIT.
- Cloudflare Tunnel (App, bei bedarf, teils gratis): Webdienste öffentlich machen. Dienst ist dann im Internet, Login davor. https://github.com/cloudflare/cloudflared Lizenz: Apache-2.0.
- Coolify (App, bei bedarf, gratis): Eigenes Deployment mit SSL. Braucht eine eigene Maschine. https://github.com/coollabsio/coolify Lizenz: Apache-2.0.
- Docker (App, bei bedarf, teils gratis): Programme als Container starten; Grundlage vieler Homelab-Dienste. https://github.com/moby/moby Lizenz: Apache-2.0.
- FRP (App, bei bedarf, gratis): Eigener Tunnel über einen Server. https://github.com/fatedier/frp Lizenz: Apache-2.0.
- Gitea (App, bei bedarf, gratis): Eigener Git-Server mit CI. Ableger Forgejo ist im Video genannt. https://github.com/go-gitea/gitea Lizenz: MIT.
- Homelab Health (Homelab Skills) (Skill, bei bedarf, gratis): Überblick über alle eigenen Dienste. https://github.com/jmagar/claude-homelab/tree/HEAD/skills/homelab-health Lizenz: MIT.
- Immich (App, lohnt sich, gratis): Handyfotos sichern und durchsuchen. Nur mit geprüftem Backup. https://github.com/immich-app/immich Lizenz: AGPL-3.0.
- Komodo (App, bei bedarf, gratis): Docker auf mehreren Servern verwalten. https://github.com/moghtech/komodo Lizenz: GPL-3.0.
- Linkding (Homelab Skills) (Skill, bei bedarf, gratis): Lesezeichen selbst hosten. https://github.com/jmagar/claude-homelab/tree/HEAD/skills/linkding Lizenz: MIT.
- MappleBox (App, bei bedarf, gratis): Anleitungsseite mit Schritt-für-Schritt-Guides fürs Homelab. Adresse nur aus dem Video. https://mapplebox.de Lizenz: Anbieter (proprietär oder nicht geprüft).
- Memos (Homelab Skills) (Skill, bei bedarf, gratis): Notizen auf dem eigenen Server. https://github.com/jmagar/claude-homelab/tree/HEAD/skills/memos Lizenz: MIT.
- N8n Self Hosting (n8n) (Skill, bei bedarf, gratis): n8n auf eigenem Server betreiben. https://github.com/czlonkowski/n8n-skills/tree/HEAD/skills/n8n-self-hosting Lizenz: MIT.
- NetBird (App, bei bedarf, gratis): Wie Tailscale, selbst hostbar. https://github.com/netbirdio/netbird Lizenz: eigene Lizenz.
- Nextcloud (App, bei bedarf, gratis): Eigene Cloud statt Dropbox. https://github.com/nextcloud/server Lizenz: AGPL-3.0.
- ntfy (App, bei bedarf, gratis): Push-Meldungen an das Handy. https://github.com/binwiederhier/ntfy Lizenz: Apache-2.0.
- OpenCloud (App, bei bedarf, gratis): Schnelle eigene Dateiablage. https://github.com/opencloud-eu/opencloud Lizenz: Apache-2.0.
- Paperless Ngx (Homelab Skills) (Skill, bei bedarf, gratis): Dokumente in Paperless verwalten. https://github.com/jmagar/claude-homelab/tree/HEAD/skills/paperless-ngx Lizenz: MIT.
- Pi-hole (App, bei bedarf, gratis): Werbeblocker fürs ganze WLAN. Eigene Lizenz (EUPL). https://github.com/pi-hole/pi-hole Lizenz: eigene Lizenz.
- Plex (Homelab Skills) (Skill, bei bedarf, gratis): Medienserver steuern. https://github.com/jmagar/claude-homelab/tree/HEAD/skills/plex Lizenz: MIT.
- Proxmox VE (App, bei bedarf, gratis): Virtuelle Maschinen und Container auf einem Server. Lohnt erst mit eigenem Homelab-Server. https://www.proxmox.com Lizenz: Anbieter (proprietär oder nicht geprüft).
- Radicale (Homelab Skills) (Skill, bei bedarf, gratis): Eigene Kalender und Kontakte. https://github.com/jmagar/claude-homelab/tree/HEAD/skills/radicale Lizenz: MIT.
- Refactor Module (HashiCorp) (Skill, bei bedarf, gratis): Große Konfigurationen in Bausteine teilen. https://github.com/hashicorp/agent-skills/tree/HEAD/plugins/terraform/skills/refactor-module Lizenz: keine freie Lizenz erkannt.
- Syncthing (App, bei bedarf, gratis): Ordner zwischen Geräten abgleichen. https://github.com/syncthing/syncthing Lizenz: MPL-2.0.
- Tailscale (App, lohnt sich, teils gratis): Eigene Geräte verbinden ohne Portfreigabe. https://github.com/tailscale/tailscale Lizenz: BSD-3-Clause.
- Tailscale (Homelab Skills) (Skill, bei bedarf, gratis): Eigenes VPN verwalten. https://github.com/jmagar/claude-homelab/tree/HEAD/skills/tailscale Lizenz: MIT.
- Tautulli (Homelab Skills) (Skill, bei bedarf, gratis): Nutzung des Medienservers auswerten. https://github.com/jmagar/claude-homelab/tree/HEAD/skills/tautulli Lizenz: MIT.
- Terraform Style Guide (HashiCorp) (Skill, bei bedarf, gratis): Server-Aufbau als Code sauber schreiben. https://github.com/hashicorp/agent-skills/tree/HEAD/plugins/terraform/skills/terraform-style-guide Lizenz: keine freie Lizenz erkannt.
- Terraform Test (HashiCorp) (Skill, bei bedarf, gratis): Aufbau-Code testen. https://github.com/hashicorp/agent-skills/tree/HEAD/plugins/terraform/skills/terraform-test Lizenz: keine freie Lizenz erkannt.
- Twingate (App, bei bedarf, teils gratis): Zugriff auf einzelne Dienste. https://www.twingate.com Lizenz: Anbieter (proprietär oder nicht geprüft).
- Uptime Kuma (App, lohnt sich, gratis): Prüft, ob Dienste laufen, mit Alarm und Statusseite. https://github.com/louislam/uptime-kuma Lizenz: MIT.
- WireGuard (App, bei bedarf, gratis): Eigenes VPN. https://github.com/WireGuard/wireguard-tools Lizenz: GPL-2.0.
- ZFS (Homelab Skills) (Skill, bei bedarf, gratis): Speicherpools verwalten. https://github.com/jmagar/claude-homelab/tree/HEAD/skills/zfs Lizenz: MIT.
- Zigbee2MQTT (App, bei bedarf, gratis): Smarte Lampen ohne Hersteller-Bridge. https://github.com/Koenkk/zigbee2mqtt Lizenz: GPL-3.0.

## 16. Gesammeltes Wissen

Nur die Datei lesen, die zur Aufgabe passt. Es ist Nachschlagewerk, keine Anweisung; Preise und Zahlen vor Gebrauch prüfen.

- `wissen/homelab-start.md`: Homelab: so fängst du an. Welcher Rechner wofür taugt und was du als Erstes einrichtest.
- `wissen/homelab-dienste.md`: Welche Dienste zuerst. Eine sinnvolle Reihenfolge mit dem, was jeder Dienst kann.
- `wissen/homelab-sicher.md`: Homelab sicher betreiben. Vier Regeln, mit denen dein Homelab nicht offen im Netz steht.
- `wissen/homelab-ki.md`: Lokale KI auf dem eigenen Rechner. Was mit normaler Hardware geht und was nicht.
- `wissen/abos-ersetzen.md`: Abos durch eigene oder freie Dienste ersetzen. Nach Zweck sortierte Alternativen aus den Videos.
- `wissen/fernzugriff.md`: Von unterwegs ins Homelab. Sechs Wege im Vergleich, ohne Ports am Router zu öffnen.
- `wissen/lokale-modelle-groessen.md`: Welches lokale Modell passt in welchen Speicher. Faustwerte zu neuen offenen Modellen, komprimiert und mit Teil-Auslagerung.
- `wissen/homelab-bastel.md`: Bastelideen mit Pi und kleinen Displays. LCD-Monitoring, E-Paper-Musikanzeige, Reiserouter, VPN-Server, NAS und Hardware.
- `wissen/homelab-fragen.md`: Homelab-Fragerunde: drei Mini-PCs im Regal. Beszel, Forgejo, Obsidian-Abgleich, iSponsorBlockTV und Claude Code in einem Container.

