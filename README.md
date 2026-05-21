# NimbusNexus / .github

Org-wide community files for the [NimbusNexus](https://nimbusnexus.net) GitHub organization. This isn't a product — it's a meta-repo whose only job is to hold files that GitHub renders org-wide.

If you landed here looking for the project: try **[NimbusNexus/docs](https://github.com/NimbusNexus/docs)** or the [marketing site](https://nimbusnexus.net).

## What's here, and where each file renders on GitHub

| File | Where it shows up on GitHub |
|---|---|
| [`profile/README.md`](./profile/README.md) | Top of [github.com/NimbusNexus](https://github.com/NimbusNexus) — the org landing page |
| [`SECURITY.md`](./SECURITY.md) | "Security" tab of every NimbusNexus repo that doesn't ship its own SECURITY.md |
| [`SUPPORT.md`](./SUPPORT.md) | "Get help" link in every repo's issue chooser |
| [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) | Linked from every repo's "Community" tab |
| [`ISSUE_TEMPLATE/config.yml`](./ISSUE_TEMPLATE/config.yml) | Default issue-creation chooser on every NimbusNexus repo that doesn't override it (blank issues disabled, support / security / docs / sales contact links surfaced inline) |

GitHub looks for the literal repo name `.github` — that's the magic. Anything in this repo with the right path is treated as org-wide config.

## Editing

PRs welcome. CODE_OF_CONDUCT.md is the [Contributor Covenant v2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/) and shouldn't be edited substantively — adapt the contact email or attribution only. The other files are NimbusNexus-specific and free to evolve.

## What's not here, and why

- **No `LICENSE`.** Industry convention for `.github` repos — these files are org-meta boilerplate, not licensable product code. Major orgs (`cli/.github`, `vercel/.github`, `supabase/.github`, `cloudflare/.github`, `github/.github`) all skip it.
- **No build, no CI.** All files here are static Markdown / YAML. Nothing to lint at scale; nothing to deploy.

## Reporting issues with files in this repo

If something in this repo is wrong — a broken link in `SUPPORT.md`, a stale URL in the profile README — open an issue or PR here. For everything else, follow the routing in [`SUPPORT.md`](./SUPPORT.md).
