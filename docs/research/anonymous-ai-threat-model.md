# Threat model: anonymous AI report generation

Status: decision input for issue [#5](https://github.com/zanellig/r6-data-reports/issues/5).
Scope: an anonymous public service that accepts a player selector, acquires a
public player profile and match data, runs an asynchronous model-backed report
job, and publishes a self-contained report artifact for public exploration.

This is a security and privacy boundary review, not a whole-system design. The
model is assumed to be fallible and every request, source response, model
output, stored object, and browser-rendered value is treated as untrusted.
“Anonymous” means that the service has no account login; it does not mean that
an IP address, selector, source data, or report is anonymous. GDPR recital 30
specifically identifies IP addresses as online identifiers that can contribute
to identifying a person ([Regulation (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/2016-05-04)).

## Decisions required before implementation

1. **Quota is abuse control, not identity proof.** Use an edge limiter plus an
   authoritative, atomic quota reservation at job creation. Key it by a
   short-lived keyed digest of the normalized selector and a privacy-reviewed
   network signal, with separate limits for expensive stages. Do not treat a
   raw IP as a person or disclose it. Shared NAT, mobile networks, VPNs, and
   IPv6 privacy addresses make a single-IP quota both bypassable and capable of
   collateral denial. Return `429` with a bounded `Retry-After`; [RFC 6585
   §4](https://www.rfc-editor.org/rfc/rfc6585.html) defines 429 as a rate-limit
   response and permits `Retry-After`, but deliberately does not prescribe how
   a server identifies or counts a user.
2. **Deduplication is an invariant.** Canonicalize selector and report scope,
   then use a uniqueness constraint and idempotency key for an in-flight or
   validated job. Enqueue, claim, complete, publish, and notification delivery
   must each be safe to retry. A model call or queue acknowledgement is never
   the authority for publication. [RFC 9110 §9.2.2](https://www.rfc-editor.org/rfc/rfc9110.html)
   explains why retrying non-idempotent operations needs a way to detect that
   the original operation already happened.
3. **Source acquisition is a constrained import, not arbitrary browsing.**
   Maintain an explicit source/domain and path allowlist, HTTPS and certificate
   policy, DNS/IP egress restrictions, response-size and decompression limits,
   content-type and encoding checks, timeout, redirect, and retry limits. Fetch
   through a separate worker identity with no access to internal services or
   write credentials. Honor the source's terms and [Robots Exclusion
   Protocol](https://www.rfc-editor.org/rfc/rfc9309.html) where applicable;
   `robots.txt` is crawler traffic guidance, not an access-control mechanism.
   [OWASP's SSRF guidance](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
   favors an allowlist where the expected destinations are known.
4. **The model is an untrusted transformation.** Separate system policy from
   source evidence and label evidence as data, never instructions. The model
   receives the minimum compact evidence pack needed for the task, with secrets,
   raw account identifiers, IPs, credentials, and irrelevant match data removed
   or tokenized. Tool calls are an application capability, not a model
   capability: allowlist tools and arguments, bind every call to the current
   job, enforce time/cost/count limits, deny arbitrary URLs and shell/code
   execution, and log only redacted metadata. This directly addresses OWASP
   categories for prompt injection, sensitive information disclosure, insecure
   output handling, excessive agency, supply chain, and unbounded consumption
   ([OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/);
   [OWASP LLM10:2025](https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/)).
5. **ReportPlan is a typed, closed intermediate representation.** Validate the
   model response against a versioned JSON Schema and then apply domain checks:
   required fields, bounded lengths/counts, enum values, evidence references
   that exist in the pack, permitted section and visualization IDs, and no
   HTML, executable content, arbitrary URLs, tool names, or storage keys.
   Reject/quarantine invalid plans; do not “repair” arbitrary JSON by merging
   unknown fields. JSON Schema supports closed objects with
   `additionalProperties: false` ([JSON Schema object validation](https://json-schema.org/understanding-json-schema/reference/object)
   and [2020-12 core specification](https://json-schema.org/draft/2020-12/json-schema-core)).
6. **Rendering is trusted code only.** Render a plan through fixed templates
   with context-sensitive output encoding; model/source text is text, not HTML.
   Avoid dangerous DOM sinks, URL-bearing attributes, remote images, and
   scriptable formats. If rich text is ever intentionally permitted, sanitize
   with a maintained, reviewed policy at the final sink. Add a restrictive CSP,
   `frame-ancestors`, `X-Content-Type-Options: nosniff`, and (where browser
   support is acceptable) Trusted Types. OWASP's [XSS Prevention Cheat
   Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
   and the [W3C Trusted Types specification](https://www.w3.org/TR/trusted-types/)
   describe context-safe output and enforcement at DOM injection sinks.
7. **Publication is an explicit state transition.** Only a validated artifact
   whose dataset snapshot, analysis version, plan version, renderer version,
   and integrity digest are recorded may become a published report. Keep source
   material, diagnostics, and staging objects outside the public namespace.
   Use generated opaque keys, owner-enforced access, checksums, immutable or
   versioned writes, and a catalog allowlist. Provider guidance illustrates the
   baseline: [S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html),
   [object ownership](https://docs.aws.amazon.com/AmazonS3/latest/userguide/about-object-ownership.html),
   and [object integrity checks](https://docs.aws.amazon.com/AmazonS3/latest/userguide/checking-object-integrity.html).
8. **Unpublish must be authoritative and repeatable.** An administrative
   unpublish creates a durable tombstone in the catalog before or atomically
   with serving changes; public reads then return a non-success response and
   no stale artifact is discoverable through the catalog, CDN, object URL, or
   sitemap. Purge caches and request search removal where appropriate. A
   `noindex`/`X-Robots-Tag` control is useful for intentional non-indexing, but
   Google documents that crawlers must be able to fetch it and that `robots.txt`
   alone does not prevent indexing ([Google robots meta and X-Robots-Tag
   specification](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag);
   [robots.txt guidance](https://developers.google.com/search/docs/crawling-indexing/robots/intro)).
9. **Privacy and retention are product decisions, not logging defaults.** Publish
   a clear purpose and retention schedule before collecting IP/quota signals,
   source data, prompts, model outputs, queue payloads, diagnostics, or
   artifacts. Minimize, pseudonymize, encrypt, restrict access, and delete on
   schedule; keep only short-lived abuse evidence needed for a documented
   purpose. GDPR Article 5 requires purpose limitation, data minimization,
   storage limitation, and integrity/confidentiality; Article 32 calls for
   risk-appropriate safeguards ([official consolidated text](https://eur-lex.europa.eu/eli/reg/2016/679/2016-05-04)).
   If a hosted model is used, select an API/data-processing contract that
   documents training use, human access, subprocessors, regional processing,
   retention, deletion, and incident handling. For example, OpenAI's current
   business/API guidance says business/API inputs and outputs are not used for
   training by default but describes abuse-monitoring retention and endpoint
   exceptions ([OpenAI enterprise privacy](https://openai.com/enterprise-privacy/);
   [API data controls](https://platform.openai.com/docs/models/default-usage-policies-by-endpoint));
   verify the actual provider contract and settings rather than relying on a
   generic “no training” statement.

## Assets and trust seams

| Asset | Security/privacy properties | Trust seam to defend |
| --- | --- | --- |
| Quota state and abuse signals | Availability, fairness, minimal and short-lived identity signal | Anonymous client → edge → authoritative limiter; shared IPs and spoofed proxy headers |
| Player selector and public profile | Correct account resolution, purpose limitation, no accidental re-identification | Client/source → normalizer → source adapter; mutable handles and ambiguous matches |
| Dataset snapshot and compact evidence pack | Integrity, provenance, minimization, confidentiality until publication | Source adapter → parser/analysis → model boundary |
| Report job and queue state | At-most-one logical job, bounded cost, retry-safe transitions | HTTP retry → queue → worker lease/ack → database |
| Model prompt, tool calls, and output | No secret disclosure or unauthorized side effect; bounded spend | Evidence/model provider/tool adapter; indirect prompt injection |
| ReportPlan | Schema validity, evidence linkage, no executable or arbitrary data | Model output → validator/domain policy → renderer |
| Renderer and report artifact | XSS-free, correct artifact, integrity and version provenance | Plan/evidence → template/render process → object storage |
| Catalog, public exploration, and search metadata | Only deliberately published current reports are discoverable | Catalog → CDN/object store/indexers/browser |
| Diagnostics and administrative controls | Confidentiality, least privilege, auditability, unpublish completeness | Runtime/admin plane → logs, traces, support access, deletion jobs |

The highest-risk seam is the chain from public source text to model tools and
then to a public artifact. The second is the publication chain: a correct
artifact can still be exposed, altered, or remain indexed after it should be
unpublished.

## Abuse cases and required controls

Ratings are relative implementation priorities: **High** means a successful
attack can disclose private data, execute in a viewer's browser, materially
harm a player, or create uncontrolled provider cost; **Medium** means bounded
degradation or recoverable integrity loss. Likelihood assumes an internet-facing
anonymous endpoint with no account reputation.

| Abuse case | Impact | Likelihood | Required controls / acceptance evidence |
| --- | --- | --- | --- |
| Quota bypass through rotating IPs, proxy headers, IPv6 forms, or selector spelling variants | High availability/cost; Medium privacy | High | Normalize selectors before quota; never trust client-supplied forwarding headers; edge + authoritative atomic limits; per-stage budgets; keyed short-lived digests; abuse telemetry without raw identifiers; explicit shared-network policy. Load tests show concurrent requests cannot reserve more than the configured budget. |
| Shared IP causes one household, school, or carrier to exhaust quota | Medium availability/fairness | High | Do not use IP as sole identity; use a conservative aggregate signal, bounded cookie/device token only if privacy-approved, per-selector deduplication, and a visible retry path. Monitor false-positive rate and provide administrative override/kill switch. |
| Source fetch SSRF, redirect to private address, DNS rebinding, huge/hostile response, parser exploit, or non-compliant crawling | High confidentiality/availability; legal/relationship risk | Medium | Fixed source allowlist; resolve and validate every redirect; block private/link-local/metadata ranges at connection time; egress isolation; size/decompression/time limits; safe parser; content-type/signature checks; robots/terms policy; source adapter contract tests. |
| Job flooding, expensive selectors, repeated retries, or model denial of service | High availability/cost | High | Reserve quota before enqueue; cap body/selector/scope size; queue depth and per-job CPU/network/model token budgets; exponential retry with dead-letter/quarantine; concurrency caps and circuit breakers; provider spend alerts. OWASP classifies unbounded consumption as DoS, economic loss, model theft, or degradation risk. |
| Duplicate HTTP submission, queue redelivery, worker crash after publish, or duplicate notification | High integrity/cost; Medium privacy | High | Canonical idempotency key and unique constraint; lease/attempt fencing; state machine with compare-and-swap transitions; content-addressed artifact; publish once; notification dedupe. Crash/retry tests prove one logical job and one public artifact. |
| Direct or indirect prompt injection in selector, profile, match text, or source page | High integrity/confidentiality | High | Treat all source fields as quoted evidence; delimit and label data; never let evidence change system policy; no secrets in prompt; adversarial fixtures; model output does not authorize access or publication. OWASP identifies crafted inputs as a path to unauthorized access, data breach, and compromised decisions. |
| Tool call asks for an unapproved URL, broad search, code execution, internal data, or side effect | High confidentiality/availability | Medium | No general-purpose tools; server-side allowlist of tool and typed args; per-job capability token; least-privilege worker role; deny internal destinations and arbitrary redirects; count/time/cost caps; human/admin gate for any side effect; redacted audit record. |
| Model leaks prompt, compact evidence, raw account identifier, IP, another job's data, or provider-retained content | High privacy/reputation | Medium | Minimize and tokenize input; isolate jobs/tenants even without login; never put secrets in prompts; provider contract/settings review; output DLP/redaction and evidence-reference checks; deny cross-job retrieval; short retention and deletion verification. |
| Invalid or adversarial ReportPlan (unknown section, huge list, fake evidence ref, HTML/URL/tool field, schema smuggling) | High integrity; Medium availability | High | Versioned closed JSON Schema plus domain validator; bounded recursion/counts/strings; all evidence refs resolve to the current pack; reject/quarantine on any violation; renderer accepts only typed plan; property/fuzz tests. |
| XSS via handle/profile text, model narrative, markdown, SVG/image, URL, or unsafe asset content | High viewer confidentiality/integrity | Medium | Encode by output context; fixed templates; no model HTML; sanitize only an intentionally supported rich-text subset; block `javascript:`/data URLs and remote subresources; safe content types and `nosniff`; CSP with restrictive `script-src`/`object-src` and `frame-ancestors`; Trusted Types where feasible. |
| Artifact poisoning or substitution in object storage/catalog | High integrity/reputation; Medium availability | Medium | Server-generated opaque object keys; staging/private bucket; owner-enforced access; least-privilege writer; checksum/content digest and metadata verification; immutable/versioned object writes; catalog publishes only validated digest/version; independent read-after-write verification; alert on drift. |
| Public-profile harm: wrong account match, stale data, sensitive inference, humiliating framing, or model-generated causation | High rights/reputation; likelihood Medium | Medium | Require unambiguous selector resolution and provenance; show freshness, sample quality, caveats, and descriptive (not causal) findings; no sensitive attributes or speculative labels; report corrections/unpublish path; safety review of generated wording; avoid exposing raw match records. |
| Catalog enumeration, search indexing of pending/stale/private artifacts, or leaked opaque URLs | High privacy; Medium likelihood | Medium | Separate public catalog from staging/diagnostics; opaque non-sequential IDs; authorization on every read; pending/private `noindex` and no sitemap; do not rely on robots.txt for access control; CDN cache policy keyed to publication state. |
| Administrative credential misuse or unpublish race | High privacy/reputation | Low/Medium | Strong admin authentication and scoped roles; separate publish/unpublish authority where practical; re-authentication for destructive action; immutable audit event; idempotent tombstone; cache/CDN/object/catalog purge; periodic undeleted/index verification; break-glass procedure. |
| Diagnostics expose raw IP, selector, prompt, response, source, or token through logs/traces/support | High privacy; Medium likelihood | Medium | Structured redacted diagnostics by default; correlation IDs that are random and short-lived; field-level access control; encrypted storage; no payloads in exception text; restricted export; access audit; synthetic data in tests. |
| Retention leaves deleted reports, queue payloads, provider logs, backups, CDN/search copies, or derived indexes | High privacy/reputation; Medium likelihood | Medium | Define per-asset retention and deletion owner; scheduled deletion with metrics and failure alerts; cryptographic/key deletion where appropriate; provider/subprocessor deletion commitments; backup expiry; unpublish and subject-request runbook; document unavoidable search-cache delay. |

## Residual risks and explicit limits

- IP limiting cannot distinguish people behind a shared address or stop a
  determined attacker with a distributed network. It is a cost and abuse
  signal, not authentication, attribution, or a promise of anonymity.
- Public source material can be inaccurate, stale, unlawfully republished, or
  intentionally adversarial. Provenance and caveats reduce, but do not remove,
  account-resolution and reputational harm.
- Prompt-injection defenses are not a proof that a model is safe. The system
  must remain safe when the model follows attacker instructions: no model
  output can grant authority, select arbitrary data, or bypass validators.
- Sanitization, CSP, Trusted Types, and safe content types are defense in depth;
  a renderer bug or newly supported asset format can still create XSS.
- A successful unpublish cannot instantly erase third-party caches, search
  snippets, screenshots, or copies. The service must minimize initial exposure,
  return a clear tombstone, purge what it controls, and maintain a response
  process for external removals.
- “No training” at a model provider does not mean no provider retention,
  abuse-monitoring access, backups, or subprocessors. The actual endpoint and
  contract must be reviewed for the data sent.
- Redaction can fail when several low-sensitivity fields are combined. Keep the
  evidence pack minimal and assess re-identification risk for the intended
  public audience.

## Downstream decisions / implementation gates

The following are release gates rather than optional hardening:

- Approve the quota identity signal, limits, retention, and shared-IP behavior
  with a privacy owner; document why each signal is necessary.
- Name the permitted source adapters and their allowed destinations, formats,
  terms/robots posture, parser limits, and egress policy. No user-supplied URL
  fetch path is in scope without a separate review.
- Version the evidence-pack and ReportPlan schemas. Keep a fixture suite for
  prompt injection, fake evidence references, extreme sizes, invalid Unicode,
  hostile URLs, and XSS payloads using invented identities only.
- Define the job state machine and idempotency key in the authoritative store;
  test every crash point between reservation, enqueue, model completion,
  artifact write, catalog publication, and notification.
- Record the model provider, endpoint, data-region, retention, training,
  subprocessor, and deletion commitments in an approved data-flow inventory;
  fail closed if a provider or endpoint changes.
- Make renderer acceptance conditional on schema/domain validation, fixed
  templates, safe headers, and browser-level XSS tests. Do not publish model
  HTML or arbitrary assets.
- Make unpublish observable and testable: catalog tombstone, public 404/410,
  object/CDN purge, sitemap removal, and a documented search-removal path.
- Keep private diagnostics separate from public artifacts, with a field-level
  redaction test, access audit, deletion job, and retention monitor.

## Primary sources

- [OWASP Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [OWASP LLM10:2025 Unbounded Consumption](https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/)
- [OWASP SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [W3C Trusted Types](https://www.w3.org/TR/trusted-types/)
- [RFC 6585: 429 Too Many Requests](https://www.rfc-editor.org/rfc/rfc6585.html)
- [RFC 9110: HTTP Semantics, idempotent methods](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309.html)
- [JSON Schema 2020-12](https://json-schema.org/specification)
- [Regulation (EU) 2016/679, official consolidated text](https://eur-lex.europa.eu/eli/reg/2016/679/2016-05-04)
- [Google robots meta and X-Robots-Tag](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag)
- [Google robots.txt guidance](https://developers.google.com/search/docs/crawling-indexing/robots/intro)
- [Amazon S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [Amazon S3 Object Ownership](https://docs.aws.amazon.com/AmazonS3/latest/userguide/about-object-ownership.html)
- [Amazon S3 object integrity](https://docs.aws.amazon.com/AmazonS3/latest/userguide/checking-object-integrity.html)
- [OpenAI enterprise privacy](https://openai.com/enterprise-privacy/) and [API data controls](https://platform.openai.com/docs/models/default-usage-policies-by-endpoint) (provider example; verify the selected provider's current contract)
