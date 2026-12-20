# Parley

**An IP intercom for crews who talk while they work: talk groups and direct calls in a web browser, with live transcripts, group chat and call recording.** It runs as a handful of containers on one server, and the people using it need nothing but a browser.

Live productions, events and operations rooms run on talkback. The director talks to the cameras, the floor manager to the producer, everyone to everyone when it matters. Dedicated intercom hardware does this well and costs accordingly; a conference bridge is cheap but has no idea who should hear whom. Parley sits between the two. Each person logs in from any browser (a desk PC, a laptop, an iPad), sees the groups they belong to and the people they can call, and joins as many groups at once as their job needs. What was said in a group is written down as it's said, typed messages sit beside it, and calls can be recorded to a compliance recorder.

Source code: [github.com/chrisnock-personal/parley](https://github.com/chrisnock-personal/parley) · latest release: [v0.4.1](https://github.com/chrisnock-personal/parley/releases/tag/v0.4.1)

![Parley in use: the Floor Manager is in the Production group while the Director talks. Its conversation mixes what was said with what was typed, and the Studio Floor transcript can be read without joining](images/01-hero.png)

*The Floor Manager (extension 2007) during a countdown. Production is joined and recorded, the Director is talking (the ring round the Director's avatar), and the conversation mixes what people said with what they typed. Studio Floor and All Call are favourites, so they stay open even though they aren't joined.*

---

## At a glance

| | |
|---|---|
| **Talk groups** | Open-mic, push-to-talk or listen-only (paging) groups, as many joined at once as you like, each with its own talk, listen and volume controls; who's in each group and who's talking, before you join |
| **Direct intercom** | Press a key and the other person's intercom answers by itself; hold and resume; call anyone in the directory |
| **Conversation** | Live per-speaker transcripts and typed group chat, in one timeline, readable without joining; typed messages read aloud if you want them; kept as long as each group needs, searchable, with an AI summary of each shift |
| **Recording** | SIP-REC (RFC 7866) to any compliance recorder, per person, with participant metadata; a REC tag wherever it applies |
| **Admin console** | Live registrations and calls, remote mute, groups, people and their keys, conversation search and export, recording, retention and archive settings, health, audit log, database backups |
| **Network** | Its own SIP core in TypeScript, media anchored for routed networks, WebRTC bridged to plain RTP, HTTPS and SIP digest authentication, and SIP over TLS with SRTP for desk phones |

---

## Talk groups

A group is a party line: everyone in it hears everyone else who's talking. Groups are open mic (talk freely, mute when you need to) or push to talk (hold the big button). You can be in several at once, the way a floor manager listens to Production and Studio Floor together, and each group has its own talk button, listen mute and volume, so one noisy group can be turned down without leaving it.

Each group shows who's in it right now and who's talking, whether or not you've joined, so you can see where the conversation is before you walk into it. Star a group to keep it open as a full card; the rest fold into small tiles until you need them. Click anyone's avatar to see who they are, whether they're online or talking, which of your groups they're in, and to call them.

![A person card opened from the Production group: the Director, online and talking, in Production, with a button to call them](images/02-person-card.png)

Muting and push-to-talk happen in your own browser, so pressing the button takes effect at once, with no signalling round trip and nothing for the server to get wrong.

A group can also be **listen only**, for paging: an administrator marks who talks in it (the Director and the Producer, say), and everyone else listens. When one of the talkers is in the group, every listener's client joins it by itself, with no microphone and nothing sent, and leaves again when the talkers have gone. A listener who leaves during a page isn't pulled back in until the next one.

---

## Direct intercom

The intercom panel holds your keys: one per person you call often. Press a key and the other person's intercom answers by itself, so you're talking straight away, the way a studio intercom works. It's a real call: either side can put it on hold and resume it. Anyone not on your keys can be called from the directory.

![A direct call from the Director, answered automatically: connected for 7 seconds, recorded, with mic, hold and hang-up controls](images/03-direct-call.png)

---

## Read what was said

Switch on transcription for a group and everything said in it is written down as it's said, attributed to the person who said it. Switch on chat and members can type to the group as well: for the things you'd rather not say over the air, or that need to stay on screen ("running order change", "second guest is in reception"). With both on, spoken and typed lines share one timeline, each marked *said* or *typed*, and a filter shows just one kind.

Both are readable by anyone with the group, joined or not, so someone walking back to their desk can catch up on what they missed without listening to it again. A *new* marker shows where there's something unread.

For people whose eyes are busy, a group's typed messages can be **read aloud**. Each person switches it on per group, and it follows them to whichever device they log in on. It only reads groups you've joined, never your own messages and never what was said before you joined. Messages are queued so they don't talk over each other, the group's audio dips to 30% while one is read, and reading waits while you're holding Push To Talk. It uses the browser's own voice; voice, speed and volume are set per device.

![Read aloud on in Production: the Producer's message is being read, one more waits, with Skip and Stop; beside it, the read-aloud settings in the profile menu](images/04b-read-aloud.png)

*The Producer's typed message being read (outlined), the Director's waiting, and the group's read-aloud settings in the profile menu: voice, speed, volume, and whether to say who sent it, turn the group down, and wait while you talk.*

![The Production conversation with spoken and typed lines, and Studio Floor's transcript read without joining](images/04-conversation.png)

Transcription runs on your own server with whisper.cpp, sharing one GPU (or CPU) speech model. It listens to each member's own voice, so lines are attributed correctly even when two people talk over each other, and it never sends silence or a muted microphone. A pitch check keeps music, tones and other held notes out of both the transcript and the "who's talking" ring. In these runs each member's audio reached the transcriber within about 60 ms of them joining. When these screenshots were taken it sometimes lost the first word of an utterance ("Standby everyone" came out as "and by everyone"); that was fixed in v0.1.0, which gives whisper a moment of silence before each line.


### How long it's kept, and a summary of each shift

Transcripts and chat are a working aid for catching up, not the official record (that's what recording is for), so they don't pile up forever. Each group keeps them for the number of days set in the console, for its own number of days, or not at all: lines from a group set to *don't keep* still show live, then go after 15 minutes. Before anything is deleted it can be archived, one dated file per group per day, kept on the server or copied to another one, and nothing is deleted until the archive has been written.

At the end of each shift (the start times, and names such as Day and Night, are set in the console), every group that had anything said or typed gets a short summary, written by a language model running on the same server, so nothing leaves it. The newest summary sits at the top of the group's conversation, so someone coming on shift can read what happened before scrolling back through it; earlier shifts are a click away, and summaries are kept for a year, long after the lines themselves.

![The Production card with the conversation open: the Day shift's summary so far, and the earlier Night shift's summary, above the spoken and typed lines](images/04c-shift-summary.png)

*Production after two runs with the demo crew, summarised by qwen2.5:7b on the same PC. The Night summary was made by itself when that shift ended, from ten lines (seven spoken, three typed); the Day one is the shift so far, from seven. They get the facts right but not every detail: Night turned "the package" that moved after the interview into "the intro package", and Day left out the typed note that the chef was in the studio. It's an aid for catching up, so the lines stay beneath it.*
---

## Recording

Turn on recording for a person and every call they make, direct or group, is recorded by any SIP-REC compliance recorder (RFC 7865/7866). Parley takes a copy of the media from its media relay, so nothing is added to the call's audio path, and the recorder gets one labelled stream per party plus metadata saying who they are. Recording fails open: if the recorder can't be reached, the call goes ahead unrecorded and the failure is logged.

Everyone can see it happening. A **REC** tag shows in the top bar when your calls are recorded, on a direct call while it's being recorded, and on a group while anyone in it is.

![A Parley group call as received by CallNest, a SIP-REC recorder: the Director's leg into Production, 46 seconds, complete with no packet loss](images/05-recording.png)

*The Director's leg into Production, recorded live by CallNest, another of my projects. The participants come from Parley's metadata, and each party is on its own channel.*

---

## Desk, laptop, iPad, phone

The client is a web page: nothing to install, and a person's groups and keys follow them to whichever device they log in on. It has two looks, a graphite **Panel** theme and a warmer, rounder **Warm** one. The microphone and speakers are chosen per device in the profile menu, with a level bar and a test sound, and a change moves calls already in progress (on an iPad or iPhone the output is chosen in Control Centre instead). At a desk, keyboard shortcuts cover the lot: a key per group (tap to join, hold to talk), F-keys for intercom keys, Space to talk to every joined group and M to mute; each shows as a keycap on the screen and can be changed per device. The groups you're in can be saved as a named **preset**, such as "Show", and joined again in one go. A listen-only feed such as programme sound can be marked as a **feed group**: it drops to 30% while anyone in another of your groups is talking, then comes back.

![The same screen in the Warm theme](images/06-warm-theme.png)

On a phone the cards stack into one column, and a group's conversation opens full screen.

![On a phone: keys and groups, a joined group with push to talk, and the Production conversation full screen](images/10-phone.png)

*Keys and groups, a joined group with push to talk, and the Production conversation full screen, at 390 px wide.*

---

## The admin console

Administrators run Parley from a separate console with a sidebar: **Live**, **People**, **Groups** and **Conversations**, and for admins **Settings**, **Health**, **Audit** and **Backups**. **Live** shows what's happening right now, straight from the SIP core's own state: who's online, each group in use with who's in it and who's talking, direct calls, and what's being recorded.

![The console's Live page: 5 of 10 people online, Production in use with the Director talking, a direct call between the two cameras, one call being recorded](images/07-console-live.png)

From Live, an editor or admin can open a group's people and **mute** anyone in it. The server stops forwarding their audio, so nobody hears them and nothing is transcribed, while they still hear the group and their card tells them they've been muted. The mute holds if they leave and rejoin, until someone unmutes them, and it's in the audit log. A group can also have **moderators**, chosen on the Groups page, who mute people from their own client; any moderator of the group can lift a mute, the Director's included, but a moderator's Mute never replaces a mute someone else already set. From Live, "mute everyone but…" silences a whole group except the named people, and one Undo puts everyone back as they were.

**People** is everyone with a login, in a list you can search, showing their groups, intercom keys, whether they're online and whether they're recorded. Pick someone to change their name or extension, whether they can log in and whether their calls are recorded, which groups they have and which people they can call with one press, or to reset their password.

![The People page with the Floor Manager selected: can log in and record calls switched on, three groups and three intercom keys](images/08-console-people.png)

**Groups** works the same way: each group with how people talk in it (open mic, push to talk), whether it's transcribed or has chat and how long that's kept, how many people have it and how many are in it now. The selected group shows who has it, so a group can be given to several people in one place, and who's in it at the moment.

![The Groups page with Production selected: open mic, transcribed and with chat, five people who have it, two in it now](images/09-console-group.png)

**Conversations** searches everything still kept, across all groups, by group, person, time and words, with the matches highlighted. The results export as text or CSV (each export is in the audit log), and the shift summaries for the same dates sit beside them, with a button to summarise the current shift so far.

![The Conversations page: Production's lines containing "guest" since 22:00, said and typed, with the Day and Night shift summaries beside them](images/09c-console-conversations.png)

**Settings** holds the recording server, how long transcripts and chat are kept, where they're archived, the shift times for summaries, a public key that backups and archives are encrypted to, and the HTTPS certificate: Parley's own, or one from your company's certificate authority, uploaded there and served within seconds. **Audit** is a searchable, plain-language history ("Floor Manager: record calls turned on", "Joined Production") filtered by time, person, kind of event and subject, and exportable as CSV. **Health** shows the server's load, the database, whether the SIP core is up, and each container's logs. **Backups** downloads and restores database backups, runs maintenance, and purges or archives old rows. Console users are viewers, editors or admins, and actions they can't take are greyed out with the reason. Everyone, the first admin included, has to replace the password they were given before the console will do anything else.

![The Health page: host load, database size, SIP core up, table sizes and the SIP core's log](images/09b-console-health.png)

---

## Built for real networks

Parley's SIP core is its own code, written in TypeScript on the drachtio SIP engine, not a general-purpose PBX configured into shape. It handles registration, direct calls and group calls, and authenticates every registration and every call with SIP digest authentication, checking the caller is who they say they are. Around it, the browser-facing API is the only way in (the internal APIs need a token), the one container that can read the other containers' logs can do nothing else, the API tokens it holds for desk stations are stored encrypted, an archive server's SSH host key is pinned the first time Parley connects, and backups and archives can be encrypted to a key the server itself doesn't have.

Media goes through rtpengine, so calls work across routed networks and subnets where devices can't reach each other directly, and it bridges the browsers' encrypted WebRTC audio to plain RTP for the group mixer (FreeSWITCH's conference module, used purely as a mixer). The browser side runs over HTTPS with Parley's own local certificate authority, which a device trusts once, iPads included, or with your own certificate.

---

## How it runs

Eight containers under Podman (or Docker) Compose on one Linux host: the SIP core, rtpengine, FreeSWITCH, the transcriber, the API with PostgreSQL (a remote database can be reached over TLS, and its certificate is checked), nginx serving the console and the client over HTTP and HTTPS, and a small log reader for the Health page. Transcription uses a whisper.cpp server and shift summaries an Ollama model, both of which can be shared with other services on the same machine.

---

## Status

Parley is a working prototype in active development. Every feature shown here was exercised for this page with real calls: a browser client logged in as the Floor Manager, four scripted crew members speaking into the groups, and recordings going to a real SIP-REC recorder. Features are tested by hand and with scripted SIP calls as they are built. Every push runs a secret scan over the whole history, a dependency audit, a typecheck, and unit tests for the backend and the client. Saved presets and feed groups are in, and the database link and the internal APIs can already use TLS. Since then, desk phones can use SIP over TLS on port 5061 with mandatory SRTP, and a Stream Deck can join and leave groups, apply presets and talk through Bitfocus Companion, using a scoped token an admin issues. Neither has been tried yet with a real desk phone or Stream Deck. Repeated wrong passwords are now slowed or locked out, for browser logins and SIP registrations alike.
