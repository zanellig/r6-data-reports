# Source, publication, indexing, and asset constraints

**Decision:** launch only with an authorized, documented acquisition path and a
private-by-default data lifecycle. Do not automate undocumented Tracker Network
R6 endpoints, scrape Ubisoft or Tracker pages, retain raw player payloads, or
publish an account-linked report until the account holder has requested it and
the product has a documented basis for publication. Treat operator and map
imagery as unlicensed by default; use text labels or assets whose redistribution
rights are separately verified.

This note records a source-policy decision for the current source under
consideration (Tracker Network's R6 match data). It is not legal advice. Sources
were checked 2026-08-18; terms and robots rules can change.

## Facts from primary sources

### Ubisoft: accounts, game data, access, and content

* Ubisoft's current international Terms of Use (last updated January 2026)
  define Content broadly, including maps, graphics, names, gameplay, and other
  information. The grant is personal, limited, non-transferable,
  non-sublicensable, revocable, and for entertainment/non-commercial use; title
  and IP remain with Ubisoft or its licensors. The terms also say that
  reproduction or representation of Content is prohibited without prior
  permission except where the terms expressly allow it. See [Ubisoft Terms of
  Use 5.0](https://www.ubisoft.com/legal/export/documents/en-INTL-termsofuse-5.0.pdf),
  sections 1.2–1.3 and 9.
* The same terms say usernames and avatars are linked to an account and
  publicly displayed, while advising users not to include a real name. Public
  visibility is therefore not a blanket license to collect, republish, or
  profile the account. See [section 2.3](https://www.ubisoft.com/legal/export/documents/en-INTL-termsofuse-5.0.pdf).
* Ubisoft's prohibited-behavior rules expressly include abusing APIs,
  unauthorized access to non-public areas, data scraping/mining Ubisoft
  Services or UGC at scale, and malicious account creation using bots. The
  listed sanctions include suspension or closure, and Ubisoft reserves legal
  remedies for deliberate damage or disruption. See [sections 7.3.4–7.5](https://www.ubisoft.com/legal/export/documents/en-INTL-termsofuse-5.0.pdf).
* Ubisoft's current Privacy Policy treats account ID, username, and (in some
  cases) game data as personal data. It describes game data, gameplay activity,
  and statistics as data it may process; some usernames and statistics can be
  visible in leaderboards and streaming. It states that account/social data is
  generally kept until account closure, subject to stated exceptions. See
  [Ubisoft Privacy Policy](https://www.ubisoft.com/legal/documents/privacypolicy/en-INTL)
  (personal-data definition and sections on game data/social features).
* The policy documents access, rectification, objection/restriction, and
  account-closure/deletion controls. It says associated data is permanently
  deleted after account closure, while limited data may be retained where
  necessary for legal obligations, legal rights, fraud, sanctions, or service
  security. See [Ubisoft rights and deletion section](https://www.ubisoft.com/legal/documents/privacypolicy/en-INTL).

### Tracker Network: terms, interfaces, and R6 availability

* Tracker Network's [Terms of Service](https://thetrackernetwork.com/home/tos)
  (last updated April 7, 2021) grant only a limited personal/non-commercial
  viewing license to site materials. They reserve rights in the site's materials
  and prohibit copying, distribution, public/commercial use, scraping, or
  derivative use without prior written authorization. The terms separately
  prohibit access other than published interfaces, crawling/scraping/spidering,
  and bypassing robot-exclusion controls.
* Tracker's [developer documentation](https://tracker.gg/developers/docs)
  describes third-party APIs and currently lists Apex Legends and The Division
  2 under Game APIs, not R6 Siege. Its [data-ingest documentation](https://tracker.gg/developers/docs/data-ingest)
  describes a partner/game-server ingest arrangement and says Tracker parses
  submitted match reports into match history and profiles; that description is
  not an authorization for this project to ingest or extract data.
* Tracker's first-party [Developer API FAQ](https://trackernetwork.freshdesk.com/support/solutions/articles/19000152565-developer-apis-faqs)
  says only documented endpoints may be used and identifies the supported-games
  list. A first-party staff response to the R6 API question states: “we do not
  provide access to our R6 APIs.” See the [R6 API support thread](https://feedback.tracker.gg/t/rainbow-six-siege-api-for-devs/54318).
  Consequently, a developer key or a public web profile must not be treated as
  permission to use an undocumented R6 API.
* The live [Tracker robots.txt](https://tracker.gg/robots.txt), retrieved on
  2026-08-18, disallows `*/profile/*` and `*/matches/*` patterns for the default
  user-agent, and additional profile/match paths for named crawlers. Robots
  rules are a crawler signal, not an access-control mechanism; the relevant
  contractual restriction is the Tracker Terms of Service above.
* Tracker's [Privacy Policy](https://thetrackernetwork.com/home/privacypolicy)
  describes usernames, account data, usage data, and publication data as
  personal information categories, permits processing for service operation and
  publication, and describes access/erasure/objection rights for applicable
  users. It also says user-posted forum material is public and that the service
  may delete user content. This does not grant downstream users a right to copy
  or retain Tracker's player data.

### Publication and indexing

* The [Robots Exclusion Protocol (RFC 9309)](https://www.rfc-editor.org/rfc/rfc9309)
  says crawlers are requested to honor `robots.txt`, and explicitly says those
  rules are not access authorization.
* Google's authoritative [robots.txt guidance](https://developers.google.com/search/docs/crawling-indexing/robots/intro)
  says robots.txt manages crawling and is not a way to keep a page out of
  search results; a blocked URL may still be indexed if discovered elsewhere.
  It recommends password protection or `noindex` for exclusion.
* Google's [noindex guidance](https://developers.google.com/search/docs/crawling-indexing/block-indexing)
  says a `noindex` meta tag or `X-Robots-Tag: noindex` can prevent indexing, but
  the crawler must be able to fetch the response to see it. It also warns that
  robots.txt must not block the URL when relying on noindex, and that other
  search engines may interpret noindex differently.

### Operator and map assets

* Ubisoft's official [Siege Media page](https://www.ubisoft.com/en-us/game/rainbow-six/siege/game-info/media)
  and [operator pages](https://www.ubisoft.com/en-us/game/rainbow-six/siege/game-info/operators)
  establish provenance for official operator imagery, fan kits, and related
  media. The official [maps page](https://www.ubisoft.com/en-us/game/rainbow-six/siege/game-info/maps)
  establishes provenance for map names, descriptions, and downloadable
  blueprints.
* Provenance is not a redistribution license. Ubisoft's [Video Policy](https://www.ubisoft.com/legal/documents/videopolicy/en-INTL)
  permits certain creative gameplay videos, but says not to take game assets
  (including items) and distribute them separately; it restricts other uses to
  non-commercial video use and reserves takedown rights. It does not authorize
  standalone operator portraits, map screenshots, or extracted game files in a
  report.

## Inferences for this product

1. A handle is an account-linked selector, not consent. Even where a handle is
   visible on a public page, joining it to match history and generating a
   searchable report increases processing and disclosure. The safe default is
   to require an explicit account-holder request/authorization and to keep
   reports private until that authorization and a deletion/withdrawal path are
   implemented.
2. The currently documented Tracker path cannot support an R6 acquisition
   adapter. HTML scraping, browser automation, hidden endpoints, or replaying
   site calls would conflict with Tracker's published-interface and
   anti-scraping terms, and may also conflict with Ubisoft's anti-scraping/API
   rules. The only acceptable alternatives are (a) a written Tracker license or
   partner feed that explicitly covers R6 and downstream retention/publication,
   or (b) a first-party Ubisoft/authorized export with terms permitting the
   intended use.
3. “Private source retention” must mean minimization, not merely hiding a raw
   payload. Store only fields needed to produce the requested analysis, encrypt
   access-controlled source material, set a short documented retention period,
   and propagate deletion/withdrawal to snapshots, derived analyses, reports,
   backups, and search caches where technically possible.
4. A published report is a separate release decision. It must not expose raw
   match payloads, stable account identifiers, unrelated players, or private
   provenance. If reports are private or unlisted, enforce authorization at the
   server boundary; do not rely on robots.txt. If reports are intended to be
   indexable, publish only after a documented rights/consent decision and a
   removal process.
5. Text-only operator/map labels are the launch-safe presentation. Any image,
   blueprint, logo, or icon requires an asset register containing source URL,
   owner/licensor, exact grant, attribution requirements, allowed commercial
   status, and takedown contact. Do not infer permission from an official
   download button or a fan-kit label.

## Unresolved risks requiring explicit approval

* No reviewed first-party source grants this project rights to Tracker's R6
  dataset, its match-history records, or its account-resolution mechanism. The
  source lineage (who supplied the data to Tracker, under what terms, and how
  deletion requests propagate) is not documented in the public sources above.
* The Tracker Terms and Privacy Policy are old relative to the current site and
  do not answer whether a particular R6 page, API response, or account's
  visibility setting permits downstream retention. Obtain written clarification
  rather than relying on silence or robots.txt.
* The legal basis, jurisdictional roles, age/minor handling, and retention
  schedule for this project's processing need counsel/privacy-owner approval.
  Ubisoft and Tracker policies describe rights but do not decide this project's
  controller/processor role or lawful basis.
* Search engines other than Google, cached copies, links, screenshots, and
  third-party indexing may outlive a report. A deletion workflow needs an
  operational owner, audit trail, and removal requests for both the product and
  search providers.
* Official asset pages contain third-party elements and changing content. Asset
  provenance and rights must be rechecked before each release; avoid voice,
  music, extracted game files, and imagery with unclear ownership.

## Architecture and launch constraints

* **Acquisition gate:** no production adapter for Tracker R6 until a written
  authorization/licence or an authorized first-party feed is recorded. No
  scraping, reverse engineering, account login sharing, bot-created accounts,
  undocumented endpoints, or bypass of robots/security controls.
* **Selector gate:** resolve handles only on an explicit user request; prefer a
  stable internal reference after resolution; never put account identifiers in
  URLs, logs, fixtures, analytics, commits, or public issue comments.
* **Data gate:** separate source, derived analysis, and report artifacts. Encrypt
  and restrict source data; use synthetic fixtures; apply field minimization,
  retention expiry, deletion propagation, and access/audit logging.
* **Publication gate:** private reports require authentication/authorization
  and noindex headers where crawlable. Public/indexable reports require a
  recorded consent/rights decision, privacy review, redaction of all unrelated
  players, and a takedown/erasure procedure. Use password protection for content
  that must not be discoverable; robots.txt is supplementary only.
* **Asset gate:** ship text or original/licensed artwork by default. For Ubisoft
  assets, retain only a rights record and use only an explicitly permitted
  channel; do not redistribute standalone game assets under the Video Policy.
* **Freshness gate:** terms, API availability, robots rules, asset rights, and
  data visibility can change. Recheck them before launch and on a scheduled
  policy review; stop acquisition/publication on a material change.

## Source register

All links below are first-party or standards-owner sources used for the facts
above.

* [Ubisoft Terms of Use 5.0 (January 2026)](https://www.ubisoft.com/legal/export/documents/en-INTL-termsofuse-5.0.pdf)
* [Ubisoft Privacy Policy (January 2026)](https://www.ubisoft.com/legal/documents/privacypolicy/en-INTL)
* [Ubisoft Video Policy](https://www.ubisoft.com/legal/documents/videopolicy/en-INTL)
* [Official Siege media/fan kits](https://www.ubisoft.com/en-us/game/rainbow-six/siege/game-info/media)
* [Official Siege operators](https://www.ubisoft.com/en-us/game/rainbow-six/siege/game-info/operators)
* [Official Siege maps and blueprints](https://www.ubisoft.com/en-us/game/rainbow-six/siege/game-info/maps)
* [Tracker Network Terms of Service](https://thetrackernetwork.com/home/tos)
* [Tracker Network Privacy Policy](https://thetrackernetwork.com/home/privacypolicy)
* [Tracker developer documentation](https://tracker.gg/developers/docs)
* [Tracker data-ingest documentation](https://tracker.gg/developers/docs/data-ingest)
* [Tracker Developer API FAQ](https://trackernetwork.freshdesk.com/support/solutions/articles/19000152565-developer-apis-faqs)
* [Tracker R6 API support response](https://feedback.tracker.gg/t/rainbow-six-siege-api-for-devs/54318)
* [Tracker robots.txt](https://tracker.gg/robots.txt)
* [RFC 9309 Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309)
* [Google robots.txt guidance](https://developers.google.com/search/docs/crawling-indexing/robots/intro)
* [Google noindex guidance](https://developers.google.com/search/docs/crawling-indexing/block-indexing)
