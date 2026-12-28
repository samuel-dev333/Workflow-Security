# Workflow-Security 1.26.1.1

**Version:** `1.26.1.1` (also recorded in `VERSION`).  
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

Every required scanner is enforced by a fail-closed gate. A failed, missing, or skipped required scan fails the reusable workflow. Reports (including SARIF outputs) are uploaded as workflow artifacts. Scorecard publication to the external Scorecard service and CodeQL upload to GitHub code scanning are disabled so the reusable workflow can run with read-only caller permissions. Findings are not automatically deleted or modified.

## Use from another repository

Call the reusable workflow from a job in the repository's workflow file. Pin the reference to a commit SHA:

```yaml
jobs:
  security:
    permissions:
      actions: read
      contents: read
      pull-requests: read
    uses: samuel-dev333/Workflow-Security/.github/workflows/security.yml@6c41ebd87a6d6864a5bbea1e5bae7b82075505c7
    with:
      scan_source: true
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
    uses: samuel-dev333/Workflow-Security/.github/workflows/security.yml@6c41ebd87a6d6864a5bbea1e5bae7b82075505c7
    with:
      scan_source: false
      scan_artifact: true
      artifact_name: release-candidate
      artifact_image_required: true
```

The artifact audit expects one `.tar.gz` release archive. If `artifact_image_required` is true, it also expects one OCI/Docker image archive ending in `.tar`.

## Security policy

- Read-only auditing: scanners inspect files and dependencies; they do not rewrite project files.
- Fail closed: all configured mandatory scanners must finish successfully.
- Low-severity vulnerability matches are not silently ignored by Grype.
- Third-party Actions are pinned to immutable commit SHAs.
- The workflow never publishes releases or changes repository source code.
