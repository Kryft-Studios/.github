# Kryft Studios Governance

This document describes how Kryft Studios projects are maintained, how technical decisions are made, and how responsibilities are shared across the organization.

## Organization Structure

Kryft Studios is organized around three primary roles:

### Founder

The Founder is responsible for the overall direction of Kryft Studios and has final authority over organization-wide decisions.

### Maintainers Team

The Maintainers Team consists of trusted contributors responsible for maintaining Kryft Studios projects.

Maintainers may review and merge pull requests, manage issues, make routine technical decisions, and help guide the development of projects they maintain.

### Contributors

Contributors are community members who contribute code, documentation, bug reports, ideas, testing, or other improvements to Kryft Studios projects.

Contributors do not need to be Maintainers to make meaningful contributions.

## Who Maintains Kryft Projects?

Kryft Studios projects are maintained by:

* YTCaplente
* ObiloxYT
* Members of the Maintainers Team

Individual projects may have additional maintainers or project-specific rules.

A project maintainer is expected to understand the project they maintain and make decisions that are consistent with its goals and technical direction.

## Maintainer Responsibilities

Maintainers are responsible for keeping projects healthy and moving forward.

Their responsibilities include:

* Reviewing and merging pull requests.
* Reviewing reported bugs and feature requests.
* Maintaining project documentation.
* Keeping dependencies and build systems reasonably up to date.
* Ensuring contributions meet project standards.
* Helping contributors understand project architecture and conventions.
* Making routine technical decisions.
* Watching for regressions and breaking changes.
* Communicating significant changes to contributors and users.
* Maintaining a respectful and constructive development environment.

Maintainers are trusted to use their judgment. They are not expected to agree on every technical detail.

## Pull Request Review

Pull requests should normally be reviewed by at least one maintainer before being merged.

For small changes, such as documentation fixes, typo corrections, or straightforward maintenance, a maintainer may approve and merge the change without additional review.

For larger changes, maintainers should consider:

* Correctness
* Performance
* Maintainability
* Compatibility
* Security
* Project architecture
* Testing
* Documentation

A maintainer may request changes before approving a pull request.

No contribution is guaranteed to be merged simply because it works. Maintainers may decline changes that do not fit a project's goals or architecture.

## Major Technical Decisions

Major technical decisions should be discussed openly among the relevant maintainers before implementation whenever practical.

Examples include:

* Major architectural changes
* Replacing important dependencies
* Changing public APIs
* Introducing a new runtime or compiler
* Changing a project's supported platforms
* Large performance-related redesigns
* Changes that affect multiple Kryft projects

For project-specific decisions, the project's maintainers have primary responsibility.

For decisions affecting the wider Kryft Studios ecosystem, the Maintainers Team should discuss the change together.

If consensus cannot be reached, the Founder has final authority.

## Breaking Changes

Breaking changes should be clearly identified and communicated before release whenever practical.

Projects using semantic versioning should generally use a major version increment for breaking public API changes.

Breaking changes should include appropriate release notes or migration documentation when users are expected to modify their code.

Unexpected breaking changes should be treated as bugs where appropriate and addressed as soon as reasonably possible.

Kryft Studios may occasionally introduce breaking changes when they are necessary for the long-term direction of a project.

## Package and Project Ownership

Beginning **August 22, 2026**, all new public npm packages created under the Kryft Studios ecosystem will have their own npm organization.

For example:

```text
@packagename/main
```

rather than placing every package directly under a single shared package namespace.

This structure is intended to prevent all packages from being owned by a single individual and to allow individual projects and package ecosystems to have clearer ownership.

Existing packages may continue using their current ownership structure unless they are intentionally migrated.

Individual package organizations may establish their own maintainers and governance while remaining part of the wider Kryft Studios ecosystem.

## Handling Disputes

Technical disagreements should first be resolved through discussion between the people involved.

If a disagreement concerns a specific project, the project's maintainers should attempt to resolve it.

If the disagreement affects the wider organization or cannot be resolved by the relevant maintainers, the Founder may make the final decision.

Personal attacks, harassment, or intentionally disruptive behavior are not acceptable ways to resolve technical disagreements.

The goal of governance is to resolve disagreements and keep projects moving, not to win arguments.

## Security and Emergency Decisions

Security vulnerabilities should be handled privately whenever publicly disclosing the issue could put users or projects at risk.

Security reports should follow the instructions provided in `SECURITY.md`.

For serious security incidents, the Founder and relevant maintainers may take immediate action without waiting for normal review procedures.

Emergency actions may include:

* Disabling affected functionality
* Removing compromised releases
* Revoking credentials or access
* Publishing security fixes
* Temporarily restricting repository permissions
* Taking other actions necessary to protect users or the organization

Emergency decisions should be documented and reviewed afterward when practical.

## Changes to This Governance

This governance document may be updated as Kryft Studios grows.

Changes to organization-wide governance should be discussed with the Maintainers Team and approved by the Founder.

Project-specific governance may be established by individual projects as long as it does not conflict with organization-wide policies.

## Final Authority

Kryft Studios aims to operate through collaboration, transparency, and trust.

The Maintainers Team is trusted to manage projects and make technical decisions.

When an organization-wide decision cannot reasonably be resolved through discussion, the Founder has final authority.

This authority exists to provide a clear decision-making path, not to replace collaboration.
