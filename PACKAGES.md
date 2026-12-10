# SEF Ventures GitHub Packages (GHCR & npm)

`SEF-Ventures` includes **50 GB** of GitHub Packages storage on Enterprise Cloud.

## Container Images (GHCR)

Publish from GitHub Actions using the built-in `GITHUB_TOKEN` (no extra PAT required when `permissions: packages: write` is set):

```yaml
permissions:
  contents: read
  packages: write

steps:
  - uses: docker/login-action@v3
    with:
      registry: ghcr.io
      username: ${{ github.actor }}
      password: ${{ secrets.GITHUB_TOKEN }}
  - uses: docker/build-push-action@v6
    with:
      push: true
      tags: ghcr.io/sef-ventures/<image-name>:${{ github.sha }}
```

## Scoped npm Packages (`@sef-ventures/*`)

Add to `package.json`:

```json
{
  "name": "@sef-ventures/<pkg>",
  "publishConfig": {
    "registry": "https://npm.pkg.github.com"
  }
}
```

Publish in CI with `NODE_AUTH_TOKEN: ${{ secrets.GITHUB_TOKEN }}` and `permissions: packages: write`.
