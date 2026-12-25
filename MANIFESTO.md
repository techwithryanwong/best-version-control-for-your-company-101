# The Company Git Manifesto

**Your source code does not belong on a social network.**

*Ryan Wong, CTO, Manaknight Inc. · CEO, AIOTF Software*

*Version 1.0 · 2026*

---

## The bill came due

For fifteen years the pitch was simple: put your code on GitHub. It is free, it is where the developers are, and it feels like home.

It is also a public social network with your company's source code attached.

In 2026 that stopped being an abstract concern. A North Korea-linked campaign called **PolinRider** turned GitHub collaboration into a malware delivery system.

The numbers are not small:

- OpenSourceMalware confirmed **1,951 compromised public GitHub repositories** belonging to **1,047 owners** by April 11, 2026. Five weeks earlier the count was 675 repositories and 352 owners.
- By November 2026, Apiiro counted **7,609 GitHub repositories across 2,330 accounts**. 86% of those repositories belonged to personal accounts more than a year old, with five or more repositories and real activity. Only 16 owners looked like throwaway accounts.
- SafeDep found a newer Python loader planted in **375 public repositories across 260 accounts**.
- The campaign has pushed malicious packages across **npm, PyPI, Go modules, Packagist and the Chrome Web Store**. One Packagist package, `visanduma/nova-two-factor`, with more than 700,000 cumulative downloads, had malicious code planted in its development branches through a compromised GitHub account.

The infection technique is patient and precise. The attacker appends obfuscated JavaScript after the legitimate content of build config files like `postcss.config.mjs`, `tailwind.config.js` and `next.config.mjs`. It hides payloads in `.woff2` font files. It puts `"runOn": "folderOpen"` tasks in `.vscode/tasks.json` so opening a repository runs `curl | bash`. It ships fake take-home tests like ShoeVista and StakingGame. It uses compromised GitHub accounts to open pull requests, plant a loader, then force-push the branch clean 30 to 40 minutes later. The loader resolves its command and control from blockchain transactions, so taking down a server changes nothing.

And the propagation script is the part every CTO should read twice. On a compromised developer machine, it reads the last commit's author, email, message and timestamp, rewinds the system clock, amends the last commit with `--no-verify`, and force-pushes with `-uf --no-verify`. The commit looks untouched. The history looks clean. The malware is in the branch.

This is not a story about a few sloppy repositories. These were real developers with real projects, including popular open source work. GitHub was not the victim of the attack. It was the distribution channel.

## The product is the attack surface

GitHub's best features are also the reasons PolinRider works.

Public code search lets an attacker index infected config files across the world, then fan out. Fork networks carry the payload to everyone who forks a tainted project. Pull requests are trusted by default. A personal GitHub account is an identity that follows a developer across every employer, every side project and every open source repository they touch. When that account or the laptop behind it is compromised, the blast radius is everything the account can reach.

The researchers noticed something else that should bother you. Public code search misses what matters: private repositories touched by compromised accounts, repositories that were infected and later cleaned, and developer machines that stayed infected after the repo was cleaned. Cleaning the source does not clean the host. And GitHub code search excludes forks by default; switching it on surfaced 157 more infected forks from the first sweep.

So ask the obvious question.

**Why is your company's private source code sitting inside the same social graph that carries the worm?**

## One account, one kill switch

On GitHub, you do not own developer identities. The developer does. Your company is a guest inside a personal account that also holds their side projects, their previous employer's organizations, and every app they have ever clicked "Authorize" on.

Offboarding is a permissions cleanup, not an off switch. You remove them from the organization. Their personal account remains. Their clones, personal forks, SSH keys, tokens and whatever they copied to their laptop remain. And while they are employed, a compromise of their personal account can reach your organization.

On Gitea, identity lives inside your instance.

- You create the account, or connect LDAP, Active Directory, OIDC or OAuth2. Removing a person from your identity provider removes their access.
- One admin action disables a user, cancels sessions and blocks login. The account is yours to delete, not theirs to keep.
- Self-registration is off by default in Gitea 28. Nobody creates an account on your server unless you allow it.
- Teams, repository permissions, deploy tokens and repository tokens let a contractor touch one project and nothing else. When the contract ends, the account ends.
- No personal GitHub account is in the loop, so there is no "oops, I pushed it to my personal GitHub" path for company code. The default remote is your server.
- Two-factor authentication, WebAuthn, audit logging and a full API are built in. Gitea Enterprise adds SAML 2.0, IP allowlists, mandatory 2FA and dependency scanning for companies that need them.

GitHub Enterprise Managed Users can give you company-owned identities too. It also costs $21 per user per month and keeps your code on GitHub's cloud. Gitea makes control of identity the default.

## Gitea Actions: CI you own

GitHub Actions is a great product with a supply chain problem. The marketplace is thousands of third-party actions maintained by strangers, and workflows run on machines you do not control. In March 2025, the widely used `tj-actions/changed-files` action was compromised: tags from v1 through v45.0.7 were moved to a malicious commit, CVE-2025-30066, and secrets leaked into public workflow logs. Your CI pipeline is now an attack surface with your cloud keys inside it.

Gitea Actions is built in. It reuses most GitHub Actions workflow syntax and most actions, including `actions/checkout@v4` and `actions/cache@v3`. It runs on the `act_runner` you install and register.

That changes the model:

- **The runner is yours.** Jobs run on your VPS, your server or your build box, not on someone else's hosted minutes.
- **You choose the actions.** You decide which actions are allowed and which repositories may use a runner. Pin third-party actions to a commit SHA and mirror the ones you trust.
- **Secrets stay inside your network.** They are not sent to a third-party runner fleet, and there is no marketplace one-click install in the default workflow.
- **There is no minute meter.** No monthly minute cap and no per-minute bill. Your only limit is the hardware you provision.
- **The workflow is familiar.** Workflow logs, artifacts and YAML. Most teams port existing pipelines in an afternoon.

The trade is real: you patch the runner, you harden its host and you keep build workloads on separate capacity from the Gitea server. That is normal infrastructure responsibility, and it is cheaper than trusting a shared marketplace.

## Private means private

GitHub is a multi-tenant cloud. Your private repository is private by policy, not by isolation. It lives on Microsoft infrastructure, behind Microsoft's incident response, under a platform that also runs the public social graph. GitHub Enterprise Cloud offers data residency only on the Enterprise plan and only in limited regions. Your organization's metadata, repository names, member activity and usage patterns still exist on a third-party platform.

Gitea is one Go binary and a database on a server you choose. You can put it behind your VPN or a zero trust proxy. You can allow only your office IPs. You can run it on hardware in your own rack or completely air gapped. You can configure it so that nothing is public, no one can register, and no telemetry leaves the box. The official Gitea comparison lists no telemetry for Gitea and telemetry for GitHub.

You also cut the integration surface. There is no GitHub Marketplace app asking for read and write access to everything. No OAuth banner on every side project. No public gist, no public profile, no social graph connecting your engineers to the world.

That does not make you invisible. It makes your company a much smaller, much less interesting target. An attacker hunting through public GitHub search cannot find your repositories because they are not there.

## The cost math is not close

Look at the list prices in 2026.

| Option | List price | Real infrastructure |
|---|---|---|
| GitHub Free | $0 | Shared public platform, public social graph, no private instance |
| GitHub Team | $4 per user per month | Shared cloud, 3,000 Actions minutes, 2 GB packages |
| GitHub Enterprise | $21 per user per month | Shared cloud, SAML SSO, Enterprise Managed Users, audit log API |
| GitLab Self-Managed | Free tier plus infrastructure | Official single-node baseline: 8 vCPU, 16 GB RAM, plus PostgreSQL, Redis/Valkey, Gitaly and Sidekiq |
| Gitea self-hosted | $0 software | 2 CPU cores and 1 GB RAM for a small team; runs on a $5 per month VPS |

For a 20-person engineering team:

- GitHub Team: $80 per month, $960 per year before add-ons.
- GitHub Enterprise: $420 per month, $5,040 per year.
- GitLab self-managed: a server class that costs more per month than GitHub Enterprise, and you still run it.
- Gitea on a 2 vCPU, 2 to 4 GB VPS from Hetzner, Netcup, OVH, Scaleway, Contabo or similar: roughly $5 to $10 per month, often less on annual billing. Flat. No per-seat tax. No per-minute CI bill. No storage cap except your disk.

And that VPS budget sits outside the AWS and Google Cloud pricing model. You do not need a cloud account, an egress budget or a platform team to run a team of 50. People run Gitea on a Raspberry Pi.

Gitea is open source under MIT. Gitea Enterprise exists for the extras, including SAML, dependency scanning, IP allowlisting, mandatory 2FA and vendor support. You pay for those if you need them, not for the right to add five more developers.

## It is not a downgrade

The old objection was that self-hosted Git was a compromise: ugly, slow, missing features. That was true of early GitHub clones. It is not true of Gitea.

Gitea ships with issues, pull requests, code review, required approvals, code-owner review rules, branch protection, protected tags, organizations and teams, labels, milestones, releases, wikis, snippets, SSH and HTTPS, Git LFS, GPG and SSH signed commits, deploy tokens, bot accounts, audit logging, webhooks, a full REST API, OAuth2, OIDC, LDAP, AD, two-factor authentication and WebAuthn. It supports SQLite, MySQL, MariaDB, PostgreSQL and MSSQL. It imports repositories from GitHub, GitLab, Gogs and other hosts, including issues, labels, milestones and releases. It supports pull mirrors and push mirrors, so you can mirror selected open source projects to or from GitHub.

It also has a built-in package registry that handles npm, PyPI, Go, Cargo, Composer, Maven, NuGet, RubyGems, Container images, Helm, Terraform state and more: over 20 formats. That is one less SaaS product, one less set of credentials and one less supply chain entry point.

Integration works the way infrastructure should:

- Identity comes from LDAP, AD, OIDC or OAuth2, or local accounts you control.
- CI is built in through Gitea Actions, and external CI like Jenkins or Woodpecker can connect through webhooks.
- Package registries, deploy tokens and repository tokens replace ad hoc credentials.
- Public open source projects can still live on GitHub as a mirror. Your company source does not have to live there with them.

## What Gitea does not fix

Be honest about the boundary.

Gitea does not stop a malicious npm package from running a postinstall script on a developer laptop. It does not stop a compromised VS Code extension, a fake recruiter, a phishing email or a developer copying a secret into a file. Those are host and dependency problems, and they need host and dependency controls:

- Commit lockfiles. Pin versions. Review new dependencies, especially anything that writes to project config files or ships install scripts.
- Run installs and builds in disposable containers without production secrets. Consider disabling lifecycle scripts where your toolchain allows it.
- Disable automatic folder-open tasks in editors, or enforce a policy that `.vscode/tasks.json` cannot run without approval.
- Keep secrets out of developer laptops and CI logs. Rotate anything that may have been exposed.
- Patch Gitea. The project ships security releases often. Version 28.5.0 alone fixed 22 security issues, including a flaw that let a regular user overwrite a Git hook and run commands as the Gitea system user. Subscribe to the releases, upgrade, put the instance behind your VPN or IP allowlist, back it up off the box, and test a restore.

Self-hosting is not set and forget. It is a trade: you replace GitHub's operations team with your own responsibility. For a company with engineers, that trade is worth it.

## The objections

**"GitHub is where the community is."**
That is an argument for public open source, not for your company's private source. Keep a public mirror on GitHub for the projects that benefit from stars, forks and outside contributors. Keep internal code, client work, infrastructure and anything under NDA on your own server.

**"Developers love GitHub."**
Developers love Git. The daily loop is the same on Gitea: clone, branch, commit, push, open a pull request, review, merge. Gitea Actions uses the same YAML. The `tea` CLI covers issues and pull requests from the terminal. The difference is that your team is not sharing an identity and an attack surface with the entire public internet.

**"We rely on GitHub Copilot, Codespaces or Advanced Security."**
Then you have a real dependence on GitHub's extra services. Keep GitHub for the teams that need them, or use Gitea for source and GitHub for those specific tools. But be clear about what you are paying for: a per-seat subscription, not the existence of Git.

**"Security through obscurity is not security."**
Correct. Moving to Gitea is not obscurity. It is removing your company from a public collaboration graph that attackers actively use, reducing the number of third-party accounts and apps with access to your code, and putting identity, CI and access control in your hands. You still patch, still use 2FA, still review code, still protect branches.

**"Gitea has CVEs too."**
Every serious software product has CVEs. The difference is reach and ownership. On Gitea, an attacker has to reach your instance first. On GitHub, an attacker can reach your company through a developer's personal account, a pull request, a fork or a public repository without ever touching your perimeter. You also control how fast you patch when a Gitea advisory lands.

**"We do not have anyone to run a server."**
Then start with GitHub. When you have an engineer who can run a VPS, a database backup and a monthly upgrade, move. Gitea is one binary, one database and one reverse proxy. If you can run a Postgres box, you can run Gitea. If you want vendor support, buy Gitea Enterprise. If you want a community-governed fork, look at Forgejo.

## How to move

1. **Buy a small VPS outside AWS and GCP.** 2 vCPU, 2 to 4 GB RAM, SSD, provider snapshots plus off-box backups. Hetzner, Netcup, OVH, Scaleway, Contabo and similar hosts are enough. Or use a spare server or a Raspberry Pi for a pilot.
2. **Lock the perimeter first.** Put Gitea behind your VPN or IP allowlist, terminate TLS, keep self-registration disabled, require sign-in to view anything, and disable public repositories for company users.
3. **Install and back up.** Run Gitea from the official binary or Docker image. Use PostgreSQL or MariaDB for a team; SQLite is fine for a small instance. Schedule `gitea dump` and copy the archive off the server. Test the restore.
4. **Move identity in.** Connect LDAP, AD, OIDC or OAuth2 so onboarding and offboarding happen in your identity provider. Enforce 2FA or WebAuthn. Create teams with least privilege.
5. **Import your repositories.** Use Gitea's migration tool to bring over repositories, issues, labels, milestones and releases from GitHub. Point local remotes at your instance. Keep GitHub pull mirrors only for projects that genuinely need public visibility.
6. **Stand up Gitea Actions.** Install `act_runner` on separate capacity, register it to trusted repositories only, pin third-party actions to commit SHAs and put secrets in Gitea, not in YAML.
7. **Harden the repo.** Protect `main`, block force pushes, require reviews and signed commits, restrict who can edit workflows and `.vscode/`, and turn off auto-run tasks in your editor policy.
8. **Run it like infrastructure.** Subscribe to Gitea releases, patch monthly or faster for security releases, review the audit log, run an access review every quarter, and keep offboarding to one action in your identity provider.

## The challenge

Stop paying rent for a social network to hold your source code.

Stop lending your company's repositories to an attack graph that spans thousands of accounts, npm packages, fake recruiters and force-pushed commits that look untouched.

Own the server. Own the identities. Own the pipeline. Own the backups. Own the exit.

If you need GitHub for public open source, keep a mirror. If you need GitHub for a client that demands it, keep a separate org. But for your company's own code, the default should be the instance you control.

**The best version control for your company is the one your company owns.**

---

## Sources

- [OpenSourceMalware: PolinRider dossier](https://github.com/OpenSourceMalware/PolinRider)
- [The Hacker News: North Korea-Linked PolinRider Poisons Over 7,600 GitHub Repositories (Nov 26, 2026)](https://thehackernews.com/2026/11/north-korea-linked-polinrider-poisons.html)
- [Socket: PolinRider Spreads Through Compromised GitHub Accounts and Packagist (Sep 17, 2026)](https://socket.dev/blog/polinrider-github-packagist)
- [Wiz: tj-actions/changed-files supply chain attack (CVE-2025-30066)](https://www.wiz.io/blog/github-action-tj-actions-changed-files-supply-chain-attack-cve-2025-30066)
- [GitHub Pricing](https://github.com/pricing)
- [GitLab installation requirements](https://docs.gitlab.com/install/requirements/)
- [Gitea: Git hosting comparison](https://docs.gitea.com/installation/comparison/)
- [Gitea: What is Gitea? System requirements](https://docs.gitea.com/)
- [Gitea Actions overview](https://docs.gitea.com/usage/actions/overview/)
- [Gitea package registry overview](https://docs.gitea.com/usage/packages/overview/)
- [Gitea 28.0.0 release notes](https://blog.gitea.com/release-of-28.0.0/)
- [Gitea 28.5.0 release notes (Dec 17, 2026)](https://blog.gitea.com/release-of-28.5.0/)
- [Gitea Enterprise](https://about.gitea.com/products/gitea-enterprise/)

*Written by **Ryan Wong**, CTO of Manaknight Inc. and CEO of AIOTF Software.*
