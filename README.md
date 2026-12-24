# repo-template

A GitHub repository template pre-wired with security defaults. Every new repo created from this template starts with:

- **Secret scanning** with betterleaks on every PR, plus a weekly scan of `main`
- **Dependabot** configuration (uncomment the ecosystems you use), with security fixes grouped into one PR per ecosystem
- **Opt-in Dependabot auto-merge**, gated by the repo's required checks and its `automerge:` level — off until you turn it on (step 7 below)
- **Weekly security audit** via [garymike/security-workflows](https://github.com/garymike/security-workflows)
- **Security policy** — inherited from the account default in [garymike/.github](https://github.com/garymike/.github), so there is no `SECURITY.md` to edit. Add one only when a repo needs its own: supported versions, or a different way to report. Outside the `garymike` account nothing is inherited, so add a `SECURITY.md`, or a default one in your own public `.github` repository
- **`.github/repo-metadata.yml`** — visibility intent declaration checked by the weekly audit
- **PR template** — checklist covering secrets, tests, and security impact
- **`.editorconfig`** — consistent formatting defaults
- **`.gitignore`** — covers `.env`, keys, certs, common build artifacts
- **`CHANGELOG.md` + `RELEASING.md`** — release tracking via semver tags, an in-tree changelog, and GitHub Releases

## Using this template

Click **Use this template** → **Create a new repository** on GitHub, or:

```bash
gh repo create <name> --template garymike/repo-template --private
```

After creating your repo, do these things:

1. **Update `.github/repo-metadata.yml`** — set `visibility:` to `public` or `private` and replace the `purpose:` placeholder with a one-line description of the repo.
2. **Update `README.md`** — replace this file with your project's README.
3. **Update `.github/dependabot.yml`** — uncomment the package ecosystems your project uses. Keep the `security` group (`applies-to: security-updates`) on every entry, including any you add.
4. **Reset `CHANGELOG.md`** — keep the `Unreleased` heading and clear the scaffold note as you add real changes. See [RELEASING.md](RELEASING.md) for how to cut a release.
5. **Private repos: check what Actions will cost.** Hosted runners are free on public repos, but on a private one every job bills at least a minute, on every PR.
   - If you have a disposable self-hosted runner that serves this repo, run `gh variable set SECURITY_RUNNER --body <label>` and the security scans use it. Let the runner serve the repo first, or the scans wait in the queue. Delete the variable to go back to hosted runners, and always do that before making the repo public.
   - In your own CI, prefer one job over several short ones. If `main` requires PRs to be up to date, skip the run after each merge: it tests the same code again.
6. **Turn on Malware alerts** — **Settings → Advanced Security → Dependabot → Malware alerts**. A template copies files, not settings, so a new repo starts with it off, and no API can switch it on.
7. **Optional: auto-merge Dependabot PRs.** Set `automerge:` in `.github/repo-metadata.yml`:
   - `tested`: minor and patch updates in every ecosystem, and grouped security updates of any size, majors included. Use it only when `main` requires checks that run the code (tests, a type check, a build).
   - `scanned`: GitHub Actions and minor/patch security updates only. Use it when the required checks are scans.
   - `manual`: nothing.

   Other majors wait for you, and so does a minor update below 1.0 or an Actions update to a workflow that can reach a secret or publish. Then make `main` require checks, turn on **Settings → General → Allow auto-merge**, and run `gh variable set DEPENDABOT_AUTOMERGE --body true`. The workflow refuses to act on a branch with no required checks, because auto-merge there would merge at once, untested. See the header of `.github/workflows/dependabot-automerge.yml`.

   If `main` requires branches to be up to date, also run `gh variable set AUTOMERGE_DISPATCH --body "ci.yml security.yml"`, listing every workflow file whose jobs are required checks, and give each of them a `workflow_dispatch:` trigger. `.github/workflows/dependabot-keep-current.yml` then updates the oldest auto-merge PR that falls behind and re-runs its checks, one PR at a time; without it, every auto-merge leaves the rest of the queue waiting.

   To pause auto-merge, open an issue labelled `automerge-freeze`; close it to resume, then comment `@dependabot rebase` on any PR it switched off. A template does not copy labels, so create it once: `gh label create automerge-freeze --description "Pauses Dependabot auto-merge while open"`.

## Security pipeline

`.github/workflows/security.yml` calls five reusable workflows in [garymike/security-workflows](https://github.com/garymike/security-workflows):

| Workflow | Trigger | What it checks |
|---|---|---|
| `security-scan.yml` | PR, weekly + manual | Secrets (betterleaks), unpinned actions, a security policy (its own or the inherited default) |
| `gha-security.yml` | PR, weekly + manual | Workflow files: injection, excessive permissions, unpinned actions (zizmor, actionlint) |
| `sast.yml` | PR, weekly + manual | Code, with Semgrep's default rules |
| `iac-security.yml` | PR, weekly + manual | Dockerfiles, Bicep, Terraform and pipelines (Checkov) |
| `security-audit.yml` | weekly + manual | Dependabot, Actions permissions, branch protection, delete-on-merge |

`.github/workflows/codeql.yml` adds CodeQL. It starts with the workflow files only, so add your repo's languages to its matrix.

If the secret scan flags a value that is not secret, see [what to do with a false positive](https://github.com/garymike/security-workflows#what-do-i-do-with-a-false-positive-in-the-secret-scan).

The weekly [Claude security audit skill](https://github.com/garymike/skills) runs across all repos and catches anything the per-repo GHA can't see — new repos missing the template, account-level drift, OAuth/PAT hygiene.
