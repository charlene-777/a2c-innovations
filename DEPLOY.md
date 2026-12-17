# Deployment Guide — GitHub Pages

This document covers the complete process to deploy A2C INNOVATIONS LIMITED website to GitHub Pages.

---

## Prerequisites

1. A GitHub account
2. Git installed (already present in this environment)
3. The project folder: `temp_20261217_01/`
   ```
   temp_20261217_01/
   ├── .nojekyll          ← GitHub Pages bypass marker
   ├── index.html
   ├── css/style.css
   └── js/main.js
   ```

---

## Step 1 — Create a GitHub Repository

Open https://github.com/new and create a new repository.

| Field | Value |
|-------|-------|
| Owner | your GitHub username or organization |
| Repository name | e.g. `a2c-innovations` |
| Visibility | Public |
| Initialize | **Do NOT** check "Add a README file" |

Click **Create repository**. Copy the HTTPS URL shown on the next page — it looks like:

```
https://github.com/YOUR_USERNAME/a2c-innovations.git
```

---

## Step 2 — Initialize Local Git & Push

Open PowerShell, `cd` into the project folder, and run these commands
(**replace `YOUR_USERNAME/a2c-innovations.git` with your actual repo URL from Step 1**):

```powershell
cd C:\Users\Charlene\Documents\Trae-CN\temp_20261217_01

git init -b main
git add .
git commit -m "Initial commit: A2C INNOVATIONS website"
git remote add origin https://github.com/YOUR_USERNAME/a2c-innovations.git
git push -u origin main
```

### Troubleshooting common errors

| Error | Cause | Fix |
|-------|-------|-----|
| `remote origin already exists` | A prior remote is configured | Run `git remote set-url origin https://github.com/YOUR_USERNAME/a2c-innovations.git` |
| `fatal: not a git repository` | Wrong directory | Re-run `cd ...` to the correct folder, then `git init -b main` |
| `Authentication failed` | Browser-auth not set up | Run `gh auth login` after installing GitHub CLI, or use a Personal Access Token (PAT) as your password |
| `unrelated histories` | Local and remote both initialized | Run `git pull origin main --allow-unrelated-histories`, then `git push -u origin main` |
| Push hangs forever | Network/proxy issue | Retry later or switch to a stable connection |

---

## Step 3 — Enable GitHub Pages in Repository Settings

1. Open your repository on GitHub (https://github.com/YOUR_USERNAME/a2c-innovations)
2. Click **Settings** (gear icon near the top-right)
3. In the left sidebar, scroll down and click **Pages** (under the "Code and automation" section)
4. Under **Build and deployment** → **Source**:
   - Select **Deploy from a branch**
5. Under **Branch**:
   - Branch: `main`
   - Folder: `/ (root)`
6. Click **Save**

Wait 1–2 minutes. The GitHub Pages page will display a banner with your live site URL:

```
Your site is live at https://YOUR_USERNAME.github.io/a2c-innovations/
```

---

## Step 4 — Verify & Optional Custom Domain

1. Visit the URL shown above and confirm the site loads correctly
2. If you want a custom domain (e.g. `www.a2cinnovations.com`):
   - In Settings → Pages → Custom domain, enter your domain
   - Follow GitHub's DNS configuration guide (CNAME / A record)
   - Enable **Enforce HTTPS** after DNS propagates

---

## Step 5 — Future Updates

After making local changes, repeat:

```powershell
cd C:\Users\Charlene\Documents\Trae-CN\temp_20261217_01
git add .
git commit -m "Update: brief description of changes"
git push
```

GitHub Pages auto-redeploys on every push to `main`.

---

## Why `.nojekyll`?

GitHub Pages runs Jekyll by default, which ignores files/folders whose names begin with `_`, `.`, `#`, or `~`.
The `.nojekyll` file (empty) disables Jekyll processing entirely, ensuring `css/` and `js/` folders are served as-is.

---

## Alternative: Deploying to User/Org Site

If you want the site at `https://YOUR_USERNAME.github.io/` (root domain, no subfolder):

1. Create a repository named **exactly** `YOUR_USERNAME.github.io`
2. Same Steps 2–3 above
3. Your site URL is `https://YOUR_USERNAME.github.io/` (no repo name suffix)

