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

Stand 2026-12-24. Fremde Werkzeuge, nur verlinkt. Rechte bei den Anbietern.

- Apache Guacamole (App, bei bedarf, gratis): Remote-Desktop im Browser. https://github.com/apache/guacamole-server Lizenz: Apache-2.0.
- Beszel (App, lohnt sich, gratis): CPU, Speicher, Platte und Temperatur aller Rechner. https://github.com/henrygd/beszel Lizenz: MIT.
- Cloudflare Tunnel (App, bei bedarf, teils gratis): Webdienste öffentlich machen. Dienst ist dann im Internet, Login davor. https://github.com/cloudflare/cloudflared Lizenz: Apache-2.0.
- Coolify (App, bei bedarf, gratis): Eigenes Deployment mit SSL. Braucht eine eigene Maschine. https://github.com/coollabsio/coolify Lizenz: Apache-2.0.
- Docker (App, bei bedarf, teils gratis): Programme als Container starten; Grundlage vieler Homelab-Dienste. https://github.com/moby/moby Lizenz: Apache-2.0.
- FRP (App, bei bedarf, gratis): Eigener Tunnel über einen Server. https://github.com/fatedier/frp Lizenz: Apache-2.0.
- Gitea (App, bei bedarf, gratis): Eigener Git-Server mit CI. Ableger Forgejo ist im Video genannt. https://github.com/go-gitea/gitea Lizenz: MIT.
- Immich (App, lohnt sich, gratis): Handyfotos sichern und durchsuchen. Nur mit geprüftem Backup. https://github.com/immich-app/immich Lizenz: AGPL-3.0.
- Komodo (App, bei bedarf, gratis): Docker auf mehreren Servern verwalten. https://github.com/moghtech/komodo Lizenz: GPL-3.0.
- MappleBox (App, bei bedarf, gratis): Anleitungsseite mit Schritt-für-Schritt-Guides fürs Homelab. Adresse nur aus dem Video. https://mapplebox.de Lizenz: Anbieter (proprietär oder nicht geprüft).
- NetBird (App, bei bedarf, gratis): Wie Tailscale, selbst hostbar. https://github.com/netbirdio/netbird Lizenz: eigene Lizenz.
- Nextcloud (App, bei bedarf, gratis): Eigene Cloud statt Dropbox. https://github.com/nextcloud/server Lizenz: AGPL-3.0.
- ntfy (App, bei bedarf, gratis): Push-Meldungen an das Handy. https://github.com/binwiederhier/ntfy Lizenz: Apache-2.0.
- OpenCloud (App, bei bedarf, gratis): Schnelle eigene Dateiablage. https://github.com/opencloud-eu/opencloud Lizenz: Apache-2.0.
- Pi-hole (App, bei bedarf, gratis): Werbeblocker fürs ganze WLAN. Eigene Lizenz (EUPL). https://github.com/pi-hole/pi-hole Lizenz: eigene Lizenz.
- Proxmox VE (App, bei bedarf, gratis): Virtuelle Maschinen und Container auf einem Server. Lohnt erst mit eigenem Homelab-Server. https://www.proxmox.com Lizenz: Anbieter (proprietär oder nicht geprüft).
- Syncthing (App, bei bedarf, gratis): Ordner zwischen Geräten abgleichen. https://github.com/syncthing/syncthing Lizenz: MPL-2.0.
- Tailscale (App, lohnt sich, teils gratis): Eigene Geräte verbinden ohne Portfreigabe. https://github.com/tailscale/tailscale Lizenz: BSD-3-Clause.
- Twingate (App, bei bedarf, teils gratis): Zugriff auf einzelne Dienste. https://www.twingate.com Lizenz: Anbieter (proprietär oder nicht geprüft).
- Uptime Kuma (App, lohnt sich, gratis): Prüft, ob Dienste laufen, mit Alarm und Statusseite. https://github.com/louislam/uptime-kuma Lizenz: MIT.
- WireGuard (App, bei bedarf, gratis): Eigenes VPN. https://github.com/WireGuard/wireguard-tools Lizenz: GPL-2.0.
- Zigbee2MQTT (App, bei bedarf, gratis): Smarte Lampen ohne Hersteller-Bridge. https://github.com/Koenkk/zigbee2mqtt Lizenz: GPL-3.0.
