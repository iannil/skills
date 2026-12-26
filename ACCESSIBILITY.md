# Accessibility

We aim to make it possible to find, install, and use a skill with a keyboard and text alone. We welcome changes that remove barriers in the documentation, skill instructions, and command-line tools. Essential instructions should be available as text, not only as images, color, or symbols.

## Supported environments

- **Reading:** Read the [English README](README.md), [简体中文说明](README.zh-CN.md), and `SKILL.md` files on GitHub or open the Markdown in a UTF-8 text editor.
- **Terminal:** The local installer uses Bash. The Node.js CLI requires Node.js 18 or newer. Both provide text previews without installing skills.
- **Using a skill:** The instructions are plain Markdown. Keyboard navigation and screen reader behavior inside an agent depend on the host application, such as Claude Code or Codex.

## Known limitations and alternatives

Wide tables and directory trees can be difficult to navigate with a screen reader or at high zoom. From the repository root, run `./install.sh --list` for one skill name per line, or `node bin/skills.js list` for names with descriptions. Open `skills/<name>/SKILL.md` directly for the full instructions.

The Bash installer uses symbols and terminal colors for status. `./install.sh --dry-run` spells out the planned actions. Some skill instructions are only available in Chinese. We have not verified every combination of terminal, browser, agent, and assistive technology.

## Report a barrier

[Open an accessibility issue](https://github.com/iannil/skills/issues/new?template=accessibility.md) in English or Chinese. If you prefer to report privately or the issue form is inaccessible, email the address on [the maintainer's GitHub profile](https://github.com/iannil).

Tell us which page, skill, or command you were using, what you wanted to do, and what got in the way. If useful, include your environment or a workaround. You don't need to share a diagnosis, a screenshot, or personal documents.
