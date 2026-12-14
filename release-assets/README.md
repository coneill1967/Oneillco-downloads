# Release assets

Place ready-to-install customer package files directly in this folder before tagging a release. The release workflow attaches these files to the GitHub Release and generates a SHA-256 checksum file.

Use descriptive, versioned filenames, for example:

- `product-2.4.0-windows-x64.zip`
- `product-2.4.0-macos-arm64.pkg`
- `product-2.4.0-linux-x86_64.tar.gz`

Do not put confidential or customer-specific files here. Everything in this public repository and its releases is publicly downloadable.
