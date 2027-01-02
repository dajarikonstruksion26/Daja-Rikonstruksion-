# Stage 1 — security review, deletion design, rollback, and tests

**Scope:** the design drafts were applied/tested only in the isolated local Supabase stack. No hosted SQL was executed, no hosted objects or secrets were created, and no function was deployed. Runtime outcomes are recorded in [the local test report](./STAGE-1-LOCAL-STORAGE-AUTH-REPORT.md).

## Draft components

- Database tables, grants, RLS, consent guards, configurable retention, and purge-claim RPCs: `supabase/migrations/20270101224900_stage1_support_security.sql`
- Private Storage policies only (no bucket creation): `supabase/policies/support-request-photos.sql`
- Server-side purge worker: `supabase/functions/purge-expired-support-data/index.ts`
- Function authentication setting: `supabase/config.toml`

The isolated local test bucket is private, with a 10 MiB object limit and JPEG/PNG/WebP MIME allow-list. Any future hosted bucket must be created through the Supabase Storage dashboard/API only after separate approval. The Storage policy SQL adds policies to Supabase's existing `storage.objects`; it does not change that table's schema or existing object rows. Inspect effective Storage policies immediately before any hosted application.

## Design and test status

| Requirement | Result | Evidence / limitation |
|---|---|---|
| Correct the Storage RLS issue | **PASS — local runtime** | Restrictive read policy uses only bucket ID and server-assigned `app_metadata.role`; local tests confirmed admin-only photo access and blocked direct client writes. |
| Anonymous access to private customer information | **PASS — local runtime** | Anonymous request read returned 401. Photo listing returned HTTP 200 with an empty result; direct downloads and signed-URL creation were denied. Assertions checked object/row contents as well as status. |
| Administrator role protection | **PASS — synthetic local Auth** | Server-assigned app metadata granted access; forged user-editable metadata did not. The existing website's real administrator system was not connected or tested. |
| Consent-first persistence | **PASS — database guards; end-to-end intake NOT TESTED** | Local tests rejected missing AI-processing, request-storage, conversation-storage, and photo consent. No customer-facing AI/intake function exists to test whether it blocks an OpenAI call. |
| Retention configurable pending legal/business approval | **PASS — static design** | `retention_days` starts `NULL`, accepts only 1–3650 days, and no longer defaults to 12 months. A trigger rejects request storage until the setting is approved. Changing the setting is server-only and blocked while purge claims exist; it cannot be unset after requests have been stored. Setting it later applies the configured period relative to each request's `closed_at`. |
| Automated deletion design | **PASS — manual local worker; scheduler NOT TESTED** | Synthetic due/closed request and photo were deleted; a malformed object was retained for retry, then successfully purged after recovery. An open request remained. No scheduler is configured. |
| PostgreSQL 17 compatibility | **PASS — local PostgreSQL 17.12** | The migration applied locally and all 28 pgTAP assertions passed. |
| No changes to existing Supabase-managed tables | **PASS for the core migration; caveat for Storage policy draft** | The migration creates new `public` objects and references `auth.users` as an FK; it does not alter `auth`, `realtime`, or existing table schemas/rows. The separate Storage policy file adds policies to the existing `storage.objects` table, which is an intentional change to its access behavior. It creates no bucket. |
| Rollback preparation | **PASS — synthetic data cleanup; schema rollback NOT TESTED** | Test requests, Auth users, Storage objects, and a temporary probe were cleaned up and verified absent. No migration reset or schema rollback was run. |
| Service-role credentials server-side | **PASS — local source/runtime boundary; production NOT TESTED** | Local purge worker reads the service-role key only in its server runtime. Missing and incorrect purge bearer secrets were rejected. No production secret or deployment was used. |
| Existing website, localStorage, and administrator system preserved | **PASS — file inspection** | No website or administrator file was edited in this phase. The existing browser records were not accessed or changed. |

## Automated retention and deletion design

1. Keep `support_retention_settings.retention_days` `NULL` until business/legal review approves a concrete period. Request submission fails closed while it is `NULL`.
2. After approval, an authenticated administrator action calls the server-side retention-setting function. Its Edge Function must verify `app_metadata.role = 'admin'`; no browser may invoke the service-role RPC directly.
3. A private scheduler invokes `purge-expired-support-data` periodically. Store `PURGE_FUNCTION_SECRET` in Supabase Function Secrets and the scheduler's secret store (for example Vault when using Supabase Cron), not in source, browser code, or a checked-in config. The function has JWT verification disabled only because it checks this separate bearer secret itself.
4. The worker claims a small batch using row locks and a time-limited claim token. For every claimed request, it validates metadata paths, lists that request's private Storage folder, removes only UUID-named objects under that folder, verifies the folder is empty, then calls the guarded database purge RPC. Parent deletion cascades to messages, category classifications, photo metadata, events, and the claim row.
5. On a Storage or database failure, do not report the request deleted. Release the claim; if release fails, the lease expires and a later run can retry. If Storage listing/removal/verification is unavailable or ambiguous, retain the database rows and retry; do not assume deletion succeeded.
6. Remove `support_rate_limits` rows only after `expires_at`. Keep HMAC input and raw IP out of logs. Return aggregate counts only.
7. Alert on repeated failures without logging request content, phone, photo paths, or credentials. Test scheduler single-flight behavior and recovery from expired claims before production.

The retention setting applies retroactively: increasing it postpones eligible deletion; decreasing it may make older closed requests eligible on the next run. Changes are blocked while purge claims exist, and it cannot be unset once requests exist. Document this effect in the admin UI and require explicit confirmation for policy changes.

## Safe rollback procedure

### Before a future hosted application

1. Create a Supabase development branch or isolated test project. Do not use production for migration or synthetic-data tests.
2. Save the exact reviewed migration and policy file versions, and record a backup/restore point for the target project.
3. Confirm the private bucket is empty/new and inspect existing policies on `storage.objects`. Do not replace or drop unrelated policies.
4. Obtain approval for the exact migration, separate Storage policy application, bucket creation, secrets, and function deployment.

### If a migration fails before commit

- PostgreSQL should roll back the transaction. Confirm the migration runner reports failure and inspect only schema metadata before retrying.
- Do not retry blindly if the migration history or Storage metadata is uncertain.

### If a migration was committed but the feature is not live

- Disable the new function/scheduler first and keep the website unchanged.
- Prefer a forward corrective migration. Remove only objects created by this feature after verifying no requests, claims, or Storage objects exist.
- Drop the private bucket only through the supported Storage API/dashboard and only after verifying it is empty.
- Do not drop or reset any Supabase-managed schema/table.

### If customer data has already been collected

- Stop new writes and scheduled purges; preserve records and photos.
- Do not use `DROP TABLE`, project reset, or bucket deletion as rollback.
- Apply a reviewed forward fix, restore from backup only with an approved recovery plan, and verify request/photo consistency.

## Synthetic-only security test plan

For further test work, use only a local Supabase stack or isolated disposable branch after separate approval. Use synthetic records such as `Synthetic Test Customer`, reserved/fictitious phone values, fabricated addresses, and generated test images with no real people or property details. Never seed or copy production/customer records.

1. **Migration / PostgreSQL:** apply in an isolated PG17-compatible stack; verify all objects and RLS states; roll back the test transaction or reset only the disposable project.
2. **Consent gates:** with retention unset, request insertion must fail. After setting a test retention value, missing consent versions/timestamps must fail. Message insertion without conversation consent must fail. The chat function must reject missing/false AI consent before any OpenAI request. Once a synthetic request exists, setting retention back to `NULL` must fail.
3. **Roles/RLS:** test `anon`, authenticated user without role, user with forged `user_metadata.role='admin'`, and synthetic admin with server-assigned `app_metadata.role='admin'`. Only the last may read support rows. Verify no direct insert/update/delete for browser roles.
4. **Storage:** verify bucket is private; anon and non-admin cannot list objects, download directly without a token, or mint signed URLs. Admin access is allowed only through the intended authenticated route. Direct browser insert/update/delete to the support bucket must fail; server-created signed upload works only after consent. A signed URL is a bearer credential: anyone who possesses it can use it until expiry, so issue short-lived URLs and never log or expose them unnecessarily. Verify expired URLs fail and other buckets retain their existing policy behavior.
5. **Upload validation:** synthetic JPEG/PNG/WebP within size limit pass; unsupported MIME, oversized files, malformed paths, closed requests, missing consent, and a sixth photo fail. Test concurrent uploads to ensure the five-photo cap cannot be exceeded.
6. **Rate limiting:** exercise the configured chat/submission limits, concurrent requests, reset after window expiry, and expiry cleanup. Confirm only HMAC hashes are stored and raw IPs are absent from logs/database.
7. **Deletion:** `retention_days=NULL` claims nothing. With a temporary test setting, due closed synthetic records are claimed; open and not-yet-due records remain. Verify request-scoped Storage listing, removal, and empty-folder confirmation before database deletion; child rows cascade and request identifiers/paths stay out of logs. Simulate missing/incomplete uploads, Storage failure, DB failure after Storage success, retry, expired lease, two concurrent workers, and policy changes during a claim.
8. **Service-role boundary:** scan built frontend assets and browser network responses for service-role/OpenAI secrets. Verify secrets appear only as server environment variables and that the purge endpoint rejects missing/incorrect bearer authorization.
9. **Regression:** confirm the existing public website, administrator login, and `localStorage` are not modified by the separate implementation.

The PostgreSQL 17 migration suite and local Storage/Auth/purge integration
suite have been executed. See
`STAGE-1-LOCAL-STORAGE-AUTH-REPORT.md` for measured outcomes and untested
areas.
