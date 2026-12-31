# Workflow-Security 1.26.6.8

**Version:** `1.26.6.8` (also recorded in `VERSION`).  
**License:** [Apache License 2.0](LICENSE) (`Apache-2.0`).

Reusable, fail-closed GitHub Actions security workflow. It centralizes source-code and supply-chain checks, optional CodeQL analysis, release-artifact scanning, OpenSSF Scorecard, and Dependency Review.

## Security coverage

- ClamAV malware signatures, harmless EICAR self-test, and source scan.
- Trivy filesystem, dependency, secret, misconfiguration, and license scans.
- Semgrep security-audit and OWASP Top 10 rules.
- TruffleHog verified-secret detection.
- OSV recursive dependency vulnerability scan.
- zizmor GitHub Actions security audit.
- Super-Linter validation of GitHub Actions and YAML.
- Syft CycloneDX SBOM generation and Grype vulnerability analysis.
- Optional CodeQL analysis with a project-provided manual build command.
- OpenSSF Scorecard and pull-request Dependency Review.
- Optional release archive and OCI image scanning with ClamAV, Trivy, Syft, and Grype.

Every required scanner is enforced by a fail-closed gate. A failed, missing, or skipped required scan fails the reusable workflow. The final gate also queries the caller's Actions run and rejects any failed or skipped step in each required upstream job. Reports (including SARIF outputs) are uploaded as workflow artifacts. zizmor SARIF is also uploaded to GitHub code scanning, so callers must grant `security-events: write`. Scorecard publication to the external Scorecard service and CodeQL's direct upload remain disabled. Findings are not automatically deleted or modified.

## Use from another repository

Call the reusable workflow from a final job that depends on all project jobs. Use `if: always()` so the audit still runs after a failed or skipped prerequisite, and pass the upstream job results so Workflow-Security can reject anything required that did not finish successfully. Pin the reference to a commit SHA:

```yaml
jobs:
  security:
    needs: build-and-test
    permissions:
      actions: read
      contents: read
      pull-requests: read
      security-events: write
    if: always()
    uses: samuel-dev333/Workflow-Security/.github/workflows/security.yml@<COMMIT_SHA>
    with:
      scan_source: true
      upstream_results: ${{ toJSON(needs) }}
      required_upstream_jobs: '{"build-and-test":"Build and test"}'
```

The caller workflow controls when the audit runs (push, pull request, schedule, or manual dispatch).

## Optional CodeQL

For projects that need a manual build, set `enable_codeql: true`, `codeql_languages`, `codeql_build_mode: manual`, and provide `codeql_build_command`. The command is executed in the checked-out caller repository after CodeQL initialization.

## Optional release artifact audit

After a previous job uploads a release artifact, call the same reusable workflow in a dependent job:

```yaml
jobs:
  release-security:
    needs: build-and-package
    permissions:
      actions: read
      contents: read
      pull-requests: read
      security-events: write
    uses: samuel-dev333/Workflow-Security/.github/workflows/security.yml@<COMMIT_SHA>
    with:
      scan_source: false
      scan_artifact: true
      artifact_name: release-candidate
      artifact_image_required: true
      upstream_results: ${{ toJSON(needs) }}
      required_upstream_jobs: '{"build-and-package":"Build and package"}'
```

The artifact audit expects one `.tar.gz` release archive. If `artifact_image_required` is true, it also expects one OCI/Docker image archive ending in `.tar`.

## Security policy

- Read-only auditing: scanners inspect files and dependencies; they do not rewrite project files.
- Fail closed: all configured mandatory scanners must finish successfully.
- Low-severity vulnerability matches are not silently ignored by Grype.
- Third-party Actions are pinned to immutable commit SHAs.
- The workflow never publishes releases or changes repository source code.
