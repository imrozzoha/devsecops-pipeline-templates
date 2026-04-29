# devsecops-pipeline-templates

Reusable GitHub Actions workflows for DevSecOps — plug security scanning into any repo in minutes. Each workflow is independently callable or use the full pipeline to run everything in parallel.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Workflows

| Workflow | Scanner | What it checks |
|----------|---------|----------------|
| [sast.yml](.github/workflows/sast.yml) | Semgrep + Bandit | Source code vulnerabilities (all languages + Python-specific) |
| [container-scan.yml](.github/workflows/container-scan.yml) | Trivy | Container image CVEs |
| [iac-scan.yml](.github/workflows/iac-scan.yml) | Checkov | Terraform, CloudFormation, Kubernetes misconfigurations |
| [secret-scan.yml](.github/workflows/secret-scan.yml) | Gitleaks | Hardcoded secrets and credentials |
| [devsecops-full.yml](.github/workflows/devsecops-full.yml) | All of the above | Full parallel security pipeline |

All workflows:
- Upload results to the **GitHub Security tab** as SARIF (requires `security-events: write`)
- Support `fail-on-findings` toggle (non-blocking by default — shift left without breaking builds)
- Are independently versioned via Git tags

---

## Architecture

```
Your repo CI trigger (push, pull_request, schedule)
        │
        ▼
uses: imrozzoha/devsecops-pipeline-templates/.github/workflows/devsecops-full.yml@v1
        │
        ├── semgrep    (parallel)  → SARIF → GitHub Security
        ├── bandit     (parallel)  → SARIF → GitHub Security
        ├── trivy      (parallel)  → SARIF → GitHub Security
        ├── checkov    (parallel)  → SARIF → GitHub Security
        └── gitleaks   (parallel)  → GitHub Security
```

---

## Usage

### Full pipeline (recommended)

```yaml
# .github/workflows/security.yml in YOUR repo
name: Security

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 2 * * 1'  # weekly Monday 2am

jobs:
  devsecops:
    uses: imrozzoha/devsecops-pipeline-templates/.github/workflows/devsecops-full.yml@v1
    with:
      working-directory: '.'
      iac-framework: 'terraform'
      upload-sarif: true
      fail-on-findings: false  # non-blocking; findings visible in Security tab
    secrets:
      SEMGREP_APP_TOKEN: ${{ secrets.SEMGREP_APP_TOKEN }}  # optional
      GITLEAKS_LICENSE: ${{ secrets.GITLEAKS_LICENSE }}    # optional (public repos)
```

### Individual workflows

**SAST only:**
```yaml
jobs:
  sast:
    uses: imrozzoha/devsecops-pipeline-templates/.github/workflows/sast.yml@v1
    with:
      semgrep-rules: 'p/python'
      fail-on-findings: true
```

**Container scan on every image build:**
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build image
        run: docker build -t myapp:${{ github.sha }} .

  scan:
    needs: build
    uses: imrozzoha/devsecops-pipeline-templates/.github/workflows/container-scan.yml@v1
    with:
      image-ref: myapp:${{ github.sha }}
      severity: 'CRITICAL,HIGH'
      fail-on-findings: true
```

**IaC scan on Terraform changes:**
```yaml
on:
  push:
    paths: ['infra/**']

jobs:
  iac:
    uses: imrozzoha/devsecops-pipeline-templates/.github/workflows/iac-scan.yml@v1
    with:
      directory: 'infra'
      framework: 'terraform'
      fail-on-findings: true
```

**Secret scan on every PR (blocking):**
```yaml
on: [pull_request]

jobs:
  secrets:
    uses: imrozzoha/devsecops-pipeline-templates/.github/workflows/secret-scan.yml@v1
    with:
      fail-on-findings: true
      log-opts: 'origin/main..HEAD'  # only scan PR commits
```

---

## Inputs reference

### `sast.yml`

| Input | Description | Default |
|-------|-------------|---------|
| `working-directory` | Directory to scan | `.` |
| `python-version` | Python version for Bandit | `3.12` |
| `semgrep-rules` | Semgrep ruleset | `auto` |
| `upload-sarif` | Upload to GitHub Security | `true` |
| `fail-on-findings` | Fail on findings | `false` |

### `container-scan.yml`

| Input | Description | Default |
|-------|-------------|---------|
| `image-ref` | Image to scan (required) | — |
| `severity` | Severity filter | `CRITICAL,HIGH` |
| `scan-type` | `image`, `fs`, or `repo` | `image` |
| `upload-sarif` | Upload to GitHub Security | `true` |
| `fail-on-findings` | Fail on findings | `false` |
| `ignore-unfixed` | Skip CVEs with no fix | `true` |

### `iac-scan.yml`

| Input | Description | Default |
|-------|-------------|---------|
| `directory` | Directory to scan | `.` |
| `framework` | `terraform`, `cloudformation`, `kubernetes`, `helm`, `all` | `all` |
| `upload-sarif` | Upload to GitHub Security | `true` |
| `fail-on-findings` | Fail on findings | `false` |
| `soft-fail-severity` | Treat findings ≤ this as warnings | `LOW` |

### `secret-scan.yml`

| Input | Description | Default |
|-------|-------------|---------|
| `config-path` | Path to `.gitleaks.toml` | `''` (built-in) |
| `fail-on-findings` | Fail on findings | `true` |
| `log-opts` | Git log scope (e.g. `HEAD~1..HEAD`) | `''` (full history) |

### `devsecops-full.yml`

All inputs from the individual workflows above, plus:

| Input | Description | Default |
|-------|-------------|---------|
| `image-ref` | Container image (leave empty to skip Trivy) | `''` |
| `container-severity` | Trivy severity filter | `CRITICAL,HIGH` |

---

## Secrets

| Secret | Used by | Required |
|--------|---------|----------|
| `SEMGREP_APP_TOKEN` | Semgrep | No (anonymous scan if omitted) |
| `GITLEAKS_LICENSE` | Gitleaks | No (free for public repos) |

`GITHUB_TOKEN` is provided automatically — no configuration needed.

---

## Gitleaks config

A [`.gitleaks.toml`](.gitleaks.toml) is included to reduce false positives common in IaC and DevSecOps repos (Terraform example ARNs, `${{ }}` expressions, README snippets). Copy it to your repo root and pass `config-path: .gitleaks.toml` to the secret scan workflow.

---

## Viewing results

All SARIF uploads appear in **GitHub → Security → Code scanning alerts**. Findings are annotated directly on PRs when `upload-sarif: true`.

---

## Real-world usage

These workflow patterns are used across Imrozzoha's production infrastructure at Commonwealth Bank and his open-source projects — including the [imrozzoha.com](https://imrozzoha.com) portfolio CI/CD pipeline which uses GitHub Actions to build, scan, and deploy to AWS S3 + CloudFront.

---

## Related projects

- [terraform-aws-bedrock-guardrails](https://github.com/imrozzoha/terraform-aws-bedrock-guardrails) — Security controls for AI pipelines
- [terraform-aws-serverless-api](https://github.com/imrozzoha/terraform-aws-serverless-api) — Serverless API with least-privilege IAM
- [aws-bedrock-rag-pipeline](https://github.com/imrozzoha/aws-bedrock-rag-pipeline) — Production RAG pipeline starter

---

## License

MIT — see [LICENSE](LICENSE).

---

## Author

**Imrozzoha Chowdhury** — Senior Staff DevSecOps & Platform Engineer
[imrozzoha.com](https://imrozzoha.com) · [LinkedIn](https://linkedin.com/in/imrozzoha)
