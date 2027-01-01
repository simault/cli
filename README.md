# Simault CLI

The `simault` command-line tool as a container image. It manages agents, secrets and policies, checks the audit trail, and includes `simault proxy` and `simault mcp-gateway`.

**Image:** `ghcr.io/simault/cli:1.0.1` for linux/amd64 and linux/arm64. It runs as a non-root user and has no shell.

## Use it

```bash
docker run --rm ghcr.io/simault/cli:1.0.1 --help
```

To install it without containers, download `simault-cli-1.0.1-<os>-<arch>.tar.gz` from the [Simault Core release](https://github.com/simault/releases/releases/tag/v1.0.1).

It needs a Simault server. Start one with the [quickstart](https://github.com/simault/releases#readme).

## Verify it

You need [cosign](https://github.com/sigstore/cosign) 3 or later.

```bash
cosign verify ghcr.io/simault/cli:1.0.1 \
  --certificate-identity-regexp='^https://github.com/simault/releases/.github/workflows/publish-image.yml@' \
  --certificate-oidc-issuer='https://token.actions.githubusercontent.com'
```

## Without access to ghcr.io

Each [release](https://github.com/simault/cli/releases) has the same image as a file:

```bash
skopeo copy --all oci-archive:simault-cli-1.0.1-image.oci.tar docker://registry.example.com/simault/cli:1.0.1
```

## About this repository

It holds the releases of this image, not its source code. Releases, known gaps, security reports and licence information are in [simault/releases](https://github.com/simault/releases). The licence text is also in the image, under `/usr/share/licenses/simault/`.
