# freckle/stack-action

Build and test a stack-based Haskell project

Hardened by [Chainguard](https://www.chainguard.dev) from the upstream action at [https://github.com/freckle/stack-action](https://github.com/freckle/stack-action).

## Versions

| Version | Tag | Upstream commit | Hardening report |
|---------|-----|-----------------|------------------|
| v5.7.16 | [`v5.7.16`](https://github.com/chainguard-actions/freckle-stack-action/tree/v5.7.16) | [`f8854f6`](https://github.com/freckle/stack-action/commit/f8854f620ec2eb66d3f862f57b982d89c4adb190) | — |
| v5.7.18 | [`v5.7.18`](https://github.com/chainguard-actions/freckle-stack-action/tree/v5.7.18) | [`45415a3`](https://github.com/freckle/stack-action/commit/45415a374b7e73c112bc02423a9af7dc2bd43089) | — |
| v5.7.19 | [`v5.7.19`](https://github.com/chainguard-actions/freckle-stack-action/tree/v5.7.19) | [`067a93f`](https://github.com/freckle/stack-action/commit/067a93fe58642965820e1eb06c64ac7051fb81f8) | — |
| v5.7.21 | [`v5.7.21`](https://github.com/chainguard-actions/freckle-stack-action/tree/v5.7.21) | [`731fca2`](https://github.com/freckle/stack-action/commit/731fca22839968b69eb4d4f93113354ff631f352) | — |
| v5.7.23 | [`v5.7.23`](https://github.com/chainguard-actions/freckle-stack-action/tree/v5.7.23) | [`bf9efaa`](https://github.com/freckle/stack-action/commit/bf9efaad229ae68250290ee3cbf2ada85cb3d825) | — |
| v5.7.26 | [`v5.7.26`](https://github.com/chainguard-actions/freckle-stack-action/tree/v5.7.26) | [`1084fb6`](https://github.com/freckle/stack-action/commit/1084fb6680b7c1ccfb8d80283098227bfea686e2) | — |
| v5.7.27 | [`v5.7.27`](https://github.com/chainguard-actions/freckle-stack-action/tree/v5.7.27) | — | — |
| v5.7.28 | [`v5.7.28`](https://github.com/chainguard-actions/freckle-stack-action/tree/v5.7.28) | [`edb2aa9`](https://github.com/freckle/stack-action/commit/edb2aa96d6557b2ee052900c9a47369bd97426c6) | — |
| v5.7.29 | [`v5.7.29`](https://github.com/chainguard-actions/freckle-stack-action/tree/v5.7.29) | [`c5b62aa`](https://github.com/freckle/stack-action/commit/c5b62aa4c722658775d1c53d501a21bca1d28c5a) | — |
| v5.7.30 | [`v5.7.30`](https://github.com/chainguard-actions/freckle-stack-action/tree/v5.7.30) | [`fbd3417`](https://github.com/freckle/stack-action/commit/fbd3417dd558d7b0cd1f4bd9a9605d1a39d5d42a) | — |
| v5.7.31 | [`v5.7.31`](https://github.com/chainguard-actions/freckle-stack-action/tree/v5.7.31) | [`454226a`](https://github.com/freckle/stack-action/commit/454226a86f7e22e21387ab950cdecaa865365425) | [`HARDENING.md`](https://github.com/chainguard-actions/freckle-stack-action/blob/v5.7.31/HARDENING.md), [`generate-matrix`](https://github.com/chainguard-actions/freckle-stack-action/blob/v5.7.31/generate-matrix/HARDENING.md) |
| v5.7.32 | [`v5.7.32`](https://github.com/chainguard-actions/freckle-stack-action/tree/v5.7.32) | [`6028201`](https://github.com/freckle/stack-action/commit/6028201dabd98949397ab5ebe33eaaa8d688033f) | [`HARDENING.md`](https://github.com/chainguard-actions/freckle-stack-action/blob/v5.7.32/HARDENING.md), [`generate-matrix`](https://github.com/chainguard-actions/freckle-stack-action/blob/v5.7.32/generate-matrix/HARDENING.md) |
| v5.7.33 | [`v5.7.33`](https://github.com/chainguard-actions/freckle-stack-action/tree/v5.7.33) | [`2ca244d`](https://github.com/freckle/stack-action/commit/2ca244dc7a7a078954198c858e6090ae0f0f8abe) | [`HARDENING.md`](https://github.com/chainguard-actions/freckle-stack-action/blob/v5.7.33/HARDENING.md), [`generate-matrix`](https://github.com/chainguard-actions/freckle-stack-action/blob/v5.7.33/generate-matrix/HARDENING.md) |
| v5.8.0 | [`v5.8.0`](https://github.com/chainguard-actions/freckle-stack-action/tree/v5.8.0) | [`a9ba6c5`](https://github.com/freckle/stack-action/commit/a9ba6c5b57f789df43758cd3b34338c736105a3a) | [`HARDENING.md`](https://github.com/chainguard-actions/freckle-stack-action/blob/v5.8.0/HARDENING.md), [`generate-matrix`](https://github.com/chainguard-actions/freckle-stack-action/blob/v5.8.0/generate-matrix/HARDENING.md) |
| v5.8.1 | [`v5.8.1`](https://github.com/chainguard-actions/freckle-stack-action/tree/v5.8.1) | [`2a8fe6c`](https://github.com/freckle/stack-action/commit/2a8fe6c73ecb96bb500d77054a5e242713f2ba7c) | [`HARDENING.md`](https://github.com/chainguard-actions/freckle-stack-action/blob/v5.8.1/HARDENING.md), [`generate-matrix`](https://github.com/chainguard-actions/freckle-stack-action/blob/v5.8.1/generate-matrix/HARDENING.md) |
| v5.8.2 | [`v5.8.2`](https://github.com/chainguard-actions/freckle-stack-action/tree/v5.8.2) | [`f4ae08c`](https://github.com/freckle/stack-action/commit/f4ae08cb4b0ca9077c511dfb3bdb6771e2c60815) | [`HARDENING.md`](https://github.com/chainguard-actions/freckle-stack-action/blob/v5.8.2/HARDENING.md), [`generate-matrix`](https://github.com/chainguard-actions/freckle-stack-action/blob/v5.8.2/generate-matrix/HARDENING.md) |
| v5.8.3 | [`v5.8.3`](https://github.com/chainguard-actions/freckle-stack-action/tree/v5.8.3) | [`b2381dc`](https://github.com/freckle/stack-action/commit/b2381dcb6d8ee7048f9f873184fdb314ffd4f1fb) | [`HARDENING.md`](https://github.com/chainguard-actions/freckle-stack-action/blob/v5.8.3/HARDENING.md), [`generate-matrix`](https://github.com/chainguard-actions/freckle-stack-action/blob/v5.8.3/generate-matrix/HARDENING.md) |

## Privacy

This Action contacts Chainguard's licensing server to verify authorization. Connection metadata (IP address, GitHub repository identifier, timestamp, and any metadata encoded in the auth token) is transmitted to Chainguard, Inc. even if authorization is denied in accordance with our [Privacy Notice](https://www.chainguard.dev/legal/privacy-notice)
