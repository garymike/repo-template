# Changelog

All notable changes to this project are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

See [RELEASING.md](RELEASING.md) for how to cut a release.

---

## [Unreleased]

<!-- Add changes here as you work. Move to a versioned section on release. -->

### Added
- `dependabot.yml`: a `security` group (`applies-to: security-updates`) on every ecosystem entry, the commented ones included, so security fixes arrive as one PR per ecosystem.
- README: a setup step to turn on Dependabot **Malware alerts**, which a new repo starts without.
- `dependabot-automerge.yml` and `dependabot-keep-current.yml`: opt-in auto-merge for Dependabot PRs, by the `automerge:` level in `repo-metadata.yml` (`tested`, `scanned` or `manual`). They call the shared workflows in `garymike/security-workflows`. Off until the repo variable `DEPENDABOT_AUTOMERGE` is `true`; requires "Allow auto-merge" and required checks on `main`. An open issue labelled `automerge-freeze` pauses it.

### Changed
- `security.yml`: every scan takes its runner from the Actions variable `SECURITY_RUNNER`, still `ubuntu-latest` when it is not set. The README has a new setup step on what Actions costs on a private repo.
- `dependabot-keep-current.yml`: runs only for finished checks on Dependabot branches, and its backstop runs once a day instead of every six hours.
- `dependabot.yml`: the `security-workflows` pins get their own group, ahead of the catch-all `github-actions` group, so they arrive as a PR the auto-merge workflow can act on.
- README: the security pipeline table lists all five shared workflows, not two, and names betterleaks, which the secret scan uses, instead of Gitleaks. It also says where to handle a false positive.

### Removed
- `SECURITY.md`, with its `REPO_NAME` placeholder that every new repo had to edit. A repo made from this template now inherits the policy from the account default in `garymike/.github`. The pull request checklist line that asked to update the file is gone too. Outside the `garymike` account nothing is inherited, and the README says what to add.

---

<!-- Example entry:
## [1.0.0] - YYYY-MM-DD

### Added
- Initial release.
-->
