# Contributing to iannil/skills

Bug reports, documentation fixes, translations, and skill improvements are welcome in English or 简体中文. Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Where to start

- [Search issues](https://github.com/iannil/skills/issues) before [reporting a bug or proposing a change](https://github.com/iannil/skills/issues/new/choose). For a new skill, describe a task that the current skills don't handle well.
- [Report an accessibility barrier](ACCESSIBILITY.md) with a short description of where you got stuck.
- [Report security concerns privately](SECURITY.md). Don't include credentials, private conversations, or unpublished work in public examples.

## Make a change

Fork the repository, clone your fork, and create a branch from `master`. The CLI and tests use Node.js 18 or newer. The local installer uses Bash and can run without Node.js.

- **Skills:** Edit `skills/<name>/SKILL.md`. Keep the frontmatter name in sync with the directory, describe when to use the skill, and list the tools it needs in `compatibility`. Put supporting material in the skill's own `references/`, `scripts/`, or `evals/` directory.
- **Shared editing rules:** Change [the canonical less-ai-tone package](skills/less-ai-tone/) rather than a nested copy. Review [the host list](skills/less-ai-tone/HOST_SKILLS.txt) and run `./bin/sync-less-ai-tone.sh` with `rsync` installed. This replaces the mirrored contents, so save any local edits first.
- **Installers and CLI:** Add a regression case under `tests/` for changed behavior. Use a temporary `--target` directory for real `install.sh` tests: installing replaces the selected skill directories.
- **Documentation:** Update [English](README.md) and [简体中文](README.zh-CN.md) together when changing skill names, the catalog, or installation instructions. Preserve source credits and only include material you have permission to share.

## Verify and submit

Run these checks from the repository root. The previews don't install anything.

```bash
node bin/skills.js list
node bin/skills.js install all --dry-run
./install.sh --dry-run
npm test
git diff --check
```

For a skill change, also try a representative prompt and describe the expected and observed behavior. A passing CLI test doesn't show that an agent followed the instructions.

Open a pull request against `master`. Explain the problem, link any related issue, and include the checks you ran and anything you couldn't verify. For a docs-only change, checking the rendered Markdown and links is enough.
