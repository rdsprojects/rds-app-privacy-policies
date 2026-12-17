# RDS TECH FACT — App Privacy Policies (`rds-app-privacy-policies`)

Standalone, static HTML5 + CSS privacy policy repository for mobile applications published by **RDS TECH FACT**.

This repository is completely independent from `rds-tech-fact-site` and requires no JavaScript, frameworks, build steps, databases, or external font/script dependencies.

## Published URLs (GitHub Pages)

- **Privacy Policy Directory:** `https://rdsprojects.github.io/rds-app-privacy-policies/`
- **RDSPy – Python & SQL Learning:** `https://rdsprojects.github.io/rds-app-privacy-policies/rdspy/`

## Repository Structure

```text
rds-app-privacy-policies/
├── .nojekyll
├── README.md
├── index.html
└── rdspy/
    └── index.html
```

- `.nojekyll`: Disables GitHub Pages Jekyll processing so static directories and files are served directly as authored.
- `index.html`: RDS TECH FACT Privacy Policy Directory linking to active application policies using relative paths (`./rdspy/`).
- `rdspy/index.html`: Complete, standalone nine-section Privacy Policy for **RDSPy – Python & SQL Learning** (Effective Date: `20 November 2026` / `2026-11-20`, contact: `rdsprojectmyself@gmail.com`).

## Deploying to GitHub Pages (`rdsprojects/rds-app-privacy-policies`)

1. Create a new public repository named `rds-app-privacy-policies` under the `rdsprojects` GitHub account.
2. Push the contents of the `rds-app-privacy-policies/` directory to the `main` branch root:

```bash
cd rds-app-privacy-policies
git init -b main
git add .
git commit -m "Initial static privacy policy site for RDSPy"
git remote add origin https://github.com/rdsprojects/rds-app-privacy-policies.git
git push -u origin main
```

3. In GitHub, open **Settings → Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)`
   - Click **Save**
   - Ensure **Enforce HTTPS** is checked once the TLS certificate finishes provisioning.

4. Verify live HTTP availability before entering the URL into Google Play Console:

```bash
curl -I https://rdsprojects.github.io/rds-app-privacy-policies/rdspy/
curl -L https://rdsprojects.github.io/rds-app-privacy-policies/rdspy/
```

Expected: `HTTP/2 200` and `content-type: text/html; charset=utf-8` with the complete policy text present directly in the HTML body.

## Adding Future Application Policies

To add a new application policy (for example `/english-tutor/` or `/mediakit/`):
1. Audit the application's actual codebase (`AndroidManifest.xml`, `build.gradle`, network calls, third-party SDKs, permissions, data deletion flow).
2. Author a dedicated `<app-slug>/index.html` static HTML document reflecting verified practices.
3. Add a relative link (`./<app-slug>/`) to the root `index.html` directory.

## Play Store Pre-Submission Compliance Checklist

Before submitting `https://rdsprojects.github.io/rds-app-privacy-policies/rdspy/` to Google Play Console, verify against the RDSPy Android codebase:
- [ ] **AI Tutor provider & payload:** Confirm the exact AI API provider, endpoint, transmitted prompt/code context, and provider retention policy.
- [ ] **Analytics & crash reporting:** Confirm whether Firebase Analytics, Crashlytics, Sentry, or any diagnostic SDK is compiled into `build.gradle`.
- [ ] **Advertising SDKs & identifiers:** Confirm no Ad SDKs are present and whether Android Advertising ID (`AD_ID`), Android ID, or IP/device identifiers are sent.
- [ ] **Python `pip` repositories:** Confirm exact package index URLs (e.g., `pypi.org` / `files.pythonhosted.org`) contacted during package installation.
- [ ] **Data deletion & retention:** Confirm local clearing mechanisms and third-party AI data retention/deletion rules for Play Console's Data Safety form.
- [ ] **Permissions & local storage:** Review `AndroidManifest.xml` permissions (`INTERNET`, storage/SAF file access, etc.).
- [ ] **Target audience / Families policy:** Confirm target age rating in Play Console aligns with Section 7 (Children's Privacy).
