# Stage 2 local draft status

## Scope and approval boundary

This is local-only Stage 2 testing in the isolated `DAJA-Supabase-Test` copy.
The user approved the local migration, mock-only tests, local function serving,
and temporary synthetic photo fixture. No hosted Supabase project, public
website, administrator dashboard, or browser storage was changed. No real
OpenAI API call was made.

## Architecture drafted

1. **Bilingual chat and classification** — `support-chat` checks affirmative,
   version-matched AI consent before rate limiting or classification. It sends
   only bounded conversation content to a structured-output OpenAI client,
   redacting detected phone/email patterns. It does not save chat messages.
2. **Customer request submission** — `submit-support-request` requires AI and
   request-storage consent. It fails closed while retention is unset, excludes
   contact/location fields from the classifier input, persists validated
   request and category fields via the server-only service role, and persists
   conversation turns only with separate consent.
3. **Photo upload** — `support-photo-upload` requires the request's random
   request capability/idempotency token and current photo-storage consent,
   bounds the upload to 10 MiB, checks JPEG/PNG/WebP signatures, writes only through the
   service role to the private bucket, and relies on the database photo cap.
   Photos are for human review and are not sent to OpenAI.
4. **Urgency and human handoff** — deterministic signal checks supplement
   model flags; fixed Albanian/English safety notices recommend professional
   assessment without repair instructions. Categories/uncertainty and a
   non-diagnostic report are returned. The existing company WhatsApp URL is
   configuration-driven; contact information is added to its prefilled text
   only after separate WhatsApp-handoff consent. Opening/sending remains the
   customer's action.
5. **Authorization boundary** — public endpoints have no customer read route.
   Existing administrator-only RLS remains authoritative; no admin endpoint
   or dashboard code was added. The service-role key is read only in server
   functions.

## Local files drafted

- `supabase/functions/_shared/`: contracts, input validation, HTTP/CORS,
  HMAC rate limiting, secret-safe client setup, redaction, urgency handling,
  structured OpenAI request, 25 synthetic bilingual evaluation cases, and a
  metrics evaluator.
- `supabase/functions/support-chat/`: chat handler and mocked-handler tests.
- `supabase/functions/submit-support-request/`: submission handler and
  consent/retention/handoff tests.
- `supabase/functions/support-photo-upload/`: capability-protected upload
  handler and consent/content-signature tests.
- `supabase/migrations/20270101235000_stage2_customer_access_capability.sql`:
  applied only to the local PostgreSQL 17 test database. It remains
  unapplied to any hosted project.
- `supabase/config.toml`: local-only function entries declare public
  invocation mode. Functions were served only on the local Edge Runtime; none
  was deployed.
- `supabase/functions/README.md`: secrets-by-name, trust boundaries, pending
  conditions, and test limitations.

## Verification status

| Area | Status |
|---|---|
| PostgreSQL version | 17.12 |
| Stage 1/2 migration lint | PASS; no public-schema errors |
| RLS and retention pgTAP suite | 28/28 PASS after the Stage 2 migration |
| Stage 1 Storage/Auth/purge suite | Previously 38 PASS |
| Deno type-check | PASS for all Edge Function sources and tests |
| Stage 2 mock-only Deno tests | 26/26 PASS |
| Albanian/English and category handling | PASS with synthetic mocked responses; all eight categories and multiple-category output validated |
| Consent and request submission | Missing consent denied in local runtime; successful submission/handoff covered with mocked dependencies |
| OpenAI provider failures | PASS with injected mock responses; no external calls |
| Local rate limiting / forwarded IP | PASS; changing client-supplied forwarded values did not evade the 15-request limit |
| Photo upload/body-size boundary | PASS locally: 10 MiB - 1 and 10 MiB accepted; 10 MiB + 1 rejected with HTTP 413 |
| Photo authorization and signature | PASS locally: wrong capability HTTP 403; invalid image bytes HTTP 400 |
| Administrator authorization | 28/28 RLS assertions PASS, including anonymous/non-admin/forged metadata denial and server-assigned admin access |
| Temporary retention and fixture cleanup | PASS; retention restored to `NULL`, synthetic request/photo rows, bucket objects, and rate-limit rows removed |
| Hosted project, public website, administrator dashboard | **UNCHANGED** |
| Real OpenAI connectivity/classification accuracy | **NOT TESTED**; no API calls made |
| Actual successful DB submission using live AI | **NOT TESTED**; submission succeeded only in mocked handler tests |

The local Edge Runtime was served for the approved checks. Its configured
OpenAI key was empty, so valid AI requests failed closed before any network
call. The website secret scan found no OpenAI or service-role key patterns in
the HTML/assets; no environment files were opened.

The broad Deno formatting check reports pre-existing formatting/line-ending
differences in untouched files. All TypeScript files changed during this test
phase pass targeted formatting checks; unrelated files were not reformatted.

## Remaining limitations

- Retention is again `NULL`; new local request storage remains blocked until a
  business/legal retention period is approved.
- The local gateway behavior was tested, but hosted gateway behavior has not
  been verified. CORS and the publishable key are not authentication.
- The upload handler's 10 MiB boundary passed through the local Edge Runtime.
  Supabase's published Edge Function limits do not specify a request-body-size
  maximum, so this does not establish a hosted ingress limit.
- The notice text/version and retention duration require business/legal
  approval. No consent wording is represented as legally approved.
- The actual OpenAI model's classification accuracy remains unmeasured; the
  successful classification scenarios used deterministic mocked responses.

## Approval boundary

Any hosted migration/deployment, website or admin integration, real OpenAI
request, or change to the retention policy requires separate approval.
