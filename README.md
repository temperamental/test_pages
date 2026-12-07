# test_pages

Static prototypes published with GitHub Pages.

| Path | What it is |
| --- | --- |
| [AI triage - Q1/](<AI triage - Q1/AI triage in Alerts.html>) | AI triage in Alerts, prototype for user testing |
| [AI triage - wireframes/](<AI triage - wireframes/>) | ThirdEye AI triage panel, model 3 (clean), user testing build (sample data) |

## Publishing

[.github/workflows/pages.yml](.github/workflows/pages.yml) deploys the site on every push to `main` that touches `index.html`, `AI triage - Q1/` or `AI triage - wireframes/`. You can also run it manually from the **Actions** tab.

One-off setup: in the repository, go to **Settings > Pages** and set **Source** to **GitHub Actions**.

Once deployed, the site is at `https://<owner>.github.io/test_pages/` and the prototypes under `.../test_pages/AI%20triage%20-%20Q1/` and `.../test_pages/AI%20triage%20-%20wireframes/`.

## Un-publishing

None of these options delete files from your local clone. Pick the one that matches what you want.

### Take the whole site offline (keep everything in the repo)

1. **Unpublish the site:** go to **Settings > Pages** and choose **Unpublish site**. The URL stops working straight away. The repo, its files and the workflow are untouched.
   - Command-line alternative, which turns Pages off for the repo entirely: `gh api -X DELETE repos/<owner>/test_pages/pages`
2. **Stop it coming back:** the next qualifying push to `main` would redeploy the site, so also disable the workflow:
   - In **Actions > Deploy to GitHub Pages**, open the **...** menu and choose **Disable workflow**, or
   - run `gh workflow disable pages.yml`

To publish again, re-enable the workflow (`gh workflow enable pages.yml`), make sure **Settings > Pages > Source** is **GitHub Actions**, then run the workflow from the **Actions** tab.

Note: disabling or deleting the workflow on its own does **not** take the site down. The last deployment stays live until you unpublish it.

### Stop publishing one prototype (keep it locally)

To remove a folder from the repo, and so from the site, while keeping the files on your machine:

```sh
git rm -r --cached "AI triage - wireframes"  # untrack; local files stay
echo "AI triage - wireframes/" >> .gitignore # stop it being re-added by accident
```

Then remove its link from [index.html](index.html) and its `cp` lines from the **Assemble site** step in [pages.yml](.github/workflows/pages.yml), and commit and push. The workflow redeploys without it.

Removing it this way leaves it in the git history, so anyone with repo access can still get it from older commits.
