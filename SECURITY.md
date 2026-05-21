# Reporting a security issue

Found a security issue in NimbusNexus — the product, our SDKs, our CLI, our docs surface, or any code in repos under [github.com/NimbusNexus](https://github.com/NimbusNexus)? Please report it through the channel below. Don't open a public GitHub issue, don't file a routine support ticket, and don't post details on social media before we've had a chance to investigate.

## Where to report

**[nimbusnexus.net/contact/security](https://nimbusnexus.net/contact/security)** — the security disclosure form.

The form:

- Routes directly to the security team (faster than `support@`).
- Accepts PGP-encrypted bodies. The PGP key fingerprint is shown on the page.
- Is acknowledged within **24 hours** of submission.
- Has a built-in safe-harbor clause for good-faith research.

## What to include

Useful reports include:

- A clear description of the vulnerability and its impact.
- Steps to reproduce. Working proof-of-concept if you have one.
- The affected URL / endpoint / repo / file path.
- Your name (or pseudonym) and contact email if you want credit in the eventual advisory.

We'll work with you on disclosure timing — typically coordinated disclosure after we ship a fix, but we'll publicly acknowledge research per your preference.

## Bug bounty

NimbusNexus runs a bug bounty for qualifying critical issues. Details (scope, severity tiers, payout ranges) are on the disclosure form linked above.

## What's out of scope

A few things this disclosure channel is **not** the right place for:

- **Product support questions.** Use [/contact/support](https://nimbusnexus.net/contact/support).
- **Docs typos.** Open a PR against [NimbusNexus/docs](https://github.com/NimbusNexus/docs).
- **Issues with third-party services we use** (Stripe, Cloudflare, etc.). Report directly to that vendor.
- **Findings against staging / preview environments without our prior agreement.** Production-only unless we've coordinated otherwise — staging may contain test fixtures that look exploitable but aren't.

## Safe harbor

We will not pursue legal action against researchers who:

- Report in good faith through the channel above.
- Avoid accessing customer data beyond what's minimally necessary to demonstrate the issue.
- Avoid actions that would degrade service for other users (denial-of-service, mass scraping, etc.).
- Give us reasonable time to fix before public disclosure.

The full safe-harbor terms are on the disclosure form.

Thanks for helping keep NimbusNexus secure.
