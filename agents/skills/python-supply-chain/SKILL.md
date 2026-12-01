---
name: python-supply-chain
description: Harden Python (uv) and GitHub Actions supply chains. Use when auditing CI or dependency security, hash-pinning GitHub Actions, tools, or binary downloads, configuring dependency cooldowns, locking PEP 723 scripts, or setting up PyPI Trusted Publishing.
---

# Python supply-chain hardening

Harden Python projects managed with `uv` and GitHub Actions against compromised
maintainer accounts, hijacked CI pipelines, mutable tags, and malicious
releases. Work in four steps: audit, confirm trade-offs, apply and verify, then
hand off manual admin steps.

## 1. Audit the repository

Inspect the project before editing anything:

- `pyproject.toml` and `uv.lock` (`exclude-newer`, `no-build`, dependency
  groups).
- `.github/workflows/*.yml` and `*.yaml` (action pins, `uvx` calls, `UV_LOCKED`,
  binary downloads, publish jobs, permissions, triggers).
- Dependency updater config (`.github/dependabot.yml`, `renovate.json`, or
  `.renovaterc*`).
- Standalone Python scripts containing `# /// script` (PEP 723 metadata) and
  whether matching `<script>.lock` files exist.
- Local and CI `uv` versions (`uv --version` and workflow pins) to verify
  support for relative `exclude-newer` durations and `no-build`.

Run `zizmor` on the repository if available (prefer an installed or locked
binary; otherwise ask before running `uvx zizmor .`). Let `zizmor` own CI
security linting rather than manually re-checking its rule set.

Present a compact gap table classifying each control as **present**,
**automatable**, **needs decision**, or **manual admin step**.

Finish this step when every listed surface has been inspected, `zizmor` results
are captured (or its absence noted), and the gap table accounts for every
finding.

## 2. Confirm trade-offs

Ask once for project-level decisions that change workflow behaviour or can break
builds:

- **Cooldown window**: default `3d` for `exclude-newer` and updater cooldowns,
  plus any package requiring an immediate override.
- **Disallow source builds (`no-build = true`)**: defense in depth that blocks
  running build backends from sdists, but fails for packages lacking wheels on
  target platforms unless exempted via `no-binary-package`.
- **Enforce lockfiles in CI (`UV_LOCKED: 1`)**: safe on workflows that should
  fail when `uv.lock` is stale; skip on workflows that intentionally resolve or
  upgrade dependencies.
- **Dependency updater**: update whichever tool the repository already uses
  (Dependabot or Renovate); confirm before introducing a new one.
- **PyPI Trusted Publishing**: confirm whether the project publishes to PyPI
  and is ready to migrate off API tokens.

Finish this step when every applicable trade-off is approved or explicitly
skipped.

## 3. Apply automatable hardening

Apply only approved controls, keeping changes scoped to supply-chain hardening.

### Pin GitHub Actions and fix zizmor findings

Pin Git repository `uses:` references that take an `@ref` to a full
40-character commit SHA. Keep the version tag as a trailing comment:

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
```

Leave local action and reusable workflow paths unchanged. Pin `docker://`
references by image digest, not by Git commit SHA.

Prefer `pinact run` when installed. Otherwise resolve each tag's target commit
SHA with `gh api` (dereferencing annotated tags to the underlying commit SHA).
Check whether third-party actions download unpinned binaries or accept explicit
checksum inputs.

Remediate `zizmor` findings (such as mutable tags, missing Trusted Publishing,
overbroad permissions, and dangerous triggers like `pull_request_target`,
`workflow_run`, or `issue_comment`).

### Configure dependency cooldowns

In `pyproject.toml`, set a cooldown window and use `exclude-newer-package` when
an urgent patch or exception is required:

```toml
[tool.uv]
exclude-newer = "3d"
# Override per package with an ISO-8601 timestamp or `false` to exempt:
# exclude-newer-package = { markupsafe = false, tqdm = "2026-11-20T00:00:00Z" }
```

Match the cooldown in the repository's existing dependency updater:

- **Dependabot** (`.github/dependabot.yml`): set `default-days` to the
  approved number of days.

```yaml
version: 2
updates:
  - package-ecosystem: "uv"
    directory: "/"
    schedule:
      interval: "daily"
    cooldown:
      default-days: 3
```

- **Renovate** (`renovate.json`), for the default three-day cooldown:

```json
{
  "extends": ["security:minimumReleaseAgePypi"]
}
```

For a different cooldown, use a `packageRules` entry with
`"matchDatasources": ["pypi"]` and `"minimumReleaseAge"` set to the approved
duration, such as `"7 days"`, instead of the preset.

### Pin CI tools and enforce lockfiles

Replace unpinned `uvx <tool>` calls in CI workflows with locked dependency
groups:

1. Give the user the command below and wait for them to add the tool to its
   own dependency group.

   ```bash
   uv add --group <tool> <tool>
   ```

2. Run it in CI from the lockfile in isolation:

   ```bash
   uv run --locked --only-group <tool> --isolated <tool> <args>
   ```

Set `UV_LOCKED` for workflow-wide enforcement on commands that support
`--locked`. Leave it unset in jobs that intentionally update dependencies:

```yaml
env:
  UV_LOCKED: 1
```

### Lock PEP 723 scripts

For every standalone script with inline `# /// script` dependencies, generate a
hash-pinned script lockfile and track it in git:

```bash
uv lock --script path/to/script.py
```

Ensure CI invocations of locked scripts run with `--locked` or `UV_LOCKED=1`.

### Disallow source distribution builds (opt-in)

When approved, add to `pyproject.toml`:

```toml
[tool.uv]
no-build = true
# Exempt specific packages that must build from source:
# no-binary-package = ["example-pkg"]
```

Verify resolution across the project's dependencies; add `no-binary-package`
exemptions only for packages that genuinely lack wheels and confirm each
exemption with the user.

### Verify downloaded binaries

Whenever a shell script, Dockerfile, Python script, or custom GitHub Action
downloads an archive or executable from a URL, verify its SHA-256 hash before
extracting or running it:

- **Bash** (with `set -e`):

  ```bash
  printf '%s  %s\n' "$expected" "$archive" | sha256sum -c -
  ```

- **Python 3.11+**:

  ```python
  with archive.open("rb") as file:
      actual = hashlib.file_digest(file, "sha256").hexdigest()
  if actual != expected:
      raise RuntimeError(f"{archive}: Expected SHA-256 {expected}, got {actual}")
  ```

- **TypeScript (GitHub Actions)**:

  ```ts
  const actual = createHash("sha256")
    .update(await readFile(archive))
    .digest("hex");
  if (actual !== expected) {
    throw new Error(`${archive}: Expected SHA-256 ${expected}, got ${actual}`);
  }
  ```

For custom actions that wrap multiple tool releases, store a version-to-hash
manifest in the repository.

### Migrate PyPI publishing to Trusted Publishing

Replace the PyPI API token with OIDC, which gives the publish job short-lived
credentials. Merge these fields into the existing publish job:

```yaml
jobs:
  publish:
    environment:
      name: pypi
    permissions:
      id-token: write
```

Keep the job's runner, pinned `uv` setup, and step that builds or downloads
the wheel and source distribution into `dist/`. Use `uv publish` for the
upload step. Remove the old token secret reference once Trusted Publishing is
configured on PyPI.

Finish this step when every approved control is applied and no unrequested
changes are present in the diff.

## 4. Verify and hand off manual steps

Run verification checks:

1. Run `uv lock` after editing `pyproject.toml`, then verify with
   `uv lock --check` and `uv sync --locked` that `exclude-newer` and `no-build`
   resolve cleanly.
2. Re-run `zizmor` and confirm every targeted CI finding is resolved.
3. Run the repository's test suite and `git diff --check`.

Report only the remaining manual UI/admin settings that apply to this
repository:

- **GitHub Actions permissions**: restrict the repository or organization to
  SHA-pinned actions only.
- **Release environment protection**: require reviewer approval on the release
  environment (such as `pypi`) and prevent self-approvals.
- **PyPI Trusted Publisher**: register the repository, workflow filename, and
  environment on PyPI, then revoke and remove legacy PyPI API tokens from
  GitHub Secrets.

Stop after local edits and verification unless the user explicitly asks to
commit or push.

Finish this step when all local checks pass and every remaining manual step is
listed clearly for the user.
