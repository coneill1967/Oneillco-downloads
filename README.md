# Oneillco Downloads

Public customer downloads and release notes for Oneillco products.

## Publishing a release

1. Add the ready-to-install package files to [`release-assets/`](release-assets/README.md). Use descriptive names such as `product-2.4.0-windows-x64.zip` or `product-2.4.0-macos-arm64.pkg`.
2. Commit the files to `main`.
3. Create and push a version tag (for example, `v2.4.0`) on that commit.
4. The `Publish release` workflow creates a GitHub Release, generates `SHA256SUMS.txt`, and attaches the packages and checksum file.

The release workflow expects package files to be committed under `release-assets/` before the tag is pushed. It will fail rather than publish an empty release.

## Customer download page

The GitHub Pages site lists published releases and their assets. It is deployed automatically when changes are pushed to `main`. The repository owner may need to enable Pages once in **Settings → Pages**, selecting **GitHub Actions** as the build and deployment source.

Downloads are public. Do not upload confidential files, credentials, or customer-specific builds here.
