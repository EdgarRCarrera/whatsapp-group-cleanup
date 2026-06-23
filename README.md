# whatsapp-group-cleanup

A Claude skill that automates the bulk removal of all members from a WhatsApp group, then deletes the group — saving hours of repetitive manual clicking.

## The Problem

WhatsApp doesn't provide a way to bulk-remove members or delete a group with participants in it. If you run online courses, communities, or project groups, closing a cohort means clicking through every participant individually: tap member → tap options → tap "Remove" → confirm. For a group of 50–200 people, this takes anywhere from 30 minutes to 2+ hours.

## The Solution

This skill gives Claude the ability to open WhatsApp Web, navigate to any group, and remove every member automatically — one by one, without you having to do anything. Once the group is empty, it deletes it.

**Inspired by a real case** shared by Mateus Ruzzarín: a philosophy instructor who used Claude's computer use capabilities to dissolve his course WhatsApp groups at the end of each cohort.

## How It Works

The skill uses two possible execution paths, choosing the best available option:

1. **Claude in Chrome MCP** (preferred) — uses DOM-level browser automation. Faster, cheaper on API tokens, more reliable.
2. **computer-use MCP** (fallback) — uses screenshot-based desktop automation. Works without the Chrome extension.

The skill handles edge cases like QR code prompts, rate limiting, non-removable admins, and lazy-loaded member lists.

## Safety: manual invocation + double confirmation

Because removing members and deleting a group is **irreversible**, the skill is built to be safe:

- **Manual-only (`disable-model-invocation: true`)** — Claude never triggers it automatically. You run it explicitly with `/whatsapp-group-cleanup`.
- **Two confirmation gates** — not one per member. Claude pauses **once before starting** (showing how many members it will remove) and **once before deleting the group**. Between those two gates it removes everyone sequentially and automatically, with no prompts per member — so dissolving a group of up to ~2000 people still runs hands-free.

## Requirements

- **Claude with computer-use or Claude in Chrome MCP** — this skill requires one of these to control the browser or desktop
- **Group admin rights** — you must be an admin of the group you want to clean up
- **WhatsApp Web** accessible at https://web.whatsapp.com (or WhatsApp Desktop installed)

## Installation

This is a `.skill` file for [Claude Cowork](https://www.anthropic.com) or Claude Code with skills support.

1. Download `whatsapp-group-cleanup.skill`
2. In Claude Cowork: go to **Settings → Capabilities → Skills** and install the `.skill` file
3. In Claude Code: place the skill folder in your skills directory

## Usage

Invoke it manually with the group name as the argument:

```
/whatsapp-group-cleanup Filosofía 2024 - Cohorte 3
```

You can also describe what you need in natural language and then run the command:

```
Elimina a todos los miembros del grupo 'Filosofía 2024 - Cohorte 3' y borra el grupo.
```

```
I need to close my WhatsApp group called 'March Bootcamp'. Remove everyone and delete it.
```

```
Vacía el grupo de WhatsApp de mi último curso y luego bórralo.
```

Claude will:
1. Open WhatsApp Web
2. Find the specified group
3. **Ask you to confirm** 