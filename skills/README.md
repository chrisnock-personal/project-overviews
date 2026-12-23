# Agent skills

**Ready-made instructions that teach an AI assistant to do a specific job well, mostly around phone calls, networks and Linux servers.**

An assistant often knows the theory but skips steps, guesses, or changes things it should only look at. A skill is a folder with written instructions, sometimes with a small script, that the assistant loads when a task matches. These use the open [Agent Skills](https://agentskills.io) `SKILL.md` format, so they work with Claude Code, Codex, Cursor and other assistants that read it.

## What's in the collection

| Skill | What it helps with |
|---|---|
| SIP troubleshooting | Calls that fail, drop or sound bad, including one-way audio, codec, packet loss and address problems found in a packet capture |
| Keypad tone troubleshooting | Key presses that are lost, ignored or doubled, such as a phone menu that does nothing when you press 1 |
| MTU black hole finder | Connections where small requests work and large ones hang, on VPNs and container networks |
| Clean squash merge | Merging a GitHub pull request only when its checks pass, with a clean commit message |
| Local CI run | Running a repository's automated checks on your own machine when GitHub Actions is unavailable, and saying what could not be run |
| Safe Linux patching | What updates a server needs, whether it needs a restart, and how to apply them with a way back |

## How they're built

- Scripts need nothing beyond Python's standard library or bash and the usual system tools.
- Diagnosis comes first: the network probe and the patch report only read, and recommend changes rather than making them.
- The scripts have tests that run offline.

## Get them

The skills are in the [public skills repo](https://github.com/chrisnock-personal/skills): copy a skill's folder into your assistant's skills folder. Skills that drive one particular tool live with that tool instead, for example in [wanshape](../wanshape/README.md) and [Skyfarer](../skyfarer/README.md).
