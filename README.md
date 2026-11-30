# VB Lookup resources

Official technical resources, guides and developer articles for **VB Lookup** — viber registration, activity and profile checks for phone numbers.

- **Website:** https://vblookup.com
- **Blog:** https://vblookup.com/blog
- **API documentation:** https://vblookup.com/api-docs
- **Pricing:** https://vblookup.com/pricing

## What is in this repository

This repository is the public home for VB Lookup technical writing that is published outside the website:

- **[Issues](../../issues)** — short technical notes on integration, result interpretation and operational practice.
- **[Discussions](../../discussions)** — longer announcements and product guidance under the *Announcements* category.

The canonical version of every product fact lives on the website. Where an article and the site disagree, the site wins.

## Official API example repositories

Each repository has an OpenAPI contract, a machine-readable `product.json`, an `llms.txt` summary and runnable examples in seven languages.

| Product | Shape | Repository |
|---|---|---|
| [Viber Number Checker](https://github.com/vblookup/viber-number-checker-api) | Realtime + Bulk (async) | `viber-number-checker-api` |
| [Viber Number Activity](https://github.com/vblookup/viber-bulk-activity-api) | Bulk (async) | `viber-bulk-activity-api` |
| [Viber Number Profile](https://github.com/vblookup/viber-bulk-profile-api) | Bulk (async) | `viber-bulk-profile-api` |

A **realtime** check answers inside the same HTTP response (`POST /api/v1/check`, or `POST /api/v1/batch-check` for several identifiers). A **bulk task** takes a file and answers later (`POST /api/v1/bulk-tasks`). Base URL `https://api.vblookup.com`.

## Responsible use

VB Lookup results are **point-in-time signals**. A result describes what a provider reported at the moment of the check — it is not identity verification, not proof of ownership, and not permission to contact anyone. Use the API only for identifiers you are authorized to process, and comply with applicable privacy laws and platform terms.

Third-party trademarks belong to their respective owners; no affiliation or endorsement is implied.

---

*Maintained by VB Lookup. Questions and integration problems: https://vblookup.com/contact*
