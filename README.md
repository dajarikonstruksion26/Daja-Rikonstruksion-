# DAJA Rikonstruksion — Supabase backend

This is an isolated backend test copy. It is not connected to the public website. Database migrations, Storage policies, a private test bucket, Auth/RLS checks, and the purge worker were exercised only in the local Supabase stack.

## Verified current state

- `https://www.dajarikonstruksion.company/` responds with HTTP 200 and a `Server: Vercel` header. The live host is Vercel, not GitHub Pages.
- The local website copy is `Downloads/index.html` plus `Downloads/assets/conrad-corfu/`.
- The local Downloads folder and supplied archive have no Git repository, app package manifest, API, or backend. A VS Code MCP connection file exists at `.vscode/mcp.json`; it is not app runtime configuration.
- The connected Supabase project is `DAJA-Rikonstruksion-AI`. Its `public` schema has no application tables; no Edge Functions or Storage buckets were present during the read-only inspection.
- Existing work records are browser-local; this scaffold does not migrate or alter them.

## Structure

```text
demo/
  index.html
  app.mjs
  styles.css
  app.test.mjs
supabase/
  config.toml
  functions/
    README.md
    purge-expired-support-data/
      index.ts
    _shared/
      contracts.ts
      openai.ts
      classification-cases.json
      evaluate-classification.ts
    support-chat/
      index.ts
      handler.test.ts
    submit-support-request/
      index.ts
      handler.test.ts
    support-photo-upload/
      index.ts
      handler.test.ts
  migrations/
    20270101224900_stage1_support_security.sql
    20270101235000_stage2_customer_access_capability.sql
  policies/
    support-request-photos.sql
  tests/
    stage1_support_security.test.sql
STAGE-1-LOCAL-TEST-SETUP.md
STAGE-1-REVIEW.md
STAGE-1-SECURITY-PLAN.md
STAGE-2-LOCAL-DRAFT-STATUS.md
```

The migration, Storage policy, and purge Edge Function remain **local test drafts** for any hosted project. They were applied or served only in the isolated local stack. No hosted SQL, bucket, secret, schedule, or function deployment occurred. Do not apply or deploy without explicit approval for that exact hosted operation.

## Supabase setup

1. Review `STAGE-1-LOCAL-STORAGE-AUTH-REPORT.md`; retention remains unset pending business/legal approval.
2. Before any hosted change, inspect current Storage policies and obtain explicit approval to apply the exact migration and separately create the private bucket/apply its policies.
3. Stage 2 customer-facing function sources and mock-only tests were checked locally. The Stage 2 migration is applied only to the local PostgreSQL 17 stack; 26/26 Deno tests pass. No real OpenAI calls were made, so model accuracy remains unmeasured. Keep OpenAI and service-role credentials server-side; never put secret values in the frontend, Git, or chat.
4. Configure and test the purge schedule only after a retention period is approved. End-to-end AI consent, intake, scheduled deletion, and schema rollback remain untested.
5. Connecting the Vercel website and adding a dashboard link require later, separate approval. Neither has been done.

PostgreSQL 17 migration tests passed 28/28 pgTAP assertions. The local
Storage/Auth/purge integration suite passed 38 checks with no failures. The
test copy's Docker stack remains running; the purge function server is stopped.
See `STAGE-1-LOCAL-TEST-SETUP.md` and
`STAGE-1-LOCAL-STORAGE-AUTH-REPORT.md` for scope and limitations.

## Stage 2 local draft status

- Local source drafts exist for `support-chat`, `submit-support-request`, and `support-photo-upload`; the additive customer-token migration is applied only to the local test database.
- Deno type-check passed and 26 mock-only synthetic tests passed. Actual OpenAI accuracy is unmeasured.
- No OpenAI API call was made; the website, dashboard, and hosted Supabase project remain unchanged.
- Local retention is `NULL` again; synthetic photo/request records and Storage objects were cleaned up. No database reset was performed.

See `STAGE-2-LOCAL-DRAFT-STATUS.md` and `supabase/functions/README.md`.

## No-cost local assistant demo

The standalone `demo/` page uses deterministic mock responses only. It does not call OpenAI, Supabase, or the customer Edge Functions and does not persist data in browser storage. Use synthetic values only. Contact details remain in memory for the current tab and appear only after consent. The WhatsApp action opens the existing public company contact link only after a separate consent and click; the user must review and send the message themselves.

Run from this project directory with Python already installed:

```powershell
python -m http.server 4173 --bind 127.0.0.1 --directory .\demo
```

Then open `http://127.0.0.1:4173/`. Stop the local server with `Ctrl+C`.
Run the demo logic tests with:

```powershell
.\tools\node-v26.15.1-win-x64\node.exe --test .\demo\app.test.mjs
```

## Not included yet

- The Stage 2 migration is not applied to any hosted project. Stage 2 endpoints are available only in the local Edge Runtime.
- No OpenAI call is made and no AI assistant is operational.
- The standalone local demo is a mock UI only; it is not connected to the public website or support backend.
- No real customer data, photos, or conversation history have been sent to or stored in Supabase; synthetic test records were deleted after local checks.
- No change was made to the existing website, localStorage data, or administrator authentication/dashboard.
