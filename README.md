# handoff

Saves a long session for a fresh chat: a paste-in prompt, an overwritten state file and a RESUME FROM HERE marker.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/handoff ~/.claude/skills/handoff
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

Nothing to install. `git` is used for the branch and commit lines if the project is a repo.

## First run

Near the end of a long coding session, type `/handoff` or say "save context".

You should see the state file overwritten (about 50 lines), a RESUME FROM HERE line in any long file still in progress, and one copyable code block that starts with "Continue this session. Here is where we left off:". Paste that block into a new chat to continue.

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
