# Setup Guide for `HPhucTV/HPhucTV`

## 1. Push to GitHub

1. Create a new **Public** repository on GitHub named **`HPhucTV`** (under account `HPhucTV`, so the full repo is `HPhucTV/HPhucTV`). Do **not** initialize it with an extra README or license on GitHub.
2. Push this local repository to GitHub:

```powershell
git remote add origin https://github.com/HPhucTV/HPhucTV.git
git push -u origin main
```

*(Optional)* Note that `docs/superpowers/` is already committed in git history (`1dee6f9` and `97baa68`), so merely adding `docs/superpowers/` to `.gitignore` will not exclude it from `main`. If you want only the public profile files on GitHub, create a clean single-commit orphan branch without `docs/superpowers/` before pushing:

```powershell
git checkout --orphan public-main
git rm -rf --cached docs/superpowers
Add-Content -Path .gitignore -Value "docs/superpowers/"
git add .gitignore
git commit -m "chore: initial GitHub profile"
git remote add origin https://github.com/HPhucTV/HPhucTV.git
git push -u origin public-main:main
```

## 2. Enable GitHub Actions Write Permissions

1. Open `https://github.com/HPhucTV/HPhucTV/settings/actions`.
2. Under **Workflow permissions**, choose **Read and write permissions** and click **Save**.
   > **Note (Day-0 workflow ordering):** If you push `main` before enabling **Read and write permissions**, the initial **Generate Contribution Snake** run may fail and the snake image at the bottom of `README.md` will appear broken until the `output` branch is created. After enabling permissions, re-run the workflow manually once in **Actions**.
3. Open the **Actions** tab and run both workflows once manually if needed:
   - **Generate Contribution Snake** (creates the `output` branch containing the snake SVGs).
   - **Update GitHub Metrics Cards** (refreshes `assets/github-stats.svg` and `assets/top-langs.svg`).
4. *(Optional)* By default, `Update GitHub Metrics Cards` uses `GITHUB_TOKEN`, which counts public repositories only. To include private-repository commits and language bytes in `assets/github-stats.svg` and `assets/top-langs.svg`, create a **classic** Personal Access Token (`repo`, `read:user` — fine-grained PATs only count public commits) and save it under **Settings -> Secrets and variables -> Actions** as `GH_METRICS_PAT`.
5. *(Recommended)* In your GitHub Profile Settings (`https://github.com/settings/profile` -> **Contributions & Activity**), enable **Include private contributions on my profile** so private commits count toward your profile contribution graph and the generated snake animation.

## 3. Polish Pinned Repositories & Bio

On `https://github.com/HPhucTV`:
- **Profile Bio:** `Full-Stack Developer · Next.js, FastAPI & Flutter · Building AI-powered products`
- **Customize your pins:**
  - Unpin `testing`.
  - Pin **`DocDraft-AI`**, **`VigorAI`**, **`SchoolManager`**, **`EMENU_23DTHA1_4TL`** (and optionally `ManageProject` / `VideoAI`).
  - In each pinned repository's `About` settings (`About` -> gear icon), add a crisp 1-line description and relevant **Topics** (e.g., `nextjs`, `typescript`, `fastapi`, `flutter`, `ai`):
    - `DocDraft-AI`: `AI-powered document drafting & compliance platform built with Next.js, TypeScript, Prisma & Multi-LLM.`
    - `VigorAI`: `3D Gym & Health Log app with interactive Blender 3D assets, Flutter mobile client, FastAPI & YOLOv8.`
    - `SchoolManager`: `Open-source school management platform with RBAC, coursework, quizzes, and FastAPI backend.`
    - `EMENU_23DTHA1_4TL`: `Restaurant table booking & pre-order web platform with RAG AI chatbot (React, FastAPI, PostgreSQL, Ollama).`
