# Best Version Control for Your Company 101

**Your source code does not belong on a social network.**

A manifesto for moving your company's code off GitHub and onto a private, self-hosted Gitea instance: your server, your identities, your CI, your backups, your bill.

Read the manifesto: [MANIFESTO.md](MANIFESTO.md)

---

## The thesis in 30 seconds

- **GitHub is a social network with your source code attached.** In 2026, the North Korea-linked PolinRider campaign turned GitHub collaboration into a malware delivery system: 7,600+ repositories across 2,330 accounts by November, with payloads pushed into npm, PyPI, Go modules, Packagist and Chrome extensions.
- **You do not own developer identities on GitHub.** Your company is a guest inside a personal account that also holds side projects and every app it has authorized. Removing someone from the org does not remove their clones, forks, keys or tokens.
- **Gitea puts identity, access, CI and code on hardware you control.** Create and disable users in one place, connect LDAP/AD/OIDC, run Gitea Actions on your own runners, and keep the whole instance private behind your VPN.
- **The cost gap is not close.** GitHub Team is $4 per user per month and Enterprise is $21. GitLab self-managed wants an 8 vCPU / 16 GB baseline. Gitea needs 2 CPU cores and 1 GB RAM for a small team and runs on a $5 per month VPS outside AWS and GCP.
- **Self-hosting is not magic.** You still patch, back up, harden, and secure your dependencies and laptops. But you own the outcome instead of renting it.

## Gitea at a glance

| Area | What you get |
|---|---|
| Footprint | One Go binary, 2 CPU cores / 1 GB RAM for small teams, SQLite or MySQL/MariaDB/PostgreSQL/MSSQL |
| Hosting | Cheap VPS (Hetzner, Netcup, OVH, Scaleway, Contabo), spare server, Raspberry Pi, on-prem, air-gapped |
| Cost | $0 software under MIT. No per-seat, per-minute or storage tax |
| CI/CD | Gitea Actions, compatible with most GitHub Actions workflows, running on your own `act_runner` |
| Security | Self-registration off by default, 2FA/WebAuthn, audit log, deploy tokens, bot accounts, signed commits, branch protection, protected tags |
| Identity | Local accounts, LDAP, AD, OIDC, OAuth2; SAML 2.0, IP allowlists and mandatory 2FA in Gitea Enterprise |
| Registry | Built-in packages and containers in 20+ formats including npm, PyPI, Go, Cargo, Maven, NuGet, OCI |
| Migration | Import from GitHub, GitLab, Gogs and other hosts; pull mirrors and push mirrors |
| Ecosystem | Issues, pull requests, code review, code owners, wikis, releases, snippets, webhooks, full REST API |
| Telemetry | None |

## GitHub vs GitLab vs Gitea

| | GitHub | GitLab Self-Managed | Gitea |
|---|---|---|---|
| Where it runs | GitHub's cloud | Your hardware | Your hardware |
| Price | $4/user/mo Team, $21/user/mo Enterprise | Free tier + infrastructure | $0 software + infrastructure |
| Smallest practical footprint | N/A | 8 vCPU / 16 GB RAM baseline (memory-constrained: 8 GB) | 2 CPU cores / 1 GB RAM |
| Private instance | Enterprise only | Yes | Yes, the default |
| CI | GitHub Actions, hosted runners, minute limits | GitLab CI | Gitea Actions, your runners |
| Package registry | Yes | Yes | Yes, 20+ formats built in |
| Data ownership | GitHub/Microsoft | Yours | Yours |
| Telemetry | Yes | Yes | None |

## Why now: PolinRider

PolinRider is a North Korea-linked supply-chain campaign tracked by OpenSourceMalware, Apiiro, Socket, SafeDep and others.

- **Scale:** 1,951 public repositories / 1,047 owners by April 11, 2026, up from 675 / 352 five weeks earlier. By November 2026, Apiiro counted 7,609 repositories across 2,330 accounts, and 86% belonged to real, established developer accounts.
- **Reach:** npm, PyPI, Go modules, Packagist and Chrome Web Store packages. A hijacked Packagist package had more than 700,000 cumulative downloads.
- **Vectors:** malicious npm packages, `.vscode/tasks.json` auto-run tasks, fake take-home projects, hidden payloads in `.woff2` font files, force-pushed branches that look clean, and a batch script that rewinds the system clock, amends the last commit and force-pushes it with `--no-verify`.
- **Why GitHub:** the collaboration graph is the distribution channel. Public code search finds victims, forks spread the payload, and personal accounts carry access across companies.

Gitea does not fix malicious dependencies or compromised laptops. It removes your company from the public graph and puts control of accounts, history, CI and visibility back in your hands.

## Move in a weekend

1. Buy a 2 vCPU / 2 to 4 GB VPS outside AWS and GCP.
2. Put it behind your VPN or IP allowlist and terminate TLS.
3. Install Gitea (binary or Docker), use PostgreSQL or MariaDB for a team, enable `gitea dump` backups and test a restore.
4. Connect LDAP, AD, OIDC or OAuth2. Enforce 2FA or WebAuthn.
5. Import repositories from GitHub with issues, labels, milestones and releases.
6. Install `act_runner` on separate capacity and pin third-party actions to commit SHAs.
7. Protect `main`, block force pushes, require reviews and signed commits, and disable auto-run editor tasks.
8. Patch on a schedule and review the audit log.

Full playbook: [MANIFESTO.md](MANIFESTO.md#how-to-move)

## Repository map

| Path | What it is |
|---|---|
| [MANIFESTO.md](MANIFESTO.md) | The full manifesto: PolinRider, identity, Actions, cost, objections and migration playbook |
| [README.md](README.md) | This overview |
| [LICENSE](LICENSE) | MIT |

## Sources

- [OpenSourceMalware: PolinRider dossier](https://github.com/OpenSourceMalware/PolinRider)
- [The Hacker News: North Korea-Linked PolinRider Poisons Over 7,600 GitHub Repositories](https://thehackernews.com/2026/11/north-korea-linked-polinrider-poisons.html)
- [Socket: PolinRider Spreads Through Compromised GitHub Accounts and Packagist](https://socket.dev/blog/polinrider-github-packagist)
- [Wiz: tj-actions/changed-files supply chain attack (CVE-2025-30066)](https://www.wiz.io/blog/github-action-tj-actions-changed-files-supply-chain-attack-cve-2025-30066)
- [GitHub Pricing](https://github.com/pricing)
- [GitLab installation requirements](https://docs.gitlab.com/install/requirements/)
- [Gitea: Git hosting comparison](https://docs.gitea.com/installation/comparison/)
- [Gitea: What is Gitea?](https://docs.gitea.com/)
- [Gitea Actions overview](https://docs.gitea.com/usage/actions/overview/)
- [Gitea package registry overview](https://docs.gitea.com/usage/packages/overview/)
- [Gitea 28.0.0 release notes](https://blog.gitea.com/release-of-28.0.0/)
- [Gitea 28.5.0 release notes](https://blog.gitea.com/release-of-28.5.0/)
- [Gitea Enterprise](https://about.gitea.com/products/gitea-enterprise/)

Written by **Ryan Wong**, CTO of Manaknight Inc. and CEO of AIOTF Software.

## License

MIT. See [LICENSE](LICENSE).
