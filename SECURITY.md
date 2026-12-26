# Security policy

## Report a vulnerability privately

**Do not open a public issue or pull request for a suspected vulnerability.**
Email the address listed on [iannil's GitHub profile](https://github.com/iannil)
with the subject `[security] iannil/skills`. You may need to sign in to GitHub
to see the address.

Include what you know:

- The affected skill, script, or installer, and the commit you used (`git rev-parse HEAD` in a clone).
- Your installation method, operating system, agent, and any relevant permissions.
- What you expected, what happened instead, and what data or files could be affected.
- A minimal example using dummy data, if you can share one safely.

Remove credentials, personal information, private prompts, and unpublished
manuscripts. Please coordinate disclosure with the maintainer before sharing
details publicly.

## Supported versions

Security fixes target the current `master` branch. Older snapshots and local
copies are not maintained separately. If you use `install.sh`, updating the
clone alone does not update the installed skills. Back up local edits, preview
with `./install.sh --dry-run`, then [reinstall the affected skills](README.md#local-install-offline-with-auto-update).

This policy covers the installers, bundled scripts, and skill instructions in
this repository. For a problem confined to a third-party agent or service,
use that provider's private reporting channel.
