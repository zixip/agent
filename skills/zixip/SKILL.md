---
name: zixip
description: Run a small business's online presence with the zixip CLI - publish a website from a folder, make short links and QR codes, read and add contacts, and manage products, stock and orders in a Zixip workspace. Use when the person wants a website live, a QR code for a flyer or menu, their leads, or their shop's orders, and the agent can run shell commands.
---

# Zixip from the command line

## Set up once

```bash
npm install -g https://github.com/zixip/sdk/tarball/main        # installs the `zixip` command (Node 20+)
zixip login                            # Zixip opens in the browser: the person picks the workspace, Allow
zixip whoami                           # the workspace, its plan and what's left
```

No key needed on a computer with a browser (every plan, Free included). On a server with no
browser, the person creates a key in Zixip → Integrations → AI apps and API keys and you set
`ZIXIP_API_KEY`; never print a key, put it in a web page or commit it.

## What to run

| The person wants               | Command                                                           |
| ------------------------------ | ----------------------------------------------------------------- |
| A website live                 | `zixip deploy ./site --site <slug>` → `https://<slug>.zixip.app`  |
| Go back to the last version    | `zixip sites rollback <slug>`                                     |
| A short link                   | `zixip links create <url> --name "<name>"`                        |
| Change where a printed QR goes | `zixip links set <link> <new url>`                                |
| The QR code file               | `zixip qr <link>` (SVG) or `zixip qr <link> --png`                |
| Their leads                    | `zixip contacts --q <text>`                                       |
| Add a contact                  | `zixip contacts add --email <email> --name "<name>"`              |
| Import a price list            | `zixip products import products.csv --dry-run`, then without it   |
| New orders                     | `zixip orders --status new`, then `zixip orders confirm <number>` |

Add `--json` to read results as data. `zixip --help` lists everything.

## Building the website

Start from the Zixip site kit (`npx skills add zixip/site-kit`): a responsive template, a theme
for the kind of business and free photos. Keep its contact form (`data-zixip-form` and
`<script src="/_zixip/sdk.js"></script>`): on a Zixip site, every message lands in the CRM.

## Rules

- Never invent facts: prices, hours, reviews and phone numbers come from the person.
- Ask before anything others will see or can't undo: publishing over a live site, confirming or
  cancelling orders, changing where a printed QR code goes.
- On the Free plan a site is a private preview until the workspace upgrades; `zixip whoami`
  shows the plan and the upgrade link.
