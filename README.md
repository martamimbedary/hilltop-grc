# Hilltop Guest House — ISO 27001 GRC Package

This repository contains the formal Governance, Risk, and Compliance (GRC) foundation for **Hilltop Guest House** (a 20-room boutique hotel with an on-site restaurant and online booking portal) aligned with **ISO/IEC 27001:2022**.

## Live GitHub Pages Site

Once GitHub Pages is enabled on your repository (`Settings` -> `Pages` -> `Source: Deploy from a branch` -> Branch: `main`, Folder: `/docs`), your live site will be available at:

`https://<your-github-username>.github.io/<your-repo-name>/`

*(Replace `<your-github-username>` and `<your-repo-name>` with your GitHub username and repository name after publishing.)*

## Deliverables Included

| Artefact | Source File | Web Page (`docs/`) |
| :--- | :--- | :--- |
| GRC Charter | `charter.md` | `docs/charter.html` |
| Asset Inventory (16 assets) | `reports/asset_inventory.csv` | `docs/asset-inventory.html` |
| ISO 27001 Gap Analysis (17 gaps) | `reports/gap_analysis.md` | `docs/gap-analysis.html` |
| Risk Register (17 risks) | `reports/risk_register.csv` | `docs/risk-register.html` |
| Acceptable Use Policy (`POL-AUP-001`) | `policies/acceptable_use_policy.md` | `docs/acceptable-use-policy.html` |
| Access Control Policy (`POL-ACP-002`) | `policies/access_control_policy.md` | `docs/access-control-policy.html` |
| Control Implementation Plan (`PLAN-IMP-001`) | `policies/implementation_plan.md` | `docs/implementation-plan.html` |

Raw `.md` and `.csv` copies are also mirrored inside `docs/files/` so every direct source link works on GitHub Pages when serving from `/docs`.

## Local Testing & GitHub Pages Deployment

1. **Test locally before pushing:**
   ```bash
   cd docs
   python3 -m http.server 8000
   ```
   Open `http://localhost:8000` in your browser and verify that every navigation link, formatted view, and raw `.md`/`.csv` download opens cleanly.

2. **Commit and push to GitHub:**
   ```bash
   git add .
   git commit -m "Compile final GRC static site in docs/ for GitHub Pages"
   git push origin main
   ```

3. **Enable GitHub Pages:**
   - Open your repository on GitHub and go to **Settings** -> **Pages**.
   - Under **Build and deployment**, set **Source** to **Deploy from a branch**.
   - Select branch **`main`** and folder **`/docs`**, then click **Save**.
   - Wait 1–2 minutes for the Pages build to finish, open the published URL to verify all links, and replace the placeholder URL at the top of this `README.md` with your live URL.
