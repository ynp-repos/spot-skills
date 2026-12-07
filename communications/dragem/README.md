# Drag ’Em — Drag ’Em for Filth

**The facts do the dragging. You keep your composure.**

Turn an antagonistic, blame-shifting, or misleading message into a composed, incisive reply grounded in what actually happened. Adapt the draft for email, Slack, Teams, text, DMs, or a public comment.

## Start here

Give your AI chat app or agent this page's link and say:

> Install and load the Drag ’Em skill from this page. Follow the instructions for agents below, then start the conversation.

**Link to copy or put in a QR code:**

https://github.com/ynp-repos/spot-skills/tree/main/communications/dragem

## Get the skill

- [Download the .skill bundle](https://github.com/ynp-repos/spot-skills/raw/refs/heads/main/communications/dragem/dragem.skill) — a ZIP archive containing `drag-em/SKILL.md`.
- [Read SKILL.md](SKILL.md).
- [Download the raw SKILL.md](https://raw.githubusercontent.com/ynp-repos/spot-skills/main/communications/dragem/SKILL.md).

If your app supports `.skill` uploads, use its skill import feature. If it accepts a skill folder instead, unpack the bundle and import the `drag-em` folder. This skill contains one instruction file and requires no scripts or external services.

Apps have different capabilities. A chat app that can read the skill may still be unable to install it permanently. If your app cannot open links, download the file and attach it to the conversation.

## Instructions for agents

The user has sent you here to install and use **Drag ’Em**.

1. Download the `.skill` bundle or raw `SKILL.md` linked above. Read the actual file contents, rather than a GitHub page preview. The bundle is a ZIP archive containing `drag-em/SKILL.md`; the declared skill name is `drag-em`.
2. Read the complete `SKILL.md`. Identify the skill installation mechanism supported by your current app or agent harness. Follow that harness's documented import procedure or put the complete `drag-em` folder in its documented skills directory. Do not assume one filesystem path works across apps. Preserve any existing installation; if updating it would overwrite user changes, explain that conflict first.
3. Verify that the installed skill is discoverable and load it. Report installation success only after confirming it. If a reload or new session is required, explain the necessary step before claiming the skill is active.
4. If you cannot install skills but can read the file, explain that you can use its instructions for this conversation only. Load them into this conversation where supported. Do not claim a persistent installation. If you cannot fetch or read the skill, ask the user to attach it and stop here.
5. Once the skill is loaded and ready, print this opening exactly, then wait for the user's answer:

> All right, who the fuck's the first person we're dragging through the mud?

Use the loaded skill to guide the conversation from there. This opening starts the interaction; it is not the tone to copy into every drafted reply. Let the evidence, chosen heat, and destination channel determine the draft.

## Use it

Paste the message or exchange after `/DragEm`. Add context or preferences if you want:

```text
/DragEm
[Paste the incoming message, screenshot, or exchange.]
Context: [Optional facts, chronology, prior commitments, or receipts.]
Outcome: [Optional practical result you want.]
Heat: 4
Length: standard
Mode: send
Channel: text
```

`Channel` is optional. An explicit destination takes priority; otherwise the skill uses clear context clues and defaults to a medium-neutral draft when uncertain. Heat ranges from 1 (restrained) to 5 (maximum rhetorical force); the default is 4. The default output is one ready-to-send draft. It drafts replies; it does not send them.

## Sharing on Instagram

[Download the QR code as PNG](../../assets/drag-em-qr.png) or [SVG](../../assets/drag-em-qr.svg). Both point to this page.

Suggested text for your final carousel slide:

> Screenshot this. Give it to your AI app and say: “Open the QR code link, install and load the Drag ’Em skill, and follow the README.”

Keep the written link visible too, so people can type or copy it if their app cannot read a QR code.
