# Profile Setup Guide

This repository powers the GitHub profile README for **@irshadali5**.

## 1. Publish to GitHub

Create the special profile repository `irshadali5/irshadali5` on GitHub and push this directory:

```bash
cd /home/irshad/Projects/irshadali5
gh repo create irshadali5/irshadali5 --public --source=. --remote=origin --push
```

## 2. Enable Full Multi-Repo Metrics (Recommended)

The default `GITHUB_TOKEN` in GitHub Actions only has visibility into `irshadali5/irshadali5`. To include all your public (and optionally private) repositories in `metrics.base.svg`, `metrics.languages.svg`, and `contributions-3d.svg`:

1. Create a classic Personal Access Token (PAT) at **GitHub Settings → Developer settings → Personal access tokens → Tokens (classic)** with `public_repo` and `read:user` scopes.
2. Save it as a repository secret named `METRICS_TOKEN`:
   ```bash
   gh secret set METRICS_TOKEN -R irshadali5/irshadali5
   ```
3. Trigger the workflow manually or wait for the daily schedule:
   ```bash
   gh workflow run profile-assets.yml -R irshadali5/irshadali5
   ```
