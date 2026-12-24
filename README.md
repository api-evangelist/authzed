# Authzed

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

Authzed is a SpiceDB-based authorization platform providing REST and gRPC APIs for Zanzibar-style relationship-based access control. It enables developers to manage schemas, write relationship tuples, and execute fine-grained permission checks at scale. Authzed Cloud delivers hosted SpiceDB infrastructure with pay-as-you-grow billing, processing tens of billions of permission checks daily across enterprise and AI-native applications.

**Areas:** Authorization · Access Control · Permissions · Zanzibar · SpiceDB · gRPC · REST · Relationship-Based Access Control · ReBAC · Fine-Grained Authorization · Identity · Security

## Authzed on APIs.io

Everything profiled for Authzed is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/authzed/](https://apis.io/providers/authzed/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [Authzed Cloud API](https://apis.io/apis/authzed/authzed-cloud-api/) — The managed cloud offering of SpiceDB by Authzed, providing production-ready authorization infrastructure with hourly metered billing. Includes all SpiceDB…
- [Authzed Experimental API](https://apis.io/apis/authzed/authzed-experimental-api/) — Experimental and preview endpoints subject to change
- [Authzed Permissions API](https://apis.io/apis/authzed/authzed-permissions-api/) — Check, expand, and lookup permissions on resources and subjects
- [Authzed Relationships API](https://apis.io/apis/authzed/authzed-relationships-api/) — Read, write, delete, and bulk import/export relationship tuples
- [Authzed Schema API](https://apis.io/apis/authzed/authzed-schema-api/) — Manage SpiceDB schema definitions, diff schemas, and reflect schema metadata
- [Authzed Watch API](https://apis.io/apis/authzed/authzed-watch-api/) — Stream real-time relationship change updates

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Authzed Agentic Access](https://apis.io/agentic-access/authzed/authzed-agentic-access/)

#### JSON Schema (40)

The data models the API reads and writes.

- [CheckPermissionRequest](https://apis.io/schemas/authzed/CheckPermissionRequest/)
- [CheckPermissionResponse](https://apis.io/schemas/authzed/CheckPermissionResponse/)
- [DeleteRelationshipsRequest](https://apis.io/schemas/authzed/DeleteRelationshipsRequest/)
- [DeleteRelationshipsResponse](https://apis.io/schemas/authzed/DeleteRelationshipsResponse/)
- [ObjectReference](https://apis.io/schemas/authzed/ObjectReference/)
- [PermissionRelationshipTree](https://apis.io/schemas/authzed/PermissionRelationshipTree/)
- [ReadRelationshipsRequest](https://apis.io/schemas/authzed/ReadRelationshipsRequest/)
- [ReadRelationshipsResponse](https://apis.io/schemas/authzed/ReadRelationshipsResponse/)
- [ReadSchemaResponse](https://apis.io/schemas/authzed/ReadSchemaResponse/)
- [Relationship](https://apis.io/schemas/authzed/Relationship/)
- [SubjectReference](https://apis.io/schemas/authzed/SubjectReference/)
- [WriteRelationshipsRequest](https://apis.io/schemas/authzed/WriteRelationshipsRequest/)
- [WriteRelationshipsResponse](https://apis.io/schemas/authzed/WriteRelationshipsResponse/)
- [WriteSchemaRequest](https://apis.io/schemas/authzed/WriteSchemaRequest/)
- [WriteSchemaResponse](https://apis.io/schemas/authzed/WriteSchemaResponse/)
- [ZedToken](https://apis.io/schemas/authzed/ZedToken/)
- [BulkExportRelationshipsRequest](https://apis.io/schemas/authzed/authzed-bulk-export-relationships-request/)
- [BulkExportRelationshipsResponse](https://apis.io/schemas/authzed/authzed-bulk-export-relationships-response/)
- [BulkImportRelationshipsRequest](https://apis.io/schemas/authzed/authzed-bulk-import-relationships-request/)
- [CheckPermissionRequest](https://apis.io/schemas/authzed/authzed-check-permission-request/)
- [CheckPermissionResponse](https://apis.io/schemas/authzed/authzed-check-permission-response/)
- [ComputablePermissionsRequest](https://apis.io/schemas/authzed/authzed-computable-permissions-request/)
- [DeleteRelationshipsRequest](https://apis.io/schemas/authzed/authzed-delete-relationships-request/)
- [ExperimentalComputablePermissionsRequest](https://apis.io/schemas/authzed/authzed-experimental-computable-permissions-request/)
- [ExperimentalReflectSchemaResponse](https://apis.io/schemas/authzed/authzed-experimental-reflect-schema-response/)
- …and 15 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Authzed Context](https://apis.io/jsonld/authzed/authzed-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Authzed SpiceDB API Vocabulary](https://apis.io/vocabularies/authzed/authzed-vocabulary/)

#### Examples (5)

Example requests and responses.

- [Check Permission Request](https://apis.io/examples/authzed/check-permission-request/)
- [Check Permission Response](https://apis.io/examples/authzed/check-permission-response/)
- [Lookup Resources Request](https://apis.io/examples/authzed/lookup-resources-request/)
- [Write Relationships Request](https://apis.io/examples/authzed/write-relationships-request/)
- [Write Schema Request](https://apis.io/examples/authzed/write-schema-request/)

#### Collections (5)

Postman and Open Collection request collections.

- [Authzed SpiceDB Permissions Experimental API](https://apis.io/collections/authzed/open-authzed-experimental-api/)
- [Authzed SpiceDB Experimental Permissions API](https://apis.io/collections/authzed/open-authzed-permissions-api/)
- [Authzed SpiceDB Permissions Experimental Relationships API](https://apis.io/collections/authzed/open-authzed-relationships-api/)
- [Authzed SpiceDB Permissions Experimental Schema API](https://apis.io/collections/authzed/open-authzed-schema-api/)
- [Authzed SpiceDB Permissions Experimental Watch API](https://apis.io/collections/authzed/open-authzed-watch-api/)

#### Overlays (5)

OpenAPI overlays, including conversational phrasing for each operation.

- [Authzed Experimental Api Phrasing Overlay](https://apis.io/overlays/authzed/authzed-experimental-api-phrasing-overlay/)
- [Authzed Permissions Api Phrasing Overlay](https://apis.io/overlays/authzed/authzed-permissions-api-phrasing-overlay/)
- [Authzed Relationships Api Phrasing Overlay](https://apis.io/overlays/authzed/authzed-relationships-api-phrasing-overlay/)
- [Authzed Schema Api Phrasing Overlay](https://apis.io/overlays/authzed/authzed-schema-api-phrasing-overlay/)
- [Authzed Watch Api Phrasing Overlay](https://apis.io/overlays/authzed/authzed-watch-api-phrasing-overlay/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Authzed — jsonschema rules](https://apis.io/rules/authzed/authzed-jsonschema-spectral-rules/)
- [Authzed API Rules](https://apis.io/rules/authzed/authzed-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Authzed Authentication](https://apis.io/security/authzed/authzed-authentication/)
- [Authzed Domain Security](https://apis.io/security/authzed/authzed-domain-security/)
- [Authzed Trust Center](https://apis.io/security/authzed/authzed-trust-center/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Authzed Plans Pricing](https://apis.io/plans/authzed/authzed-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Authzed Rate Limits](https://apis.io/rate-limits/authzed/authzed-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Authzed Finops](https://apis.io/finops/authzed/authzed-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://authzed.com)
- [Documentation](https://authzed.com/docs)
- [Pricing](https://authzed.com/pricing)
- [Support](https://support.authzed.com/api/auth/signin)
- [Blog](https://authzed.com/blog)
- [Compliance](https://security.authzed.com/)
- [Privacy policy](https://authzed.com/privacy-policy)
- [Status](https://status.authzed.com/)

## API Evangelist rating

**Kin Score 45.4** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 55.9 |
| Contract governance | 9.8 |
| Operational transparency | 45.2 |
| Developer ergonomics | 31.0 |
| Access clarity | 46.8 |

**Agent readiness 28.0** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | signal |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 15.7** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/authzed/](https://apis.io/providers/authzed/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Authzed: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/authzed/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
