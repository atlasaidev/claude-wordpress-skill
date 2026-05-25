# Claude Skill: WordPress Plugin Development

[![Upstream PR](https://img.shields.io/badge/upstream%20PR-anthropics%2Fskills%231198-blue)](https://github.com/anthropics/skills/pull/1198)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-green.svg)](LICENSE.txt)

A [Claude](https://claude.ai) skill that helps you **build WordPress plugins correctly and pass wp.org Plugin Directory review** on the first try.

Submitted upstream to Anthropic's official skills repository: **[anthropics/skills #1198](https://github.com/anthropics/skills/pull/1198)**. This repo is the maintained mirror by [**AtlasAiDev**](https://github.com/atlasaidev) — same content, available immediately while the upstream PR is in review.

## What it covers

The skill distills two bodies of knowledge plugin authors learn the slow way (through closure emails):

1. **The official [WordPress Plugin Developer Handbook](https://developer.wordpress.org/plugins/)** — security, hooks, REST routes, shortcodes, blocks, CPTs/taxonomies, settings & meta, privacy/GDPR, users/roles, HTTP API, WP-Cron, JS/Ajax, i18n, readme/assets/SVN.
2. **The 19 wp.org Plugin Directory guidelines** — and specifically the patterns that actually cause closures:
   - Trialware (Guideline 5) — locked code in the free ZIP
   - Phoning home without explicit opt-in (Guideline 7)
   - Remote-loaded JS/CSS / CDN assets (Guideline 8)
   - Missing source for minified/compiled files (Guideline 4)
   - Wrong text-domain literal (must equal plugin slug)
   - Missing `permission_callback` on REST routes
   - Vendored library collisions (Freemius, Guzzle, etc.)

`SKILL.md` is a fast triage layer; ten reference files load lazily only when relevant, so the skill is cheap to trigger.

## When Claude uses it

Triggers automatically when working on:

- Code under `wp-content/plugins/`
- Symbols like `register_rest_route`, `add_shortcode`, `register_post_type`, `register_setting`, `current_user_can`, `esc_html__`, `WP_PLUGIN_DIR`, or Freemius
- A wp.org closure response, a Plugin Check warning, or a pre-submission audit

Explicitly skips WordPress themes (different review track), standalone PHP outside a plugin, and pure JS/frontend work.

## Install

### Claude Code — via AtlasAiDev marketplace (recommended)

Inside Claude Code, run:

```
/plugin marketplace add atlasaidev/claude-wordpress-skill
/plugin install wordpress-plugin-development@atlasaidev
```

That's it — the skill is registered and Claude will load it whenever you work on a WordPress plugin. Verify with `/plugin` or `/skills`.

To update later: `/plugin marketplace update atlasaidev`.

### Claude Code — manual install

If you'd rather not use the marketplace, copy the skill folder into your user-level skills directory:

**macOS / Linux:**
```bash
git clone https://github.com/atlasaidev/claude-wordpress-skill.git /tmp/cwp
cp -r /tmp/cwp/skills/wordpress-plugin-development \
  ~/.claude/skills/wordpress-plugin-development
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/atlasaidev/claude-wordpress-skill.git $env:TEMP\cwp
Copy-Item -Recurse $env:TEMP\cwp\skills\wordpress-plugin-development `
  "$env:USERPROFILE\.claude\skills\wordpress-plugin-development"
```

### Claude.ai (paid plans)

Upload `skills/wordpress-plugin-development/SKILL.md` + the `references/` folder via **Settings → Skills → Upload custom skill**.

### Once approved in the Claude community marketplace

This plugin has been submitted to Anthropic's community marketplace (see [submission status](#submission-status) below). After approval, it'll be installable as:

```
/plugin marketplace add anthropics/claude-plugins-community
/plugin install wordpress-plugin-development@claude-community
```

We're also tracking a parallel submission to the Anthropic example-skills repo at [anthropics/skills #1198](https://github.com/anthropics/skills/pull/1198) — separate curation track.

## Submission status

| Marketplace | Status | Install command (when live) |
|---|---|---|
| AtlasAiDev (this repo) | ✅ Live | `/plugin marketplace add atlasaidev/claude-wordpress-skill` |
| `claude-plugins-community` | 🕒 Submitted, awaiting review | `/plugin install wordpress-plugin-development@claude-community` |
| `anthropics/skills` (example-skills) | 🕒 PR #1198 open | `/plugin marketplace add anthropics/skills` |
| `claude-plugins-official` | — | Anthropic-curated, no application path |

## Repository structure

```
claude-wordpress-skill/
├── .claude-plugin/
│   └── marketplace.json                    # Claude Code marketplace manifest
└── skills/
    └── wordpress-plugin-development/
        ├── SKILL.md                        # 80/20 quick-reference + triage workflow
        ├── LICENSE.txt                     # Apache-2.0
        └── references/
            ├── guidelines.md               # All 19 wp.org guidelines + Guideline 4 deep dive
            ├── i18n-and-escaping.md        # Text domains, gettext, escape functions, XSS vectors
            ├── hooks-paths-uploads-rest.md # Actions/filters, paths, uploads, REST permission_callback
            ├── plugin-check-and-prefixing.md # Plugin Check + Strauss/Mozart/PHP-Scoper recipes
            ├── handbook-plugin-basics.md   # Header, lifecycle, paths, best practices
            ├── handbook-security.md        # Capabilities, validation, sanitizing, escaping, nonces
            ├── handbook-hooks-menus-shortcodes.md # Actions vs filters, admin menus, shortcodes
            ├── handbook-settings-data.md   # Options API, Settings API, meta, CPTs, taxonomies
            ├── handbook-privacy-users-http-cron.md # Privacy/GDPR, roles, HTTP API, WP-Cron
            └── handbook-js-i18n-tools-directory.md # Enqueuing, jQuery, Ajax, i18n, readme/SVN
```

## Maintainer

Built and maintained by **[AtlasAiDev](https://github.com/atlasaidev)** — we build WordPress plugins and AI-assisted developer tooling. See our plugins at [atlasaidev.com](https://atlasaidev.com) (and on the [wp.org directory](https://wordpress.org/plugins/search/atlasaidev/)).

Issues, suggestions, or wp.org closure stories that should be folded into the skill — open an [issue](https://github.com/atlasaidev/claude-wordpress-skill/issues) or PR here.

## License

Apache License 2.0 — see [LICENSE.txt](LICENSE.txt). Same license as the upstream `anthropics/skills` repository, so the content is freely portable.

---

> **What's a Claude Skill?** Skills are folders of instructions and reference docs that Claude loads dynamically when relevant, improving performance on specialized tasks. Learn more in the [official guide](https://support.claude.com/en/articles/12512198-creating-custom-skills).
