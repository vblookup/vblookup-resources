# VB Lookup resources

VB Lookup provides Viber registration checks and separate file reports for activity and profile data.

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

| Guide | Service code | Input | How to interpret the result |
|---|---|---|---|
| [Registration](https://github.com/vblookup/viber-number-checker-api) | `viber` | 1–100 numbers | For a list item, read `registered` only if `exists` is true. |
| [Registration file](https://github.com/vblookup/viber-number-checker-api) | `viber_batch` | Phone file | `registered` describes the number at check time. |
| [Activity file](https://github.com/vblookup/viber-bulk-activity-api) | `viber_activity_batch` | Phone file | `last_seen_at` and `activedays` can be blank. Zero days means recent activity. |
| [Profile file](https://github.com/vblookup/viber-bulk-profile-api) | `viber_profile_batch` | Phone file | Optional attributes and avatar estimates cannot verify identity. |

## Website and API limits

- The [website](https://vblookup.com/products/viber) accepts up to 500 pasted numbers. The API accepts one number at `POST /api/v1/check` or 1–100 at `POST /api/v1/batch-check`.
- Each file accepts 1–500,000 numbers for one country. The minimum charge covers 500 entries only when there are billable results. Upload a TXT or CSV file (20 MB by default) to `POST /api/v1/bulk-tasks`. Send `country` before `file` and include the country code in every number.
- Poll `GET /api/v1/bulk-tasks/{id}` at intervals of at least 30 seconds. Download `data.result_url` when `data.status` is `success`.

All API requests use `https://api.vblookup.com` and the `X-API-Key` header. Registration and activity cannot establish consent or message delivery.

## Responsible use

VB Lookup results are **point-in-time signals**. A result describes what a provider reported at the moment of the check — it is not identity verification, not proof of ownership, and not permission to contact anyone. Use the API only for identifiers you are authorized to process, and comply with applicable privacy laws and platform terms.

Third-party trademarks belong to their respective owners; no affiliation or endorsement is implied.

---

*Maintained by VB Lookup. Questions and integration problems: https://vblookup.com/contact*

*Last reviewed: 2026-12-14.*
