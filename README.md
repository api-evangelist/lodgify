# Lodgify

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Lodgify is all-in-one vacation rental software for property owners and managers, providing a website builder, booking engine, channel manager, and property management system. The Lodgify Public API (v1 and v2) exposes a REST interface at https://api.lodgify.com for managing properties, availability, rates and quotes, bookings and reservations, guest messaging, and webhook subscriptions, authenticated with an X-ApiKey header.

**Areas:** Vacation Rentals · Property Management · Booking · Channel Manager · Travel

## Lodgify on APIs.io

Everything profiled for Lodgify is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/lodgify/](https://apis.io/providers/lodgify/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [Lodgify Availability API](https://apis.io/apis/lodgify/lodgify-availability-api/) — Availability calendars for properties and room types.
- [Lodgify Bookings API](https://apis.io/apis/lodgify/lodgify-bookings-api/) — Booking and reservation lifecycle management.
- [Lodgify Messaging API](https://apis.io/apis/lodgify/lodgify-messaging-api/) — Guest conversation threads and messages.
- [Lodgify Properties API](https://apis.io/apis/lodgify/lodgify-properties-api/) — Vacation rental properties and their room types.
- [Lodgify Rates & Quotes API](https://apis.io/apis/lodgify/lodgify-rates-quotes-api/) — Daily rates, rate settings, and priced stay quotes.
- [Lodgify Webhooks API](https://apis.io/apis/lodgify/lodgify-webhooks-api/) — Event subscriptions for real-time notifications.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Lodgify Webhooks](https://apis.io/asyncapis/lodgify/lodgify-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Lodgify Agentic Access](https://apis.io/agentic-access/lodgify/lodgify-agentic-access/)

#### JSON Schema (18)

The data models the API reads and writes.

- [AvailabilityPeriod](https://apis.io/schemas/lodgify/lodgify-availability-period/)
- [Booking](https://apis.io/schemas/lodgify/lodgify-booking/)
- [BookingCreate](https://apis.io/schemas/lodgify/lodgify-booking-create/)
- [BookingList](https://apis.io/schemas/lodgify/lodgify-booking-list/)
- [DailyRate](https://apis.io/schemas/lodgify/lodgify-daily-rate/)
- [KeyCodes](https://apis.io/schemas/lodgify/lodgify-key-codes/)
- [PaymentLink](https://apis.io/schemas/lodgify/lodgify-payment-link/)
- [PaymentLinkCreate](https://apis.io/schemas/lodgify/lodgify-payment-link-create/)
- [Property](https://apis.io/schemas/lodgify/lodgify-property/)
- [PropertyList](https://apis.io/schemas/lodgify/lodgify-property-list/)
- [Quote](https://apis.io/schemas/lodgify/lodgify-quote/)
- [RateSettings](https://apis.io/schemas/lodgify/lodgify-rate-settings/)
- [RateUpdate](https://apis.io/schemas/lodgify/lodgify-rate-update/)
- [Room](https://apis.io/schemas/lodgify/lodgify-room/)
- [Thread](https://apis.io/schemas/lodgify/lodgify-thread/)
- [Webhook](https://apis.io/schemas/lodgify/lodgify-webhook/)
- [WebhookSubscribe](https://apis.io/schemas/lodgify/lodgify-webhook-subscribe/)
- [WebhookUnsubscribe](https://apis.io/schemas/lodgify/lodgify-webhook-unsubscribe/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Lodgify Context](https://apis.io/jsonld/lodgify/lodgify-context/)

#### Collections (7)

Postman and Open Collection request collections.

- [Lodgify Public API](https://apis.io/collections/lodgify/open-lodgify/)
- [Lodgify Public Availability API](https://apis.io/collections/lodgify/open-lodgify-availability-api/)
- [Lodgify Public Availability Bookings API](https://apis.io/collections/lodgify/open-lodgify-bookings-api/)
- [Lodgify Public Availability Messaging API](https://apis.io/collections/lodgify/open-lodgify-messaging-api/)
- [Lodgify Public Availability Properties API](https://apis.io/collections/lodgify/open-lodgify-properties-api/)
- [Lodgify Public Availability Rates & Quotes API](https://apis.io/collections/lodgify/open-lodgify-rates-quotes-api/)
- [Lodgify Public Availability Webhooks API](https://apis.io/collections/lodgify/open-lodgify-webhooks-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Lodgify API Rules](https://apis.io/rules/lodgify/lodgify-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Lodgify Authentication](https://apis.io/security/lodgify/lodgify-authentication/)
- [Lodgify Domain Security](https://apis.io/security/lodgify/lodgify-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Lodgify Plans Pricing](https://apis.io/plans/lodgify/lodgify-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Lodgify Rate Limits](https://apis.io/rate-limits/lodgify/lodgify-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Lodgify Finops](https://apis.io/finops/lodgify/lodgify-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.lodgify.com)
- [Documentation](https://docs.lodgify.com)
- [Getting started](https://docs.lodgify.com/docs/getting-started-1)
- [Pricing](https://www.lodgify.com/pricing/)
- [Support](https://help.lodgify.com/hc/en-us)
- [Blog](https://www.lodgify.com/blog/feed/)
- [Security](https://www.lodgify.com/security/)
- [Terms of service](https://www.lodgify.com/terms/)
- [Privacy policy](https://www.lodgify.com/privacy/)
- [GitHub](https://github.com/lodgify)
- [Status](https://status.lodgify.com/)

## API Evangelist rating

**Kin Score 29.8** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 59.0 |
| Contract governance | 13.6 |
| Operational transparency | 9.5 |
| Developer ergonomics | 32.1 |
| Access clarity | 6.4 |

**Agent readiness 23.9** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 5.9** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/lodgify/](https://apis.io/providers/lodgify/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Lodgify: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/lodgify/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
