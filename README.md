# Steam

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

Steam is Valve's PC gaming platform and digital distribution storefront. Valve exposes the Steamworks Web API at https://api.steampowered.com/ — a constellation of HTTP interfaces for games, players, friends, achievements, items, the economy, leaderboards, remote storage, and the Steam Workshop. A subset of read-only interfaces are public (with a Steam Web API key); the full Steamworks set requires a publisher account and partner-restricted methods. There is no per-call fee for the Steamworks Web API itself; Valve monetizes through a $100 Steam Direct submission fee per product and a revenue share on store sales.

**Areas:** Gaming · Valve · Distribution · Steamworks · Marketplace · Web API · Steam · Video Games

## Steam on APIs.io

Everything profiled for Steam is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/steam/](https://apis.io/providers/steam/)** — or go straight to one of the APIs or properties below.

### APIs (25)

- [ISteamNews](https://apis.io/apis/steam/steam-news-api/) — ISteamNews exposes per-game news feeds via GetNewsForApp. Path pattern http://api.steampowered.com/ISteamNews/<method>/v<version>/.
- [ISteamUserStats](https://apis.io/apis/steam/steam-user-stats-api/) — ISteamUserStats provides global achievement percentages, schema for game stats and achievements, and per-user achievement / stats retrieval…
- [ISteamUser](https://apis.io/apis/steam/steam-user-api/) — ISteamUser exposes player profile, friend list, and ban-status endpoints (GetPlayerSummaries, GetFriendList, GetPlayerBans, ResolveVanityURL).
- [ISteamUserAuth](https://apis.io/apis/steam/steam-user-auth-api/) — ISteamUserAuth issues and validates Steam session tickets (AuthenticateUserTicket, AuthenticateUser) used by partner servers to verify a connecting player's…
- [ISteamApps](https://apis.io/apis/steam/steam-apps-api/) — ISteamApps exposes catalog and server queries (GetAppList, GetServersAtAddress, UpToDateCheck) used to enumerate Steam applications and validate version state.
- [ISteamCommunity](https://apis.io/apis/steam/steam-community-api/) — ISteamCommunity provides restricted access to Steam Community features (e.g., ReportAbuse) for trusted partners.
- [ISteamEconomy](https://apis.io/apis/steam/steam-economy-api/) — ISteamEconomy is a secondary economy-system interface (GetAssetClassInfo, GetAssetPrices, FinalizeAssetTransaction) used to look up asset metadata and…
- [IGameInventory](https://apis.io/apis/steam/steam-game-inventory-api/) — IGameInventory is the primary inventory-economy interface used by partner servers to manipulate item ownership (AddItem, ConsumeItem, GetUserInventory,…
- [IInventoryService](https://apis.io/apis/steam/steam-inventory-service-api/) — IInventoryService is the modern Steam Inventory Service interface used to add/remove/exchange items, manage definitions, and query inventories at scale.
- [ISteamGameServer](https://apis.io/apis/steam/steam-game-server-api/) — ISteamGameServer issues and manages persistent Game Server Login Tokens (GSLTs) used by dedicated game servers to authenticate to Steam.
- [ISteamRemoteStorage](https://apis.io/apis/steam/steam-remote-storage-api/) — ISteamRemoteStorage exposes Steam Cloud and UGC (user-generated content) storage endpoints — fetching files, retrieving UGC details, and listing published…
- [ISteamLeaderboards](https://apis.io/apis/steam/steam-leaderboards-api/) — ISteamLeaderboards manages per-app leaderboards — creation, score upload/reset, and entry retrieval.
- [IPlayerService](https://apis.io/apis/steam/steam-player-service-api/) — IPlayerService exposes player-centric endpoints (GetOwnedGames, GetRecentlyPlayedGames, GetSteamLevel, GetBadges, IsPlayingSharedGame).
- [IGameNotificationsService](https://apis.io/apis/steam/steam-game-notifications-api/) — IGameNotificationsService delivers turn-based and prompt-style in-game notifications to players (UpdateNotificationSettings, UserCreateSession).
- [ISteamWebAPIUtil](https://apis.io/apis/steam/steam-webapi-util-api/) — ISteamWebAPIUtil provides helper endpoints — GetServerInfo (Steam server time/version) and GetSupportedAPIList (interfaces and methods callable by the API key).
- [IPublishedFileService](https://apis.io/apis/steam/steam-publishedfile-api/) — IPublishedFileService manages Steam Workshop / UGC published files — query, vote, change visibility, manage tags and previews.
- [IBroadcastService](https://apis.io/apis/steam/steam-broadcast-api/) — IBroadcastService exposes Steam game-broadcast metadata and stream-discovery endpoints used for in-app broadcast lookups.
- [Steam Store API](https://apis.io/apis/steam/steam-storefront-api/) — An unofficial-but-widely-used set of storefront endpoints (https://store.steampowered.com/api/) returns app details, package details, currency conversion,…
- [ISteamCheckout](https://apis.io/apis/steam/steam-checkout-api/) — ISteamCheckout is the partner-only interface used to initiate, authorize, and finalize in-game microtransaction purchases through Steam Checkout.
- [ISteamMicroTxn](https://apis.io/apis/steam/steam-microtxn-api/) — ISteamMicroTxn / ISteamMicroTxnSandbox handle the full microtransaction lifecycle — InitTxn, FinalizeTxn, GetReport, RefundTxn, QueryTxn — used by F2P and…
- [ISteamDeepLinkService](https://apis.io/apis/steam/steam-deeplinkservice-api/) — ISteamDeepLinkService creates and resolves time-limited deep links into the Steam client and store, useful for marketing campaigns and partner referrals.
- [Steam IPlayerService API](https://apis.io/apis/steam/steam-iplayerservice-api/) — The IPlayerService API from Steam — 3 operation(s) for iplayerservice.
- [Steam ISteamNews API](https://apis.io/apis/steam/steam-isteamnews-api/) — The ISteamNews API from Steam — 1 operation(s) for isteamnews.
- [Steam ISteamUser API](https://apis.io/apis/steam/steam-isteamuser-api/) — The ISteamUser API from Steam — 4 operation(s) for isteamuser.
- [Steam ISteamUserStats API](https://apis.io/apis/steam/steam-isteamuserstats-api/) — The ISteamUserStats API from Steam — 3 operation(s) for isteamuserstats.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Steam Agentic Access](https://apis.io/agentic-access/steam/steam-agentic-access/)

#### Collections (5)

Postman and Open Collection request collections.

- [Steamworks Web API](https://apis.io/collections/steam/open-steam/)
- [Steamworks Web IPlayerService API](https://apis.io/collections/steam/open-steam-iplayerservice-api/)
- [Steamworks Web IPlayerService ISteamNews API](https://apis.io/collections/steam/open-steam-isteamnews-api/)
- [Steamworks Web IPlayerService ISteamUser API](https://apis.io/collections/steam/open-steam-isteamuser-api/)
- [Steamworks Web IPlayerService ISteamUserStats API](https://apis.io/collections/steam/open-steam-isteamuserstats-api/)

#### Overlays (4)

OpenAPI overlays, including conversational phrasing for each operation.

- [Steam Iplayerservice Api Phrasing Overlay](https://apis.io/overlays/steam/steam-iplayerservice-api-phrasing-overlay/)
- [Steam Isteamnews Api Phrasing Overlay](https://apis.io/overlays/steam/steam-isteamnews-api-phrasing-overlay/)
- [Steam Isteamuser Api Phrasing Overlay](https://apis.io/overlays/steam/steam-isteamuser-api-phrasing-overlay/)
- [Steam Isteamuserstats Api Phrasing Overlay](https://apis.io/overlays/steam/steam-isteamuserstats-api-phrasing-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Steam API Rules](https://apis.io/rules/steam/steam-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Steam Authentication](https://apis.io/security/steam/steam-authentication/)
- [Steam Domain Security](https://apis.io/security/steam/steam-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Steam Plans Pricing](https://apis.io/plans/steam/steam-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Steam Rate Limits](https://apis.io/rate-limits/steam/steam-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Steam Finops](https://apis.io/finops/steam/steam-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://store.steampowered.com/)
- [Documentation](https://partner.steamgames.com/doc/home)
- [Getting started](https://partner.steamgames.com/doc/gettingstarted)
- [API reference](https://partner.steamgames.com/doc/webapi)
- [Support](https://help.steampowered.com/en/)
- [Blog](https://store.steampowered.com/feeds/news.xml)
- [Privacy policy](https://store.steampowered.com/privacy_agreement/)
- [GitHub](https://github.com/valvesoftware)
- [Status](https://steamstat.us/)

## API Evangelist rating

**Kin Score 35.9** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 48.2 |
| Contract quality | 49.3 |
| Contract governance | 13.6 |
| Operational transparency | 26.2 |
| Developer ergonomics | 42.9 |
| Access clarity | 29.8 |

**Agent readiness 22.1** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | na |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | na |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | na |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 9.8** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/steam/](https://apis.io/providers/steam/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Steam: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/steam/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
