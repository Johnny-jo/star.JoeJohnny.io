# GitHub Pages Deployment

This repository is configured to publish the current static site to GitHub Pages.

## Included Files

- `index.html`: the current static front-end page
- `.github/workflows/pages.yml`: deploys the site automatically on every push to `main`
- `.nojekyll`: tells GitHub Pages to serve the site as plain static files

## How to Publish

1. Commit your changes.
2. Push the `main` branch to GitHub.
3. Open the repository on GitHub.
4. Go to `Settings` -> `Pages`.
5. In `Build and deployment`, choose `GitHub Actions` as the source.
6. Wait for the `Deploy Static Site to GitHub Pages` workflow to finish.

## Expected URL

For a project repository, the site is usually available at:

`https://<your-github-username>.github.io/<repository-name>/`

Based on the current remote, your URL is likely similar to:

`https://johnny-jo.github.io/star.JoeJohnny.io/`

## Notes

- Keep `index.html` in the repository root unless you also update the workflow.
- Every new push to `main` will trigger a fresh deployment.
