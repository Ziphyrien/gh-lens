# Changesets

This repo uses Changesets to manage the `firefly` app version and changelog.

The project is currently a single private package, so Changesets is configured to:

- create and consume changeset files under `.changeset/`
- bump the root `package.json` version
- generate/update `CHANGELOG.md`
- avoid publishing or tagging private packages

## Common workflow

Create a changeset after making a user-facing change:

```bash
bun run changeset
```

Apply pending version bumps and changelog updates:

```bash
bun run version-packages
```

This updates `package.json` and `CHANGELOG.md`.

## Publishing

This app is marked as private in `package.json`, so it should not be published to npm.

Do not run:

```bash
bun run release
```

unless the package is intentionally converted into a publishable npm package later.
