# Yet Another Resource Manager — GitHub Pages (root)

This is the `github.io` repository for the **Yet Another Resource Manager**
organization. Because the repo name is `<org>.github.io`, its Pages site is served
at the **root path**:

- `https://yet-another-resource-manager.github.io/`

## How it works

- Pushes to `main` trigger `.github/workflows/deploy-pages.yml`.
- The workflow uploads the static content as a Pages artifact and deploys it to the
  `github-pages` environment using `actions/deploy-pages`.
- Subsequent pushes redeploy automatically; you can also trigger a run manually
  from the Actions tab.

## Deploying

Push to `main`. Once GitHub Pages is enabled for the org, the first deploy runs
automatically. (GitHub Pages must be enabled at the organization level for this
to deploy.)
