# Security Policy

## Reporting a vulnerability

**Please do not report security problems in public issues, discussions or pull requests.**

Use one of these private channels:

1. **GitHub private vulnerability reporting:** open the [Security tab](../../security/advisories/new) of this repository and choose "Report a vulnerability".
2. **Email:** [support@aicredits.in](mailto:support@aicredits.in) with the subject `Security report`.

Please include:

- What the issue is and which part of AICredits it affects (API, dashboard, docs, payments, and so on).
- Steps to reproduce, or a proof of concept.
- The impact you think it has.
- Whether you want to be credited when we publish a fix.

Please do **not** include real customer data or live API keys that are not yours.

## What to expect

- We acknowledge reports within **3 working days**.
- We keep you updated while we investigate and fix the problem.
- We credit reporters who ask for it once the fix is live.

## Scope

In scope: `aicredits.in`, `api.aicredits.in`, `admin.aicredits.in`, the AICredits dashboard and its admin surfaces, the [`aicredits` CLI](https://github.com/AiCredits-in/cli) and the AICredits MCP server.

Out of scope:

- Denial-of-service and volumetric load testing.
- Social engineering of staff or users, and physical attacks.
- Automated scanner output with no demonstrated impact.
- Issues in the model providers themselves. Report those to the provider.

## Safe harbour

If you act in good faith, stay within scope, avoid privacy violations and service disruption, and give us reasonable time to fix the issue before disclosing it, we will not pursue legal action against you.

## Leaked API keys

If you find an AICredits API key exposed anywhere, tell us at [support@aicredits.in](mailto:support@aicredits.in). If the key is yours, revoke it in your dashboard immediately.
