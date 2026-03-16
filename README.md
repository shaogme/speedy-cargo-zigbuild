# speedy-cargo-zigbuild

A GitHub Action to quickly install `cargo-zigbuild` with cross-platform support and checksum verification.

## Features

- **Cross-platform**: Supports Linux (x86_64, aarch64), macOS (Intel, Apple Silicon), and Windows (x64, ARM64).
- **Fast**: Downloads pre-built binaries from GitHub Releases.
- **Reliable**: Retries downloads up to 3 times and verifies checksums.
- **Easy to use**: Just add a single step to your workflow.

## Usage

```yaml
steps:
  - uses: actions/checkout@v6
  
  - name: Install cargo-zigbuild
    uses: shaogme/speedy-cargo-zigbuild@main
    with:
      # Optional: Specify a version (default is 'latest')
      version: 'v0.22.1'
      # Optional: Use MUSL for Linux x86_64 (default is 'false')
      use-musl: 'false'

  - name: Build with zigbuild
    run: cargo zigbuild --target x86_64-unknown-linux-gnu
```

## Inputs

| Name | Description | Default |
|------|-------------|---------|
| `version` | Version of `cargo-zigbuild` to install | `latest` |
| `use-musl` | Use the MUSL variant for Linux x86_64 | `false` |

## License

MIT
