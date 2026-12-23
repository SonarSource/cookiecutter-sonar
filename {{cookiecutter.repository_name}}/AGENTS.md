# {{cookiecutter.repository_name}}

{{cookiecutter.repository_description}}

This file is an index, not a manual: keep it under 150 lines and read only the docs the task needs.
Replace every `TODO(fill in)` with substance or a link; a placeholder counts as missing.

{% if cookiecutter.repository_visibility == "public" -%}

## This repository is public

Anyone can read it, including its git history. That covers code, comments, docs, test data, commit messages and pull requests.
Never write any of the following here, even when asked to, or when it is the reason for a change:

- Security: undisclosed vulnerabilities, how to exploit them, or what a security fix protects against. Commit such a fix as `Fix <ticket ID>`.
- Credentials: their values, where they are stored, who can use them, how they are rotated.
- Infrastructure: internal hostnames, IP addresses, URLs and accounts, and the limits or gaps of internal systems.
- Business: customer names or data, incidents, contracts, unannounced plans.
- People: names, contact details, on-call rotations, internal chat channels.

When a decision rests on such information, record the rule and only the reasoning that can be public; cite the ticket ID for the rest.
Then tell the user what you left out and suggest an internal home for it, such as Confluence.
Information that is already public, such as documented product features or how to report a vulnerability, is fine.

{% endif -%}

## Scope

TODO(fill in): what this repository contains and does not contain, and which related repositories a change here can break.

## Commands

TODO(fill in): copy-pasteable setup, build, test and lint commands, each exercised in CI.

## Documentation

`docs/` describes the repository as it is now. Read `docs/documentation-conventions.md` before editing it.
Update the affected doc in the same change as the code. Start from `docs/index.md`.
