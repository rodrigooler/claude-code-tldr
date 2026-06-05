# Contributing to tldr

Thanks for helping make Claude Code more concise! This is a tiny project — the entire plugin is one `SKILL.md` — so contributing is fast.

## Ground rules

- **English only** in all code, comments, commits, and docs (the skill text itself is English).
- Keep it **minimal**. This plugin does one thing. New behavior must earn its lines.
- Don't break the contract: while ON, replies stay **≤ 5 lines**; code and safety warnings are never truncated.

## Project layout

```
.claude-plugin/
  marketplace.json   # marketplace catalog (lists the tldr plugin)
  plugin.json        # plugin manifest (name, version, metadata)
skills/
  tldr/
    SKILL.md         # the actual behavior — this is what you edit
```

## Develop & test locally

1. Clone your fork.
2. Validate the manifests:
   ```bash
   claude plugin validate .
   ```
3. Load the plugin without installing it globally:
   ```bash
   claude --plugin-dir .
   ```
   Then try `/tldr`, send a few prompts, and confirm replies stay short. Try `/tldr off`.

## Pull requests

- One focused change per PR.
- Describe the behavior before/after in the PR body (a short transcript helps).
- Update `CHANGELOG.md` under an `Unreleased` heading.
- Bump `version` in **both** `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` if the behavior changes (users only get updates when the version changes).

## Reporting issues

Use the issue templates. For behavior bugs, paste a short transcript showing what you expected vs. what Claude did.

## Code of conduct

By participating you agree to the [Code of Conduct](./CODE_OF_CONDUCT.md).
