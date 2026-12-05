# ci-workflows (proposed public repo: AbdulkareemKR/ci-workflows)

Shared, reusable GitHub Actions workflows. **Every job runs on our own self-hosted runners** (`[self-hosted, contabo]`,
`contabo-docker`, `contabo-deploy`). Nothing runs on GitHub-hosted runners, so it costs 0 Actions minutes.
It must be public so private repos in other accounts (sadacompany, Enjad, Letaskono-Elaiha) can call it; it contains no secrets.

| Workflow | What it checks | Runner class |
|---|---|---|
| `security.yml` | one `scans` job (one runner): gitleaks (new commits), osv-scanner (new vulns vs base), Semgrep CE (`--baseline-commit`), actionlint + zizmor, dependency-review (public repos), Syft SBOM | contabo |
| `node.yml` | frozen install, required scripts exist, lint, Prettier check, `tsc --noEmit`, unit tests + coverage summary, build (Next cache), `test:smoke` against the built app if the repo defines it, optional Postgres integration tests, optional Playwright smoke, optional expo-doctor | contabo / contabo-docker |
| `python.yml` | ruff lint + format, pytest + coverage (fails if no tests), optional mypy, optional Postgres | contabo / contabo-docker |
| `static.yml` | html-validate, build if package.json | contabo |
| `container.yml` | docker build in a private dind, Trivy (binary, checksum-pinned), image SBOM | contabo-docker |
| `deploy-coolify.yml` | verify ci-gate green + commit on default branch, pin Coolify app to that SHA, deploy, wait, health check | contabo-deploy |
| `deploy-ssh.yml` | verify ci-gate green, ssh to the forced-command gate (re-verifies), health check | contabo-deploy |

Rules baked in: every action pinned by full SHA, `permissions: {}` at top and least privilege per job,
`persist-credentials: false`, all tool binaries checksum-pinned, artifacts kept 7 days (stays inside the free storage quota).
Release: tag `v1`, then callers pin `@<commit sha> # v1`.
Validated with actionlint and zizmor (no findings above "low").

## Use from a repo
```yaml
jobs:
  node:
    uses: AbdulkareemKR/ci-workflows/.github/workflows/node.yml@<sha> # v1
    permissions: { contents: read }
  security:
    uses: AbdulkareemKR/ci-workflows/.github/workflows/security.yml@<sha> # v1
    permissions: { contents: read }
  ci-gate:          # the single check deploys look for
    if: always()
    needs: [node, security]
    runs-on: [self-hosted, contabo]
    steps:
      - env: { NEEDS: "${{ toJSON(needs) }}" }
        run: echo "$NEEDS" | jq -e 'to_entries | all(.value.result == "success")'
```
Deploy jobs (`deploy-ssh.yml`, `deploy-coolify.yml`) must `needs: ci-gate`; the target server re-checks the gate itself.

## License
MIT
