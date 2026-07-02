# Pax — Manager Assistant Plugin

A Claude Code plugin for managing engineering tasks, OKRs, and weekly summaries via natural language. Pax talks to the [Managely](https://github.com/linkedin-managed/lls-itm-managely) server API running on `viagniho-ld1.linkedin.biz:3737`.

---

## Plugin vs App Architecture

This plugin and the Managely app live in separate repos:

| | **Managely** ([source](https://github.com/linkedin-managed/lls-itm-managely)) | **Pax plugin** (this repo, `crew-423/pax/`) |
|---|---|---|
| **What** | Express server + SQLite DB + browser UI | Claude Code skills (`/pax:chat`, `/pax:summarize-tracker`) |
| **Runs where** | Persistently on `viagniho-ld1` rdev | Locally inside each user's Claude Code session |
| **Contains** | API endpoints, database schema, frontend HTML/JS | Skill markdown files that tell Claude how to call the API |

They are separated because:
- **Managely** is a shared server — one instance serves the whole team. Only the server admin needs to clone it.
- **This plugin** is the Claude Code interface — team members install it via the plugin marketplace without cloning Managely or managing any files. Plugin updates are distributed automatically through `linkedin-plugin-sandbox`.

When updating skills, edit the files under `crew-423/pax/skills/` and bump the version in `crew-423/pax/.claude-plugin/plugin.json`. Team members pick up changes via `claude plugin update pax@linkedin-plugin-sandbox`.

---

## Install (one-time)

```bash
# In Claude Code, run:
/plugin marketplace add linkedin-multiproduct/linkedin-plugin-sandbox
claude plugin install pax@linkedin-plugin-sandbox
/reload-plugins
```

> **Workaround:** If the marketplace add fails, clone the repo manually and then register it:
> ```bash
> rm -rf ~/.claude/plugins/marketplaces/linkedin-multiproduct-linkedin-plugin-sandbox
> git clone git@github.com:linkedin-multiproduct/linkedin-plugin-sandbox.git \
>   ~/.claude/plugins/marketplaces/linkedin-multiproduct-linkedin-plugin-sandbox
> claude plugin marketplace add linkedin-multiproduct/linkedin-plugin-sandbox
> claude plugin install pax@linkedin-plugin-sandbox
> /reload-plugins
> ```

### Updating

```bash
claude plugin update pax@linkedin-plugin-sandbox
/reload-plugins
```

---

## Available Skills

### `/pax:chat` — Task management via natural language

Query, create, update, and track tasks with Jira sync.

```
/pax:chat what are the open tickets?
/pax:chat what is Zicheng working on?
/pax:chat list all blocked tasks
/pax:chat create a P1 request: "Dashboard investigation" assigned to Alice
/pax:chat mark the API design task as Blocked
/pax:chat add an update to the migration task: "PR merged, pending deploy"
```

### `/pax:summarize-tracker` — Auto-generate weekly summaries

Fetches recent updates and Jira activity for all active OKRs, composes bullet-point summaries, and posts them to the tracker.

```
/pax:summarize-tracker
```

---

## Prerequisites

- You can reach `viagniho-ld1.linkedin.biz` on the corp network
- Claude Code (`claude`) is installed
- The Managely server is running on `viagniho-ld1:3737`

## Browser UI

The full web UI is available at: `http://viagniho-ld1.linkedin.biz:3737`

## Development

For server-side changes (API, database, UI), see the [Managely repo](https://github.com/linkedin-managed/lls-itm-managely).
