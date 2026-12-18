# Contributing to pynetbox

First off, thanks for taking the time to contribute to **pynetbox**.
Contributions of all kinds are welcome. Please be kind, constructive, and
respectful in issues, PRs, and discussions.

pynetbox is part of the NetBox project and follows the
[NetBox contributing guide](https://github.com/netbox-community/netbox/blob/main/CONTRIBUTING.md).
This document covers what is specific to pynetbox; where the two differ,
this guide applies to this repository.

**Looking for help?** Don't open an issue. Start a
[GitHub discussion](https://github.com/netbox-community/pynetbox/discussions)
or join the `#netbox` channel on the
[NetDev Community Slack](https://netdev.chat/).

---

## General tips for working on GitHub

- Register for a free [GitHub account](https://github.com/signup) if you
  haven't already.
- You can use [GitHub Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
  for formatting text and adding images.
- To help mitigate notification spam, please avoid "bumping" issues with
  no activity. To vote an issue up or down, use thumbs-up / thumbs-down
  reactions.
- Please avoid pinging members with `@` unless they have previously
  expressed interest or involvement with that particular issue.
- Familiarize yourself with this list of
  [discussion anti-patterns](https://github.com/bradfitz/issue-tracker-behaviors)
  and make every effort to avoid them.
- Submit issues using one of the
  [provided templates](https://github.com/netbox-community/pynetbox/issues/new/choose),
  not through GitHub's API. The templates apply the labels used for
  triage.

---

## Using AI tools

Using AI to help write code is fine with us. But every issue, comment,
and pull request here is read by a real person, and reviewing AI output
that nobody has checked takes a lot of time for very little value. Use AI
to work better, not just faster. pynetbox follows the NetBox
[AI policy](https://github.com/netbox-community/netbox/blob/main/AI_POLICY.md);
please read it before contributing.

- **You're responsible for what you submit.** It doesn't matter whether
  you or an AI tool wrote it. Read it, test it, and edit it before you
  submit, and be ready to explain any part of it in your own words.
- **Write issues and comments yourself.** Grammar and spelling don't
  matter. We'd much rather hear from you than from a chatbot. Pull
  request descriptions can be AI-assisted, as long as you've reviewed and
  edited them.
- **Follow our guidelines.** AI tools don't know how we do things. Check
  your work against this guide, the
  [development docs](https://netbox-community.github.io/pynetbox/development/),
  and [`AGENTS.md`](https://github.com/netbox-community/pynetbox/blob/main/AGENTS.md),
  which describes the repository layout and conventions for both people
  and coding agents.

A good rule of thumb: if it's obvious that something came straight from
an AI tool, it needs more work. Issues, pull requests, and comments that
clearly haven't been edited by their author may be closed without further
discussion.

---

## How we work: issue-first, then assignment, then PR

To avoid wasted effort and keep the project coherent, we follow an
**issue-first** workflow:

1. **Open an issue** (bug report, feature request, or other template)
   first.
2. A maintainer **triages** it. If it is viable, we mark it as
   **status: accepted** and (optionally) **status: needs owner**.
3. The issue's author or another volunteer can **offer to own it** by
   commenting. GitHub only allows people who have commented on an issue
   to be assigned to it.
4. A maintainer **assigns** the issue to the owner.
5. The owner opens a **pull request** that resolves the issue.

**Please do not open PRs without an accepted, assigned issue.** PRs that
don't reference an issue assigned to their author may be closed
automatically. Draft PRs are welcome **after** an issue is accepted and
assigned. Trivial documentation fixes are the only exception.

---

## Types of contributions

- **Report bugs.** See [Reporting bugs](#reporting-bugs).
- **Implement features.** See [Requesting features](#requesting-features).
  For issues tagged `status: needs owner`, comment to volunteer; a
  maintainer must assign the issue before work begins.
- **Fix bugs.** Look for issues tagged `type: bug` and
  `status: needs owner` (same assignment note as above).
- **Write documentation.** Improve the docs site, README, docstrings, or
  examples.
- **Help others.** Answer questions in
  [GitHub discussions](https://github.com/netbox-community/pynetbox/discussions)
  and on [Slack](https://netdev.chat/).

---

## Reporting bugs

Bug reports are for unintended behavior in pynetbox only; new
functionality belongs in a [feature request](#requesting-features). If the
problem is in NetBox's REST API itself rather than in the client, report
it to [NetBox](https://github.com/netbox-community/netbox/issues) instead.

- First, make sure you are running the
  [latest release](https://pypi.org/project/pynetbox/) of pynetbox with a
  [supported NetBox version](#style-linting-and-versions).
- Search the
  [issues list](https://github.com/netbox-community/pynetbox/issues?q=is%3Aissue)
  for an existing report. If you find one, add a thumbs-up reaction and
  any extra detail as a comment rather than opening a duplicate.
- Otherwise, open an issue with the **Bug report** template and include:
  - **NetBox version**, **pynetbox version**, and **Python version**.
  - A **minimal code snippet** that reproduces the problem. Don't rely on
    data in the [demo instance](https://demo.netbox.dev/), which is
    rebuilt nightly.
  - **Expected vs. actual behavior**.
  - Any **tracebacks or API responses** (with tokens and other secrets
    removed).

---

## Requesting features

- Check the
  [issues list](https://github.com/netbox-community/pynetbox/issues?q=is%3Aissue)
  to see if the feature has already been proposed. Please don't open
  duplicates of rejected requests.
- If the idea isn't ready for a formal proposal, start a
  [GitHub discussion](https://github.com/netbox-community/pynetbox/discussions)
  first.
- Open an issue with the **Feature request** template and provide:
  - **Problem / use case** (why this matters to pynetbox users).
  - **Proposed behavior**, ideally with a short example of the code you
    would like to write.
  - Any anticipated **public API** changes or NetBox version
    requirements.
  - **Alternatives** you considered.

You're welcome to volunteer to implement your request, but don't open a
pull request until it has been accepted and assigned to you.

---

## Development environment

pynetbox is a pure Python HTTP client for NetBox's REST API. It is not a
Django app or NetBox plugin, so you don't need a NetBox checkout to work
on it.

**Prerequisites:**

- Python 3.12 or newer.
- Docker, if you want to run the integration tests. Unit tests need no
  external services.

**Setup:**

1. **Fork and clone this repository**, then create and activate a
   virtual environment:

   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

2. **Install pynetbox in editable mode** with the `dev` extra, which
   includes the test, lint, and docs tooling:

   ```bash
   pip install -e ".[dev]"
   ```

3. **Install the pre-commit hooks** so lint runs locally on every commit:

   ```bash
   pre-commit install
   pre-commit run --all-files
   ```

4. **Run the unit tests.** They mock every HTTP response using fixtures
   from `tests/fixtures/`:

   ```bash
   pytest tests --ignore=tests/integration
   ```

5. **Run the integration tests** when your change affects how pynetbox
   talks to NetBox. They start
   [netbox-docker](https://github.com/netbox-community/netbox-docker)
   containers for each requested version:

   ```bash
   pytest tests/integration --netbox-versions 4.7
   ```

See the
[development getting started guide](https://netbox-community.github.io/pynetbox/development/getting-started/)
for more test options, and `AGENTS.md` for the architecture and
repository map.

### Public API compatibility

pynetbox is a library that many scripts depend on, so treat its public
interface with care:

- Avoid breaking public classes, methods, arguments, or exceptions
  without prior deprecation. Emit a `DeprecationWarning` and note the
  change in the issue before removing anything.
- Keep behavior consistent across the NetBox versions pynetbox supports.
  Where behavior must depend on the NetBox version, make it explicit.
- Put model-specific behavior in a `Record` subclass in
  `pynetbox/models/`, not in the core layer.

---

## Style, linting, and versions

- **Python style:** PEP 8 where practical; readability over rigid line
  limits. Ruff handles enforcement.
- **Linters and formatters:** We use **Ruff** via **pre-commit**. Run
  `pre-commit run --all-files` locally before pushing.
- **Supported Python:** Keep changes compatible with the versions tested
  in CI (currently 3.12, 3.13, 3.14).
- **Supported NetBox:** The current and previous two minor releases
  (currently 4.5, 4.6, and 4.7). See the compatibility table in the
  [README](https://github.com/netbox-community/pynetbox#compatibility).
- **Dependencies:** All version pins live in `pyproject.toml`. Don't add
  runtime dependencies without discussing it in the issue first.
- **Typing:** Prefer adding or improving type hints where it increases
  clarity.

---

## Pull request guidelines

A PR is reviewed only if:

- It **links to an accepted issue assigned to its author** in the PR
  description.
- It **adds tests** where applicable. New behavior needs unit tests;
  changes to how pynetbox talks to NetBox should also have integration
  tests.
- It **updates docs** for user-facing changes.
- **pre-commit** and the unit tests pass locally.
- It **does not** bump versions or edit the changelog. Maintainers
  handle release bookkeeping (see the
  [release checklist](https://netbox-community.github.io/pynetbox/development/release-checklist/)).
- Its **title and commit messages** follow the
  [conventions below](#commit-messages-and-pr-titles).

### Branching

- Name each branch after its issue, followed by two or three words that
  describe the work, for example `1234-cleared-fields`.
- Keep PRs small and focused. Large refactors should be discussed first
  in an issue.

### Commit messages and PR titles

For issue-linked changes, use one of these subject formats:

- `Fixes #<issue-id>: <summary>` for bug fixes.
- `Closes #<issue-id>: <summary>` for all other issue types, such as
  features, housekeeping, and documentation.

GitHub closes the referenced issue automatically once the commit is
merged into the default branch. PRs are squash-merged, so the PR title
becomes the commit subject on the default branch.

Use the same wording for the PR title and final commit subject. Write the
summary in the imperative (e.g. "Encode object ids in request URLs"),
starting with a capital letter and without a trailing period. It should
describe the change clearly enough to serve as a release note entry. Aim
for about 50 characters for the whole subject, including the issue
prefix, while keeping the meaning clear.

When a body is needed, separate it from the subject with a blank line.
Briefly explain what changes and why, rather than walking through the
implementation, and wrap prose at 72 characters. For example:

```text
Fixes #1234: Keep cleared fields empty on save

Saving a record after clearing a field sent the old value back to
NetBox, discarding that edit. Cleared fields are now sent as null.
```

The issue reference in the subject is sufficient, so omit a duplicate
`Fixes` or `Closes` reference from the commit footer. When applicable,
add a `Co-authored-by: Name <email>` trailer for each co-author, using
their preferred attribution details. Separate the trailer block from the
body with a blank line.

These conventions follow the traditional
[Git commit-message guidelines](https://cbea.ms/git-commit/) with
NetBox's issue-prefixed subject format.

### Pull request descriptions

Use the
[PR template](https://github.com/netbox-community/pynetbox/blob/main/.github/PULL_REQUEST_TEMPLATE.md),
filling in its issue line even when the issue is referenced in the
title.

Briefly explain what the PR changes and the resulting behavior, usually
in one or two short paragraphs. Include only the context needed to
understand the change, and leave the full problem statement in the
linked issue. Avoid repeating the issue, narrating the diff, or listing
every test. Include design decisions, compatibility notes, and
meaningful validation results (such as the NetBox versions you ran the
integration tests against) where they help reviewers.

For example:

```markdown
### Fixes: #1234

Sends cleared fields as `null` when a record is saved, so NetBox no
longer keeps the previous value.
```

Read through the description before submitting and check that it
accurately describes your changes.

### Target branch

- Open PRs against `main` unless a maintainer specifies otherwise.

---

## Documentation

- Update the README or the docs in `docs/` when behavior changes.
- Keep docstrings current for public classes and methods; the API
  reference pages are generated from them.
- Build the docs locally with `zensical build --clean --strict` before
  submitting documentation changes.

---

## Security

Please do **not** open a public issue for security problems. Follow our
[`SECURITY.md`](https://github.com/netbox-community/pynetbox/blob/main/SECURITY.md).
If in doubt, contact a maintainer privately and we will coordinate a fix
and disclosure.

---

## Releasing (maintainers)

See the
[release checklist](https://netbox-community.github.io/pynetbox/development/release-checklist/)
for the full release process.

---

## Thanks!

Whether you are filing a precise bug report, improving docs, or
implementing new functionality, thank you. Your time and effort are
appreciated.
