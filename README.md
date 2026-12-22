# Agent Skills

Reusable instructions for coding agents.

A skill is a folder with a `SKILL.md` file. The agent reads the skill's description to decide when it applies, then follows the instructions inside. Keeping those instructions in one repository means they can be versioned, reviewed, and installed wherever they are needed.

**Catalog:** [joshiminh.github.io/agent-skills](https://joshiminh.github.io/agent-skills) lists every skill, with its full text and install command.

## Contents

- [Install](#install)
- [Manage installed skills](#manage-installed-skills)
- [Use a skill](#use-a-skill)
- [Repository layout](#repository-layout)
- [Add or change a skill](#add-or-change-a-skill)
- [Catalog page](#catalog-page)

## Install

Installation uses the [skills CLI](https://github.com/vercel-labs/skills), which needs Node.js 22.20 or later.

Install every skill into the current project:

```sh
npx skills add JoshiMinh/agent-skills --copy -y
```

See what is available without installing:

```sh
npx skills add JoshiMinh/agent-skills --list
```

Install only the ones you want, replacing `skill-name` with a name from that list. Repeat `--skill` to pick several:

```sh
npx skills add JoshiMinh/agent-skills --skill skill-name --copy -y
```

### Options

| Option | Effect |
| :--- | :--- |
| `-g`, `--global` | Install for your user account instead of the current project |
| `-s`, `--skill <name>` | Install only the named skills |
| `-a`, `--agent <name>` | Install for specific agents, such as `claude-code` or `codex` |
| `-l`, `--list` | List the available skills without installing |
| `--copy` | Copy the files instead of linking to them |
| `-y`, `--yes` | Skip confirmation prompts |

### Project or global

Project installs are the default. Use them for skills tied to a particular stack or kind of project, so they load only where they are relevant. Use `--global` for the few you want everywhere.

## Manage installed skills

```sh
npx skills list          # show installed skills
npx skills update        # update to the latest version
npx skills remove        # choose skills to remove
```

Add `-g` to work with global installs.

## Use a skill

Ask for the task in plain language, and the agent picks a matching skill from its description. To be certain a particular skill is used, name it in your request.

Each skill states when it should and should not apply. Read it in the catalog before installing if you are unsure.

## Repository layout

```text
.
├── skills/
│   └── skill-name/
│       └── SKILL.md    one folder per skill
├── index.html          catalog page
├── .gitignore
├── LICENSE
└── README.md
```

## Add or change a skill

1. Create `skills/skill-name/SKILL.md`. Use lowercase words separated by hyphens for the name.
2. Start the file with this frontmatter:

   ```yaml
   ---
   name: skill-name
   description: What the skill does, when to use it, and when not to.
   compatibility: Tools and project type the skill needs.
   metadata:
     author: your-name
     version: "1.0.0"
     updated: "2026-01-31"
     category: maintenance
     mode: "report only"
     stack: "First Tool, Second Tool"
     tags: "First Tag, Second Tag"
     related: "other-skill"
     homepage: "https://joshiminh.github.io/agent-skills/#skill-name"
   ---
   ```

3. Write the instructions below it, beginning with a `#` heading, then `## When to use`, `## Rules`, `## Checks`, and `## Report`.
4. Raise `version` and set `updated` whenever you change an existing skill.

Guidelines:

- `name` must match the folder name.
- The description is what the agent matches against, so state both the trigger and the limits.
- Keep every frontmatter field on one line; the catalog page reads them that way.
- Values under `metadata` are text, as the [Agent Skills specification](https://agentskills.io/specification) requires. Write lists as comma-separated text.
- Keep instructions short and specific. Include commands and limits, and leave out general advice the agent already follows.

## Catalog page

[index.html](index.html) is a single static page with no build step, published with GitHub Pages. It finds every `SKILL.md` under `skills/` on the `main` branch and renders it, so a new skill appears once it is pushed. On the page you can filter by category and add several skills to one install command.

To preview changes to the page locally:

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Then open `http://localhost:8000`. On `localhost` the page reads the skill files on your disk, so changes show on reload without pushing. Opening `index.html` directly as a file does not do this. The published page uses GitHub's public API, which limits how often one network can load it.
