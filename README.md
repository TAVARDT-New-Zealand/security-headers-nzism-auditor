<p align="center">
  <a href="https://ag.tavardt.com/nz/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# HTTP Security Headers & NZISM & IPP 5 Auditor

[![CI](https://github.com/TAVARDT-New-Zealand/security-headers-nzism-auditor/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-New-Zealand/security-headers-nzism-auditor/actions/workflows/ci.yml)
[![TAVARDT Web Diagnostics](https://img.shields.io/badge/TAVARDT-Web%20Diagnostics-1e00ff.svg)](https://tools.tavardt.com/nz/security-headers-check/)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

New Zealand Information Security Manual (NZISM / NCSC-NZ) and Privacy Act 2020 Information Privacy Principle 5 (IPP 5) safeguards

***

## 1. Technical & Regulatory Scope

* **Strict-Transport-Security (HSTS)** (`max-age >= 31536000s`)
* **Content-Security-Policy (CSP)**
* **Clickjacking Defence (X-Frame-Options / frame-ancestors)**
* **X-Content-Type-Options (nosniff)**
* **Referrer-Policy**
* **Permissions-Policy**
* **Server Banner Minimisation (Server / X-Powered-By)**

***

## 2. Quick Start (Zero-Dependency CLI)

```bash
python scanner.py https://your-site.co.nz
python scanner.py https://your-site.co.nz --markdown --strict
```

```text
==============================================================
  TAVARDT: HTTP Security & NZISM & IPP 5 Auditor
==============================================================
  Target: https://your-site.co.nz
  Score:  [####################] 100/100 (Grade A+)
  Status: COMPLIANT (>= 80)
==============================================================
```

***

## 3. GitHub Actions Automation (CI/CD)

```yaml
name: HTTP Security Audit
on: [push, pull_request]

jobs:
  http-security:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-New-Zealand/security-headers-nzism-auditor@v1
        with:
          target: https://your-site.co.nz
          strict: "true"
          format: "markdown"
```

***

## 4. Automated Tests

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

***

## 5. Frequently Asked Questions (Legal & Technical FAQ)

### 1. How do HTTP security headers support NZ Privacy Act 2020 IPP 5?

IPP 5 requires agencies to protect personal information with reasonable security safeguards against loss, unauthorised access, and misuse. Transport and browser headers form the perimeter layer of that protection.

### 2. How does the scanner align with NZISM (NCSC-NZ)?

It validates 1-year HSTS (`31536000`s), CSP, clickjacking controls, `nosniff`, `Referrer-Policy`, `Permissions-Policy`, and server banner minimisation.

### 3. Does `CSP frame-ancestors` satisfy the clickjacking control?

Yes. Both `X-Frame-Options` and `CSP frame-ancestors` are accepted.

### 4. Why are detailed `Server` or `X-Powered-By` headers penalised?

Exposing exact software versions helps automated scanners target known vulnerabilities on public endpoints.

### 5. How can New Zealand teams integrate this into CI/CD?

Configure the GitHub Action with `strict: "true"` to fail builds that score below 80/100.

***

## Useful Links

* **Free Web Analyser:** https://tools.tavardt.com/nz/security-headers-check/
* **Corporate Portal:** https://your-site.co.nz
* **Technical Contact:** https://ag.tavardt.com/nz/contact/

***

## Licence

Distributed under the MIT Licence. See [LICENSE](LICENSE).

© 2027 TAVARDT. All rights reserved.
