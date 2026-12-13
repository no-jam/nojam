# Nojam

Nojam changes HashiCorp Vault and OpenBao through Terraform and OpenTofu, from the pull request.
Every change is planned on the pull request, a second person approves that exact plan, and exactly
that plan is applied with a Vault credential that lives for minutes. Every step goes into a
tamper-evident audit log your auditors can verify.

It is one small, self-hosted program: a server, runners, and PostgreSQL.

- **Website:** https://nojam.io
- **Documentation:** https://nojam.io/docs/
- **Install:** https://nojam.io/docs/quick-install/

## Releases

**Current release: [Nojam 1.1.0](https://github.com/no-jam/nojam/releases/tag/v1.1.0)**, 13 December 2026.

Each [release](https://github.com/no-jam/nojam/releases) holds:
- binaries for Linux (amd64, arm64) and macOS (arm64);
- `.deb` and `.rpm` packages;
- the Vault Terraform module;
- software bills of materials;
- signed checksums;
- build provenance.

Server and runner images are on the GitHub Container Registry. Check a download before you use it:
https://nojam.io/docs/verifying-releases/.

## Editions

**Community** is free, within its limits: one server, one Vault cluster, and up to 25 repositories,
stacks and namespaces. **Enterprise** removes the limits and adds sign-in, policy, availability
and evidence features for running Nojam across a company. It needs a licence key. Every safety
feature is in both editions. See https://nojam.io/docs/editions/.

## Licence

Nojam is © 2026 I.M. PR Inc. and is made available under the Business Source License 1.1: see
[LICENSE](LICENSE) and [NOTICE](NOTICE). Third-party software it includes is listed in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). For Enterprise licences and other arrangements,
contact hello@nojam.io.
