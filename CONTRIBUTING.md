# Contributing to the Orimora plugins and integrations

Thanks for your interest in contributing. This guide applies to the Orimora
plugin and integration repositories:

- [Obsidian plugin](https://github.com/Orimora-app/orimora-obsidian-plugin)
- [n8n node](https://github.com/Orimora-app/n8n-nodes-orimora)
- [WordPress importer](https://github.com/Orimora-app/orimora-wordpress-importer)
- [Kirby importer](https://github.com/Orimora-app/orimora-kirby-importer)

The application itself has its own guide:
[orimora/CONTRIBUTING.md](https://github.com/Orimora-app/orimora/blob/main/CONTRIBUTING.md).

- **Conduct:** by participating you agree to our [Code of Conduct](CODE_OF_CONDUCT.md).
- **Security:** never file security issues publicly — see [SECURITY.md](SECURITY.md).
- **Getting help / questions:** see [SUPPORT.md](SUPPORT.md).

## Before you open a pull request

For a typo, a broken link or a small documentation fix: just send the PR.

For everything else — a feature, a refactor, a dependency, a behaviour change —
**please open an issue first** and let us agree on the direction. The project is
maintained by a very small team with a fairly specific idea of where it is going,
so a PR that arrives unannounced may be declined even when the code is good. An
issue costs you ten minutes; a rejected pull request costs you a weekend.

## Getting set up

Each repository's `README.md` describes how to install, build and test it. Run
the checks named there before you open a pull request; CI runs the same ones.

## Licensing (DCO)

The plugins and integrations are **MIT** licensed; your contribution is published
under the license of the repository you change.

Instead of a CLA we use the **Developer Certificate of Origin (DCO)**: every
commit needs a `Signed-off-by` line certifying you have the right to contribute
the code (text: <https://developercertificate.org/>). It's automatic:

```bash
git commit -s -m "fix: ..."   # adds "Signed-off-by: Name <mail>" from your git config user.*
```

A check on every pull request verifies the sign-off; it must be green before
merge. To add a missing one: `git rebase --signoff dev`.

## Branches and commits

| Branch           | Purpose               | Rules                                             |
| ---------------- | --------------------- | ------------------------------------------------- |
| `main`           | Released state.       | Maintainers only. Do not open PRs against it      |
| `dev`            | Active development.   | Target of every PR. CI and sign-off must be green |
| `feature/<name>` | New feature           | Branch from `dev`, PR into `dev`                  |
| `fix/<name>`     | Bug fix               | Branch from `dev`, PR into `dev`                  |
| `chore/<name>`   | Tooling, dependencies | Branch from `dev`, PR into `dev`                  |

- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/):
  `feat:`, `fix:`, `chore:`, `refactor:`, `test:`, `docs:`.
- One change per commit, one topic per pull request.
- A maintainer merges by rebase or squash; the history stays linear.
- Code, comments and commit messages are in English.

## Releases

Releases are cut by the maintainers. Please do not bump version numbers or edit
the changelog in a pull request unless you were asked to.

Thank you for contributing to Orimora.
