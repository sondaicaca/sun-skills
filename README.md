# Sun Skills

150 practical agent skills in the [Agent Skills](https://github.com/vercel-labs/skills) format (one folder per skill,
each with a `SKILL.md`). They work with Claude Code and other agents that read the same format.

| Area | Skills |
|---|---|
| Engineering (dev workflow, core systems, AI apps) | 79 |
| Security (audits, hardening, incident work) | 21 |
| Docs and workflow | 19 |
| Product management | 15 |
| Data science, finance basics, legal basics | 29 |
| Education, game design, language, people ops, sales, support | 11 |

`skills/skills.json` lists every skill with its description and tags.

## Install

With the skills CLI:
```
npx skills add github:sondaicaca/sun-skills
```
Or copy the skill folders you want into your project's `.claude/skills/`.

## Notes

- Legal, finance and security skills give general guidance, not professional advice. Check anything that matters
  with a qualified person.
- Some skills are adapted from other MIT-licensed collections; see NOTICE.md.

## Licence

MIT, see LICENSE.
