# ⚙️ DevSecOps CI/CD Security Automation (`Semgrep SAST & GitHub Actions`)

**DevSecOps / AppSec Engineer:** Rawan Semrin  
**Target Repository:** `OWASP Juice Shop` (`rawan03-ron/juice-shop`)  
**Program:** NCSC — Masar Cybersecurity Training (DevSecOps & CI/CD Security Automation)  
**Tooling & Stack:** `GitHub Actions` | `Semgrep SAST (returntocorp/semgrep)` | `Kali Linux` | `Git CLI`  
**Classification:** `TLP:WHITE` — DevSecOps & Application Security Portfolio Case Study  

---

## 1. Executive Summary & Pipeline Objective

To shift security left within the Software Development Life Cycle (`SDLC`), an automated **Static Application Security Testing (`SAST`)** pipeline was engineered using **GitHub Actions** and **Semgrep** against a forked instance of **OWASP Juice Shop**. Configured to trigger automatically on every `push` event, the workflow enforces a **blocking security quality gate (`--error`)** that halts builds (`Exit Code 1`) whenever critical or high-severity vulnerabilities—such as SQL Injection, Cross-Site Scripting (`XSS`), or insecure cryptographic patterns—are detected in source code.

### Scan Execution Metrics

| Metric | Value / Status | Operational Significance |
| :--- | :---: | :--- |
| **Trigger Event** | `on: [push]` (`master` branch) | Zero-touch automated security scanning on every code commit |
| **SAST Engine & Ruleset** | `Semgrep` (`--config auto --error`) | Applied **`302` curated security rules** across the codebase |
| **Files Analyzed** | **`1,047` source files** (`~100.0%` parsed) | Comprehensive coverage across JavaScript/TypeScript backend & frontend |
| **Security Findings** | **`38` Blocking Vulnerabilities** | Identified known intentional vulnerabilities in OWASP Juice Shop |
| **Pipeline Gate Outcome** | **Failed (`Exit Code 1` — Blocked)** | Expected DevSecOps behavior preventing insecure code promotion |

---

## 2. Step-by-Step Implementation

### Step 1 & 2: Repository Forking, Cloning & Workflow Definition
Forked `juice-shop/juice-shop` to `rawan03-ron/juice-shop`, cloned the repository locally on **Kali Linux**, and authored `.github/workflows/semgrep-sast.yml`:

```yaml
name: Semgrep SAST Scan

on:
  push:
    branches: [ "master", "main" ]

jobs:
  semgrep:
    name: Scan Source Code
    runs-on: ubuntu-latest
    container:
      image: returntocorp/semgrep
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
      - name: Run Semgrep Scan
        run: semgrep scan --config auto --error
```

<p align="center">
  <img src="images/01-git-clone-and-workflow-setup.png" alt="Cloning Juice Shop and Creating Semgrep GitHub Actions Workflow" width="850" />
</p>
---

### Step 3: Authenticated Push & Automated Runner Execution
Committed `.github/workflows/semgrep-sast.yml` and pushed to `origin master` using a scoped **GitHub Personal Access Token (`PAT`)** with `workflow` permissions, immediately triggering the GitHub Actions runner:

```bash
git add .github/workflows/semgrep-sast.yml
git commit -m "Add Semgrep SAST workflow for assignment"
git push origin master
```

<p align="center">
  <img src="images/02-git-push-trigger-pipeline.png" alt="Pushing Workflow Changes to Trigger GitHub Actions" width="850" />
</p>
<p align="center">
  <img src="images/03-github-actions-workflow-run.png" alt="GitHub Actions Dashboard Showing Triggered Semgrep SAST Scan" width="850" />
</p>

---

## 3. Runner Console Logs & Security Gate Analysis

The containerized Semgrep runner completed static analysis in `53 seconds`, scanning **`1,047` tracked files** against **`302` rules** and flagging **`38` blocking security findings**. Because `--error` was enforced, Semgrep exited with **`Exit Code 1`**, successfully blocking the pipeline from passing vulnerable code downstream.

<p align="center">
  <img src="images/04-semgrep-scan-summary-logs.png" alt="Semgrep SAST Scan Summary Logs Showing 38 Blocking Findings" width="850" />
</p>

---

## 4. DevSecOps Enhancements & Best Practices

1. **Pull Request (`PR`) Differential Scanning:** Extend the trigger (`on: [push, pull_request]`) using `semgrep ci` so developers receive inline PR review comments highlighting newly introduced vulnerabilities before merging.
2. **SARIF Integration with GitHub Code Scanning:** Export results in `SARIF` format (`--sarif -o semgrep.sarif`) and upload via `github/codeql-action/upload-sarif` to centralize triage in the **GitHub Security** tab.
3. **Custom Rule Enforcement:** Author organization-specific YAML rules targeting Bazaarjo's internal frameworks (e.g., banning `subprocess(..., shell=True)`, hardcoded secrets, and unparameterized SQL queries).
