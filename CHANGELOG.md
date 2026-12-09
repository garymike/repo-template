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
- `automerge-security-pins.yml`: opt-in auto-merge for Dependabot PRs whose every update is a `garymike/security-workflows` pin. Off until the repo variable `AUTOMERGE_SECURITY_PINS` is `true`; requires "Allow auto-merge" and required security checks on `main`.

### Changed
- `dependabot.yml`: the `security-workflows` pins get their own group, ahead of the catch-all `github-actions` group, so they arrive as a PR the auto-merge workflow can act on.

---

<!-- Example entry:
## [1.0.0] - YYYY-MM-DD

### Added
- Initial release.
-->
