# Contributing to Blueprint

Thank you for your interest in contributing to Blueprint.

Blueprint is an open-source project developed by the GotCode Collective.
Contributions, suggestions, bug reports, and constructive feedback are
welcome.

This document describes how to participate in the development of
Blueprint and how contributions are submitted, reviewed, and accepted.

## Getting Started

Before contributing, familiarize yourself with the project:

- Read the project [README](README.md) to understand its purpose and
  current development status.
- Review the [Security Policy](SECURITY.md) before reporting security
  vulnerabilities.
- Read the [Developer Certificate of Origin](DCO) to understand the
  contribution certification requirements.

Blueprint is under active development. Its architecture, interfaces,
and development conventions may evolve as the project matures.

## Development Guidelines

Contributions should generally follow these principles:

- Keep changes focused and avoid unrelated modifications.
- Prefer simple, maintainable, and well-documented solutions.
- Follow established project conventions and coding standards.
- Include appropriate tests for new functionality and bug fixes.
- Avoid introducing unnecessary dependencies.
- Consider portability, reliability, and long-term maintainability.

Additional development conventions and coding standards are documented
in the repository's development guidance.

## Git Workflow

Blueprint uses Git for version control and contribution management.

Contributors should:

1. Start from the latest version of the project's `main` branch.
2. Create a separate branch for their work.
3. Make focused commits describing individual changes.
4. Ensure their changes are tested and ready for review.
5. Submit their contribution by email using a signed Git tag.

Contributions should not be submitted as emailed patch files or
through GitHub pull requests.

## Commit Messages

Blueprint follows the Conventional Commits specification.

Commit messages should use the following general format:

    <type>: <description>

Common types include:

- `feat`: Introduces new functionality.
- `fix`: Fixes a bug.
- `docs`: Changes documentation.
- `refactor`: Changes implementation without changing functionality.
- `test`: Adds or modifies tests.
- `build`: Changes build configuration or dependencies.
- `chore`: Performs maintenance that does not fit another category.

Keep commit subjects concise and descriptive. Additional context
should be included in the commit body when necessary.

## Developer Certificate of Origin

All contributions must comply with the Developer Certificate of Origin
(DCO), version 1.1.

By contributing, you certify that you have the right to submit your
work under the project's license.

Every commit submitted for review must contain a `Signed-off-by` trailer
identifying the contributor.

Use the `-s` option when creating commits:

    git commit -s

A sign-off should look like:

    Signed-off-by: Contributor Name <contributor@example.com>

The sign-off must use your real name and a valid email address.

Contributions containing commits without the required sign-off may be
rejected or returned for correction.

See the root-level `DCO` file for the complete certificate text.

## Submitting Contributions

Blueprint uses an email-based contribution process inspired by the
Linux kernel development workflow.

Contributions are submitted by email rather than through hosted pull
requests or emailed patch files.

### Preparing a Submission

Before submitting:

1. Ensure your branch is based on the latest applicable `main`.
2. Review your changes and remove unrelated modifications.
3. Run the relevant tests and development checks.
4. Verify that every commit contains the required DCO sign-off.
5. Create an annotated, cryptographically signed Git tag pointing to
   the commit you want reviewed.

For example:

    git tag -s contribution/example -m "Contribution: example"

The tag must identify the exact commit being submitted for review.

### Sending the Submission

Send an email to:

**development@gotcode.org**

Include:

- A brief description of the proposed contribution.
- The purpose and motivation for the changes.
- The Git repository containing the contribution.
- The name of the signed tag identifying the proposed commit.
- Any relevant testing information or additional context.

The referenced repository and tag must be accessible to the
maintainers so the contribution can be retrieved and reviewed.

Do not attach patch files as a substitute for the Git submission.

### Review Process

Submitted contributions are reviewed by the project maintainers.

Review may include:

- Examining the proposed changes and commit history.
- Verifying DCO sign-offs.
- Verifying the signed Git tag.
- Reviewing implementation quality and project conventions.
- Running tests and other applicable checks.
- Requesting clarification or changes when necessary.

Maintainers may accept, reject, or request revisions to a contribution.

Acceptance is determined by the project maintainers. Submitting a
contribution does not guarantee that it will be merged.

### Revisions

If changes are requested, update your contribution and create a new
signed tag identifying the revised commit.

Reference the original submission when sending the updated contribution
so maintainers can follow the review history.

Previously submitted tags should not be silently moved or replaced.

### Merging

Accepted contributions are merged into the project's development
history by the maintainers.

Maintainers reserve the right to make minor adjustments necessary
for integration, provided the original contribution and its
attribution are preserved.

## Reporting Bugs and Requesting Features

Bug reports, feature requests, and general development inquiries can
be sent to:

**development@gotcode.org**

Please include enough information to understand the issue or request.

For bug reports, useful information includes:

- A description of the problem.
- Steps to reproduce the issue.
- Expected and actual behavior.
- Relevant logs or error messages.
- Environment and version information.

Please do not include credentials, sensitive personal information,
or confidential production data.

## Security Vulnerabilities

Security vulnerabilities must be reported privately.

Do not submit security vulnerabilities through public discussions,
issues, or general development correspondence.

See [SECURITY.md](SECURITY.md) for reporting instructions.

## License

By submitting a contribution, you agree that it is provided under
the project's licensing terms.

Blueprint is distributed under the GNU Affero General Public License
v3.0 only (AGPL-3.0-only).

All contributions must comply with the project's license and the
Developer Certificate of Origin.
