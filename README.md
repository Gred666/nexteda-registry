# NextEDA Official Plugin Registry

Zero-server static HTTPS plugin registry for [NextEDA](https://github.com/Gred666/NextEDA), secured by offline TUF-lite Ed25519 signatures (no dynamic backend, no server cost).

## Live Endpoints

| Role | URL |
|---|---|
| Primary Index (GitHub Pages) | `https://gred666.github.io/nexteda-registry/marketplace.json` |
| CDN Mirror (jsDelivr) | `https://cdn.jsdelivr.net/gh/Gred666/nexteda-registry@gh-pages/marketplace.json` |
| Signed Trust Roots | `https://gred666.github.io/nexteda-registry/trust-roots.json` |
| Release Artifacts | `https://github.com/Gred666/nexteda-registry/releases/tag/official-v0.1.0` |

## Cryptographic Trust Chain

- **Pinned Offline Root Public Key (Ed25519, hex)**:
  `150ed43f0f4b908cf63922df1706c259e9020e77202a748f8fa0448cf1a0934d`
- **Index Snapshot Key (`indexPubkeys`)**:
  `c9de233a6bc4da7351c532410a170ffd2c787d15d9f1c6e1a35a3f95db6a4fab` (held only inside GitHub Environment `registry-signing`)
- **Official Publisher Delegation (`nexteda-official`, `[NextEDA 官方]`, prefix `nexteda.`)**:
  `cc75c0bd74887ea9d40373d035c88349982e3b616ab4903776b483bb72aaae8f`

No private keys are ever committed to this repository.

## Verify Locally

```bash
nexteda-host market-check \
  https://gred666.github.io/nexteda-registry/marketplace.json \
  --root-pubkey 150ed43f0f4b908cf63922df1706c259e9020e77202a748f8fa0448cf1a0934d
```

## Contributing a Community or Vendor Plugin

1. Package your plugin as a deterministic `.zip` with `nexteda-plugin.json` at the root and host it on a public HTTPS release asset (e.g. your GitHub Release).
2. Open a PR adding your entry to `marketplace.json` (leave `endorsement` omitted for `[第三方 / 未背书]`, or submit your vendor Ed25519 public key to request a root-signed delegation in `trust-roots.json` such as `[嘉立创官方]`).
3. CI validates JSON structure, digest format, and zero leaked private keys before maintainers sign and publish to `gh-pages`.
