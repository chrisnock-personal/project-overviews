# Homelab dashboard

**One page for a home server: links to everything that runs on it, the health of the machine, its virtual machines, containers and backups, the services it runs, and the lights and heating at home.**

A small home lab soon has a dozen web pages to remember, one tool for the server, another for containers and a third for the house. This puts the everyday parts in one place, on a computer or a phone.

![The Infrastructure tab: what needs attention, host figures, disks, storage, certificates, virtual machines and containers](images/01-infrastructure.png)

*Screenshots use sample data.*

---

## At a glance

| | |
|---|---|
| **Bookmarks** | Links to your services in groups, with icons, search and an online check for each; a link can have a fallback address, and one switch uses the fallbacks everywhere; links can be shown in your order or A to Z |
| **Infrastructure** | A Proxmox server's processor, memory, disks and storage, with over-time charts, an estimate of when storage will be full, warning levels you can change and a strip at the top for what needs attention |
| **Virtual machines and containers** | Start, restart and stop them, read and export container logs, open a VM's console, see over-time history and whether a newer container image exists, and how fresh each VM's last backup is; LXC containers are listed but not changed; containers and certificates can be sorted, sections fold away, and Podman containers can be spread over several machines, and VMs over more than one Proxmox server |
| **Backups and automations** | One tab for scheduled jobs, each shown as OK, Failed, Missed or Not checked |
| **Services** | Read-only cards for Pi-hole, NZBGet, Sonarr and Radarr, Plex, Jellyfin, qBittorrent, Calibre, Music Assistant, Bindery, Speedtest Tracker and internet speed, plus a GitHub card with merges, pull requests and open issues, side by side, each with refresh and hide buttons; some draw a trend line of speed, downloads or library size over time, which you can switch off; an optional log of internet outages over 30 days; and a read-only check that two or more Pi-holes answer and agree |
| **Linux machines** | A read-only report card for machines that are not virtual machines, read over SSH, with trend lines of processor and memory use over the last day; an admin can send a wake packet to one that is not answering |
| **Host health** | A read-only health report copied from a monitoring machine, shown on the Infrastructure tab to signed-in people |
| **Alerts** | An optional push message, through ntfy, when a service stops answering and when it comes back, with a 30-day history and a strip naming what is not answering; a message when a drive fails its health check or runs hot; an optional once-a-day summary by ntfy of certificates ending, storage filling and services down, in your time zone |
| **What changed** | A short list of what stopped, started or failed since your last visit |
| **Action log** | Who did what, when, and how it ended |
| **Search** | Ctrl K (Cmd K on a Mac) finds virtual machines, containers, disks, storage, bookmarks and smart home devices |
| **Smart home** | A card per room from Home Assistant: temperatures, lights, heating, air conditioning, speakers and TVs; heating and air conditioning show as dials; read-only Home Assistant calendar events |
| **Sign-in** | The whole dashboard needs a signed-in person; Stay logged in keeps a device signed in |
| **Family** | Sign in with a PIN; a shared calendar with a month grid and day panel, and a chores list |
| **Clean-up** | A read-only list of old or unused images, volumes and containers across machines |
| **Certificates and errors** | Shows when each certificate runs out and when one changes; every error comes with the likely cause and one fix |
| **Phone and accessibility** | Can be added to a phone's home screen, with an offline screen; dark, light and high-contrast themes |
| **Settings** | For an admin: edit, reorder, back up and restore bookmarks, and people, chores, calendar and smart home data (leaving out secrets), change non-secret settings with checks and a reset, and set the tokens and passwords each service needs; some service addresses are suggested from your bookmarks |

---

## One page of links

![The Bookmarks tab: links in Home, Media and Infrastructure groups, each with an online check, and a list of background services](images/00-bookmarks.png)

<img src="images/00-bookmarks-phone.png" alt="The Bookmarks tab on a phone" width="300">

---

## Made to keep working

Disks, storage and fill forecasts cover every Proxmox server listed. Each source loads by itself. If one machine stops answering, the rest of the page still updates, and the last good figures stay on screen marked as old. Online checks run in the background, so opening the page never waits for them, and it takes two failures in a row before a service is shown as not answering.

---

## Backups you can believe

A job is only shown as OK when a result has actually been read. Virtual machine backups are read from Proxmox; other jobs report through a small status file that something on the network writes about once an hour. A job that is missing from the file, or a file that has gone stale, shows as **Not checked**.

![The Backups and automations tab, with one failed job and two not checked](images/02-backups.png)

![The Services tab: download, internet speed, Sonarr and Radarr and library cards with trend lines](images/03-services.png)

---

## Careful with the house

A Home Assistant token can do anything its owner can, so it stays on the server and never reaches the browser. Tokens and passwords set on the Settings tab are write-only: the page shows only Set or Not set, never the value. Saved ones are encrypted when the owner sets a key, and stored as they are otherwise, which the page says. The Proxmox and Home Assistant tokens have a Test button that checks them without saving. The dashboard offers a fixed set of actions, only on the items you list. The alarm, the weather and who is home can be seen but not changed.

---

## How it runs

One small Python service behind a web server such as nginx. It reads Proxmox through its API with a limited token, the container machines over SSH, and each service through its own API. Bookmarks and the smart home list are plain files next to the app; settings sit in a small database and tokens in a separate, private file.

---

## Status

Running at home since December 2026. Extra Proxmox servers can be added: their VMs can be listed, started and stopped, and their disks and storage are shown. Some details still come from the main one only. It is meant for a home network, not the internet: every tab is behind the sign-in, but a PIN is light protection.
