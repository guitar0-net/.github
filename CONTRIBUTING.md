# Contributing to Guitar0

Thanks for your interest in Guitar0. This guide covers the workflow shared by every repository
in the [guitar0-net](https://github.com/guitar0-net) organization. Each repository adds its own
guide for setup, architecture, and tests:

| Repository                                                                         | Guide                                                                                                 |
| ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| [backend](https://github.com/guitar0-net/backend)                                  | [CONTRIBUTING.md](https://github.com/guitar0-net/backend/blob/main/.github/CONTRIBUTING.md)           |
| [mobile](https://github.com/guitar0-net/mobile)                                    | [CONTRIBUTING.md](https://github.com/guitar0-net/mobile/blob/main/.github/CONTRIBUTING.md)            |
| [web](https://github.com/guitar0-net/web)                                          | [README.md](https://github.com/guitar0-net/web#readme)                                                |
| [infrastructure](https://github.com/guitar0-net/infrastructure)                    | [README.md](https://github.com/guitar0-net/infrastructure#readme)                                     |
| [expo-precision-metronome](https://github.com/guitar0-net/expo-precision-metronome) | [CONTRIBUTING.md](https://github.com/guitar0-net/expo-precision-metronome/blob/main/CONTRIBUTING.md) |

By participating, you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
Have a question rather than a bug report? See [SUPPORT.md](SUPPORT.md).
Found a vulnerability? Follow the [security policy](SECURITY.md) and do not open a public issue.

## Workflow

1. **Open an issue first** for anything beyond a small fix or a typo, so the approach can be agreed on
   before you spend time on it.
2. **Create a branch** from `main` using one of the prefixes below.
3. **Make your change** with tests, and run the repository's checks locally (usually `make ci` or `make test`).
4. **Open a pull request.** CI must pass, and a maintainer reviews every change.
5. **Squash and merge.** The PR title becomes the single commit on `main` and appears verbatim in the
   release notes, so make it a good Conventional Commit.

Keep each pull request to one concern. Several small PRs are reviewed faster than one large one.

## Branch names

The branch prefix sets the PR label, and the label sets the section of the release notes.

| Prefix                            | Label          |
| --------------------------------- | -------------- |
| `feat/`, `feature/`               | feature        |
| `fix/`, `bugfix/`, `hotfix/`      | bug            |
| `security/`                       | security       |
| `infra/`, `ci/`                   | infrastructure |
| `chore/`, `refactor/`, `docs/`    | chore          |
| `deps/`                           | dependencies   |

A repository may add prefixes of its own, for example `deploy/` in backend or `eas/` and `native/` in mobile.
Example: `feat/chord-diagram`, `fix/login-redirect`.

## Commit messages

All repositories use [Conventional Commits](https://www.conventionalcommits.org/). Where a repository
has a `commit-msg` hook, it checks the format for you:

```
type(scope): subject
```

- Types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `ci`, `perf`.
- One line, English, imperative mood, lowercase, no trailing period.
- One logical change per commit.

Repository guides describe which scopes they use.

## Licensing of contributions

Each repository states its license in its README and in the `LICENSES/` folder. Most are
[AGPL-3.0-or-later](https://www.gnu.org/licenses/agpl-3.0.html); `expo-precision-metronome` is MIT.
By submitting a contribution, you agree that it is licensed under the license of the repository it is made to.

All repositories are [REUSE](https://reuse.software) compliant: every file carries an SPDX header
or is covered by `REUSE.toml`. When you create a file, add a header with your name and the current year.
When you change a file substantially, add your own `SPDX-FileCopyrightText` line below the existing ones.
Git hooks and CI run `reuse lint` and reject files without a header.
