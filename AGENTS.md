# VAST repository maintenance

- Work from `development`. Leave `master` and other production branches untouched. Obtain the maintainer's approval before deleting files or branches, pushing to GitHub, or publishing a release.
- Preserve historical normative wording, terminology, examples, and supporting material. Keep editorial changes separate from approved changes to normative specification text.
- Keep the consolidated repository navigable with GitHub-compatible Markdown and relative links to repository files. Document schema moves in the root README and the affected version README using a table of former and current repository-relative paths. Link to an immutable release revision when the current schema differs from the published payload.
- Compile modified XSDs and check affected XML against the published baseline and the candidate. Record validation limits and any changes in accepted inputs.
- Record specification publication and schema maintenance independently. VAST 4.4 specification and schema were published on July 17, 2026. VAST 4.4.1 is a pending schema-only maintenance release.
- Use descriptive commit messages. See [the cleanup plan](VAST_CLEANUP_PLAN.md) for outstanding migration and release checks.
