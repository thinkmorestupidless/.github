# Contributing

This page covers the repositories of the ankka family and the VOICE project, listed in
[the common policies](https://github.com/thinkmorestupidless/.github#the-repositories-these-cover).
A repository with a `CONTRIBUTING.md` of its own follows that one. The account's other public
repositories are kept for reference and take no contributions.

A vulnerability is not reported here. See the
[security policy](https://github.com/thinkmorestupidless/.github/blob/main/SECURITY.md).

## Before you write code

- **A bug or a small fix**: open an issue, or go straight to a pull request when the fix is its own
  explanation.
- **Anything that adds or changes behaviour**: open an issue first and wait for an answer. A feature
  lands as a specification under `specs/` before its code, and the design is the maintainers' to
  agree. A pull request that arrives with an undiscussed feature is likely to be declined, however
  good the code.
- Read the repository's limitations page where it has one. What it lists is known, and some of it
  is deliberate.
- `ankka.g8`, `ankka-action`, `ankka-marketplace`, `homebrew-tap` and `ankka-go` are produced from
  [`ankka`](https://github.com/thinkmorestupidless/ankka) on a release and written over by the next
  one. A change to any of them is a pull request to `ankka`.

## Set up

Each repository's `README.md` says what it needs, and its `CLAUDE.md` holds the commands, the
architecture and the traps that have already cost time. `CLAUDE.md` is written for a coding agent
and reads as well by a person. Where a repository has a `.githooks/` directory, enable it once per
clone:

```bash
git config core.hooksPath .githooks
```

## The change

- One concern per pull request. A refactor that a fix does not need is a second pull request.
- A change in behaviour comes with a test that fails without it.
- A wire name, a stored record, a column or a published API is a compatibility boundary. Say in
  the pull request when you touch one.

## Commits

Every commit message is a [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/):
`<type>(<scope>): <description>`, under 72 characters, the description in lower case with no
trailing period. The scope is the area (`fix(operator): ...`, `docs: ...`).

## Sign your work

Contributions are taken under the
[Developer Certificate of Origin](https://developercertificate.org/), version 1.1. There is no
contributor licence agreement to sign. Instead, every commit in your pull request carries a line
that says you have the right to submit it under the repository's licence:

```text
Signed-off-by: Your Name <you@example.com>
```

`git commit -s` adds it from your git identity. Use your real name and an address you can be
reached at. By adding the line you certify the four statements of the certificate for that commit,
whoever or whatever wrote the code. A pull request with an unsigned commit is not merged;
`git rebase --signoff main` signs every commit of a branch.

Your contribution is licensed under the repository's own licence, and you keep its copyright.

## The pull request

- The title is a Conventional Commits header: it becomes the one commit on the default branch,
  since pull requests are squashed.
- The body says why, what changed, what was left out, how it is tested and the risk. Where the
  repository has a pull request template, it follows that.
- A maintainer reviews and merges. Expect questions about the reason before the code.
