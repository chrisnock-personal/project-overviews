# Homelab dashboard

**One page for a home server: links to everything that runs on it, the health of the machine, its virtual machines and containers, and the lights and heating at home.**

A small home lab soon has a dozen web pages to remember, one tool for the server, another for containers and a third for the house. This puts the everyday parts in one place, on a computer or a phone.

---

## At a glance

| | |
|---|---|
| **Bookmarks** | Links to your services in groups, with icons, search and an online check for each; a link can have a fallback address, and one switch uses the fallbacks everywhere |
| **Infrastructure** | A Proxmox server's processor, memory, disks and storage, with over-time charts and a strip at the top for what needs attention |
| **Virtual machines and containers** | Start, restart and stop them, read and export container logs, see how fresh each VM's last backup is; Podman containers can be spread over several machines |
| **Smart home** | A card per room from Home Assistant: temperatures, lights, heating, air conditioning, speakers and TVs |
| **Family** | Sign in with a PIN; a shared calendar with a month grid and day panel, and a chores list |
| **Clean-up** | A read-only list of old or unused images, volumes and containers across machines |
| **Certificates and errors** | Shows when each certificate runs out and when one changes; every error comes with the likely cause and one fix |
| **Settings** | For an admin: edit, reorder, back up and restore bookmarks, change non-secret settings with checks and a reset, and set the Proxmox and Home Assistant tokens |

---

## Made to keep working

Each source loads by itself. If one machine stops answering, the rest of the page still updates, and the last good figures stay on screen marked as old. Online checks run in the background, so opening the page never waits for them, and it takes two failures in a row before a service is shown as not answering.

---

## Careful with the house

A Home Assistant token can do anything its owner can, so it stays on the server and never reaches the browser. Tokens set on the Settings tab are write-only: the page shows only Set or Not set and who changed it, never the value, and a Test button checks a token without saving it. The dashboard offers a fixed set of actions, only on the items you list. The alarm, the weather and who is home can be seen but not changed.

---

## How it runs

One small Python service behind a web server such as nginx. It reads Proxmox through its API with a limited token, and the container machines over SSH. Bookmarks and the smart home list are plain files next to the app; settings sit in a small database and tokens in a separate, private file.

---

## Status

Running at home since December 2026, on one Proxmox server. It is meant for a home network, not the internet.
