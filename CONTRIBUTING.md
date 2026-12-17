# Contributing to tokenshore projects

Thanks for your interest in contributing. This guide applies to every tokenshore repository that doesn't have its own CONTRIBUTING.md. Where a repository has its own guide, follow that one first.

The public projects are [dial-coder](https://github.com/tokenshore/dial-coder), [brat](https://github.com/tokenshore/brat), [agentvfs](https://github.com/tokenshore/agentvfs), [ringlet](https://github.com/tokenshore/ringlet), [grite](https://github.com/tokenshore/grite), [zviz](https://github.com/tokenshore/zviz), [mpl](https://github.com/tokenshore/mpl) and [stkd](https://github.com/tokenshore/stkd).

## Picking an issue

All open work is on the [tokenshore roadmap board](https://github.com/orgs/tokenshore/projects/1). Each item has a Priority (P0 is most urgent) and a Size:

- **S**: under two hours
- **M**: about a day
- **L**: several days

Look for these labels:

- `good first issue`: small, well-defined, good for a first contribution.
- `help wanted`: maintainers would welcome a contribution.
- `agent-ready`: scoped with file pointers and acceptance criteria, so it is suitable for a coding agent (and for people who like a clear brief).

Issues without `help wanted` usually need a maintainer decision or access to release credentials. You're welcome to comment on them, but please don't start a PR without checking first.

## Claiming an issue

Comment on the issue to say you're working on it, so two people don't do the same work. If you stop, say so in a comment. If a claimed issue has had no activity for two weeks, it's fine to ask whether you can pick it up.

## Making a change

1. Fork the repository and create a branch from the default branch, named after the issue, for example `fix/42-clippy-large-err`.
2. Keep the change focused on one issue. Small PRs get reviewed faster.
3. Run the project's build, test, lint and format commands before you push. Each repository's AGENTS.md lists them, and they match what CI runs.
4. Add or update tests for behaviour you change.
5. Open a pull request that links the issue (`Fixes #42`) and says how you tested it. CI must pass before merge.

Commit messages should say what changed and why in plain English. If you used a coding agent, that's fine: you're responsible for understanding and standing behind every line in the PR.

## Design questions and ideas

If an issue needs a design choice, or you want to propose something new, start a thread in the project's Discussions under **Ideas** before writing a lot of code. Open questions that are already being discussed are posted there as RFCs.

## Questions

Ask in the project's Discussions under **Q&A**. There are no silly questions.

## Mentorship

tokenshore runs a voluntary [Open Source Mentorship Programme](https://github.com/orgs/tokenshore/discussions/2): review, help scoping work, and credit for people who want to grow by contributing. To join, introduce yourself in [Mentorship: introduce yourself](https://github.com/orgs/tokenshore/discussions/1), or open a PR on a `good first issue` and mention that you'd like mentorship.

## Becoming a member

Contributors with **at least four merged pull requests** are invited to join the organisation's **Contributors** team. (The first three outside members of the team were invited earlier, at the maintainers' discretion; from then on, four merged pull requests is the bar.) Access is per repository: members get triage access on the repositories where they have had pull requests merged, so they can label and close issues, request reviews and help steer pull requests there. When your first pull request is merged in another repository, you are added to that repository too. Membership is a thank-you, not an obligation, and you can leave at any time. Once you accept, you can choose to show your membership publicly on the organisation page.

## Security

Never report a security problem in a public issue, pull request or discussion. Instead, open the affected repository's **Security** tab and choose **Report a vulnerability**. Private vulnerability reporting is enabled on every public repository, and only the maintainers can see the report.

## Code of conduct

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Licence

By contributing, you agree that your contributions are licensed under the licence of the repository you're contributing to.
