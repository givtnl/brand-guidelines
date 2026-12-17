# Givt brand guidelines

Help your AI assistant write like Givt—right tone, right words, right positioning—whether you're drafting app copy, a campaign, or a newsletter.

This repo is a **plugin** you install in **Cursor** or **Claude Code**. After install, the assistant can use Givt's brand compass, tone of voice, and email patterns automatically when you ask it to write or review text.

**Included today:** messaging and copy (positioning, tone, terminology, emails), plus design rules for colours, typography and components.  
**Not included yet:** logos (will be added when those assets exist).

---

## What you get

| Skill | What it helps with | Example ask |
|-------|-------------------|-------------|
| **Tone of voice** | UI text, marketing, CTAs, Give vs donate, NL/DE/ES wording | “Review this button label for Givt tone.” |
| **Brand compass** | Positioning, pitches, campaigns, org vs giver messaging | “How should we frame this feature for charities?” |
| **Write email** | Newsletters, announcements, subject lines | “Draft a giver newsletter intro in Givt voice.” |
| **Givt design rules** | Colours, typography and components in Givt UI code | “Build this form with the Givt design rules.” |

Skills usually kick in when your request is about copy, brand, or email. You can also invoke them directly (see [How to use after install](#how-to-use-after-install)).

---

## Choose your tool

| If you use… | Go to |
|-------------|--------|
| **Cursor** (IDE) | [Install in Cursor](#install-in-cursor) |
| **Claude Code** (terminal / Claude desktop coding) | [Install in Claude Code](#install-in-claude-code) |

**Givt team admins** who want everyone to get the plugin automatically: [For team admins](#for-team-admins-cursor).

---

## Install in Cursor

### For most people (plugin already on your team marketplace)

Your admin may have already added this plugin for the whole company. Check first:

1. Open **Cursor**.
2. Open **Customize** in the sidebar (or **Settings → Customize**).
3. Look for **Givt brand** or plugins from your **team marketplace**.
4. If it’s listed, click **Install** (or it may already be installed as Required).

You’re done. Try: *“Write a short hero line for the website in Givt tone of voice.”*

### If you don’t see it yet (install yourself from GitHub)

You need access to the `givtnl/brand-guidelines` repository on GitHub.

1. Open **Cursor**.
2. Go to **Customize** in the sidebar.
3. Under **Skills** or **Plugins**, add skills from this repo—or ask your admin to import the repo as a [team marketplace](#for-team-admins-cursor) (easiest for everyone).

**Manual install (one project):** copy the skill folders into your project:

```text
your-project/.cursor/skills/tone-of-voice/
your-project/.cursor/skills/brand-compass/
your-project/.cursor/skills/write-email/
your-project/.cursor/skills/givt-design-rules/
```

Copy from this repo’s `skills/` folder. Restart or reload Cursor if skills don’t appear.

### Requirements

- Cursor installed ([cursor.com](https://cursor.com))
- For **team-wide** install: Cursor **Teams** or **Enterprise** and an admin who can import the marketplace

---

## Install in Claude Code

### Step 1 — Open Claude Code

Use the Claude Code app or terminal where you run `claude` for coding tasks.

### Step 2 — Add the Givt marketplace

In the Claude chat, type:

```text
/plugin marketplace add givtnl/brand-guidelines
```

If the repo is private, you must be logged into GitHub with access to `givtnl/brand-guidelines`. Claude will ask you to confirm adding the marketplace.

### Step 3 — Install the plugin

```text
/plugin install givt-brand@givt-brand-marketplace
```

### Step 4 — Confirm it worked

```text
/plugin
```

You should see **givt-brand** listed. Try:

```text
/givt-brand:tone-of-voice
```

Or ask in natural language: *“Using Givt tone of voice, improve this paragraph: …”*

### Troubleshooting (Claude)

| Problem | What to try |
|---------|-------------|
| `/plugin` command missing | Update Claude Code to the latest version |
| Marketplace add fails | Check GitHub access to `givtnl/brand-guidelines` |
| Plugin not listed | Run `/plugin marketplace list` and confirm `givt-brand-marketplace` appears |

---

## How to use after install

You don’t need to memorize commands. Plain language works:

- *“Write this in Givt tone of voice.”*
- *“Does this email follow our brand compass?”*
- *“Draft a newsletter for organisations—less effort angle.”*

**Explicit commands (optional)**

| Tool | Commands |
|------|----------|
| Claude Code | `/givt-brand:tone-of-voice` · `/givt-brand:brand-compass` · `/givt-brand:write-email` · `/givt-brand:givt-design-rules` |
| Cursor | `/tone-of-voice` · `/brand-compass` · `/write-email` · `/givt-design-rules` |

**Tips**

- Mention **giver** vs **organisation** audience when it matters.
- For UI copy, say which surface (app, website, dashboard).
- For email, say who it’s for and the goal (announcement, nurture, etc.).

---

## For team admins (Cursor)

Distribute the plugin to everyone on your Cursor team:

1. Sign in to the [Cursor Dashboard](https://cursor.com/dashboard).
2. Go to **Plugins** → **Team Marketplaces**.
3. Click **Import marketplace** (or **Add marketplace**).
4. Paste the repository URL: `https://github.com/givtnl/brand-guidelines`
5. Review the parsed plugin (**givt-brand**).
6. Set distribution:
   - **Required** — auto-installed for everyone
   - **Optional** — people choose to install from Customize
7. Save. Enable **Auto refresh** if you want updates when the repo changes (requires Cursor GitHub app on the org).

Team members then find the plugin under **Customize** in Cursor.

**Claude Code:** there is no central admin panel equivalent; share the install steps above or document them in your internal wiki.

---

## Updating brand guidelines

Brand content lives in this repo. Updates are done **with an AI agent in this repository** (not by editing random copies elsewhere).

Source documents:

- `BRAND-COMPASS.md` — positioning, values, pitches
- `TONE-OF-VOICE.md` — voice, terminology, checklist
- `DESIGN-RULES.md`: design rules for colours, typography and components

Example request in this repo: *“Update tone of voice: we now prefer X instead of Y.”*

The agent should follow `AGENTS.md` (sync skill reference files and bump plugin version when releasing). After you push changes, team members get updates via marketplace refresh (Cursor) or reinstall/update (Claude).

---

## For developers

### Repository layout

```text
.claude-plugin/          Claude plugin + marketplace manifests
.cursor-plugin/          Cursor plugin + marketplace manifests
skills/
  tone-of-voice/         Copy / ToV skill + references
  brand-compass/         Positioning skill + references
  write-email/             Email skill + templates + examples
  givt-design-rules/       Design rules skill + references
BRAND-COMPASS.md         Editorial source of truth
TONE-OF-VOICE.md         Editorial source of truth
DESIGN-RULES.md          Source of truth for design rules
AGENTS.md                Maintainer rules for agents editing this repo
```

### Plugin identity

- Plugin name: `givt-brand`
- Marketplace name: `givt-brand-marketplace`
- GitHub: `givtnl/brand-guidelines`

### Local development (Claude Code)

```bash
claude --plugin-dir .
claude plugin validate .
```

### Other Agent Skills clients

Skills follow the [Agent Skills](https://agentskills.io/specification) format (`SKILL.md` per skill). Copy `skills/*` into:

- `.cursor/skills/` or `~/.cursor/skills/`
- `.claude/skills/` or `~/.claude/skills/`
- `.agents/skills/` or `~/.agents/skills/`

See [Cursor skills docs](https://cursor.com/docs/skills).

### Validate before release

- Claude: `claude plugin validate .` from repo root
- Cursor: follow [plugin template checklist](https://github.com/cursor/plugin-template)
- Bump `version` in `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json`, and marketplace entries when shipping content changes

---

## License

Proprietary — Givt internal use.
