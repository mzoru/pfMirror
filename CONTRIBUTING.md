# Contributing to pfMirror

Thanks for contributing to pfMirror. This guide explains how we work so that changes stay easy to review and the history stays clean.

## Before you start

- **Security issues:** do not open a public issue. 
<!--Follow [SECURITY.md](SECURITY.md).-->
- **Bugs and feature requests:** open an issue using the provided templates, and search existing issues first. See [Requesting a feature](#requesting-a-feature).
- **Scope:** pfMirror does not aim to provide a graphical interface, a full copy of the repositories, automatic deployment of updates, the transfer medium, or a production deployment. Requests outside this scope will be declined.
- **Target platform:** FreeBSD 14.4 and later (amd64).

## Requesting a feature

Open an issue with the **Feature Request** template (label `feature`). Describe the **need** first, then your proposed solution.

Before submitting, check that:

- you searched existing issues and discussions, and the request has not already been made;
- the request is not out of scope (see [Before you start](#before-you-start));
- it contains no secrets or sensitive host data.

The template asks for:

| Field | What to write |
|---|---|
| Concerned zone | Connected zone (identification, download, build), isolated zone (import, publication, `pkg update`), transfer between zones, or cross-cutting (documentation, packaging, CI/CD, license) |
| Concerned stage | Package identification, download and caching, repository build and transfer, air-gapped import and update, or not applicable (several choices allowed) |
| Problem or need | What you are trying to do and what prevents it today. Describe the situation, not the solution |
| Proposed solution | What you would like pfMirror to do, with command-line usage, options, or configuration if relevant |
| Alternatives considered | Other approaches or workarounds you tried or thought about (optional) |
| Project constraints | Tick what applies, or leave empty if unsure (see [Code and security guidelines](#code-and-security-guidelines)) |
| Security implications | Possible effect on signatures, integrity checks, key handling, or the isolation between zones (optional) |
| Would you like to contribute? | No, yes with a pull request, or yes by helping to test it |
| Additional context | Links, references, or any other information (optional) |

Once a request is accepted, the work follows the workflow below, on a branch named `feat/<issue-number>-<short-description>`.

## Opening an issue

Choose the template that matches your case, and search existing issues and discussions first. Never paste private keys, passwords, or manifests containing sensitive host names.

### Feature requests

Use the **Feature Request** template (label `feature`). Describe the need first, then your proposed solution.

| Field | What to provide |
|---|---|
| Concerned zone and stage | Where in the pipeline the request applies (connected zone, isolated zone, transfer, or cross-cutting) |
| Problem or need | What you are trying to do and what prevents it today, without describing the solution |
| Proposed solution | What pfMirror should do, with command-line usage, options, or configuration if relevant |
| Alternatives considered | Other approaches or workarounds (optional) |
| Project constraints | Tick those that apply: no extra download volume compared with `pkg upgrade`, signature and SHA-256 checks kept, isolated zone usable with the standard `pkg` only |
| Security implications | Possible effect on signatures, integrity checks, key handling, or zone isolation (optional) |
| Contribution | Whether you can open a pull request or help test |

Please wait for the request to be discussed and accepted on the issue before starting the implementation, so that your work is not lost.

### Bug reports

Use the **Bug Report** template (label `bug`). Include the pfMirror version or commit hash, the output of `freebsd-version -ukr` and `pkg -v`, the steps to reproduce, and the relevant logs with anything sensitive removed.

### Labels

The templates apply the labels `feature` and `bug` automatically. These labels must exist in the repository, otherwise they are not applied.

## Workflow

We use the GitHub Flow: short-lived branches, pull requests, review, merge into `main`.

1. Pick or open an issue, and say you are working on it.
2. Update your local `main`, then create a branch from it.
3. Commit your work in small, coherent steps.
4. Push the branch and open a pull request.
5. Address review comments, then merge once the conditions below are met.

```bash
git switch main && git pull --ff-only
git switch -c feat/12-import-manifest
# ... work and commit ...
git fetch origin && git rebase origin/main
git push -u origin feat/12-import-manifest
```

## Branch naming

```
<type>/<issue-number>-<short-description-in-kebab-case>
```

Examples: `feat/12-import-manifest`, `fix/27-sha256-verification`, `docs/31-usage-guide`, `ci/8-freebsd-workflow`.

| Type | Use |
|---|---|
| `feat` | new feature |
| `fix` | bug fix |
| `docs` | documentation |
| `test` | tests |
| `refactor` | code change with no behavior change |
| `ci` | workflows and pipeline |
| `chore` | maintenance (dependencies, configuration) |

Rules: lowercase, words separated by hyphens, no spaces, accents or special characters, 2 to 5 words, no personal names. `main` is the only long-lived branch. Releases are marked with tags (`v1.0.0`).

## Commits

- One commit is one logical change.
- Follow [Conventional Commits](https://www.conventionalcommits.org/): `type: description` in the imperative, for example `fix: correct SHA-256 verification on import`.
- No `wip` or `test` commits on `main`.
- **Sign your commits** (SSH or GPG) so they show as "Verified".
- Never commit secrets: private keys (including the repository signing key), passwords, tokens, or manifests containing sensitive host names.

## Pull requests

- Keep them small and focused on one subject.
- Link the issue in the description (`Closes #12`).
- Update the documentation in the same pull request as the code it describes.
- Resolve conflicts locally (`git rebase origin/main`) and rerun the tests.
- Do not force-push to `main`. On your own branch, use `git push --force-with-lease` after a rebase.

A pull request can be merged when:

- the CI is green,
- at least one other team member has approved it,
- all review conversations are resolved.

Merges are done with squash or rebase, and the branch is deleted afterwards.

## Tests

<!--Run the tests before opening a pull request:

```bash
# Add the project's test command here
```
-->

The CI runs the tests in a real FreeBSD virtual machine. A change should come with tests covering its behavior, especially for signature verification, integrity checks, and the import of the transfer archive.

## Code and security guidelines

- Never weaken or bypass signature or SHA-256 verification, even temporarily.
- Do not log secrets or sensitive host data.
- Keep the isolated zone usable with the standard `pkg` only.
- Do not increase the volume downloaded from the official mirror compared with a standard `pkg upgrade`.
- Add third-party dependencies only when needed, and justify them in the pull request.

## Questions

Open a discussion or an issue. 
<!--For anything security-related, use [SECURITY.md](SECURITY.md).-->
