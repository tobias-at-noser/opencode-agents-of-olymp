# Commit messages

Use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):

```text
<type>[optional scope]: <description>
```

Use `fix` for fixes (SemVer PATCH) and `feat` for features (SemVer MINOR).
Mark breaking changes with `!` before the colon (for example, `feat(api)!: change response`)
or a `BREAKING CHANGE: <description>` footer; breaking changes correspond to SemVer MAJOR.

## Bundled skills

- Add skills as `skills/<id>/SKILL.md`. Use JSON frontmatter with `name` matching `<id>` and a `description`: `server.mjs` reads JSON and discovers these directories automatically.
- Update the expected skill IDs in `test/plugin.test.mjs` when adding or renaming a bundled skill. Run `npm test` to check discovery and registration.
