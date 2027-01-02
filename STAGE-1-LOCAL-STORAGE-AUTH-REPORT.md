# Stage 1 local Storage, Auth, and purge test report

## Result

**PASS — 38 checks; FAIL — 0.** Tests ran only against the isolated local
Supabase project `daja-stage1-test` on PostgreSQL 17.12. All test identities,
requests, and image objects were synthetic. No hosted Supabase project,
website, administrator dashboard, or browser storage was changed.

The separate local PostgreSQL migration suite previously passed **28/28
pgTAP assertions**. The migration and Storage policies are applied only to the
local test stack.

## PASS / FAIL / NOT TESTED

| Requirement | Result | Finding |
|---|---|---|
| Local project and PostgreSQL 17 guard | **PASS** | Runner confirmed loopback endpoints and PostgreSQL 17.12. |
| Private photo bucket and policy configuration | **PASS** | Bucket is private, limited to 10 MiB and JPEG/PNG/WebP; all five expected local Storage policies were present. |
| Anonymous access to customer requests | **PASS** | REST returned HTTP 401. |
| Non-admin and forged-admin request access | **PASS** | Authenticated ordinary user and user with forged `user_metadata.role=admin` each saw zero rows. |
| Server-assigned administrator access | **PASS** | Synthetic user with server-assigned `app_metadata.role=admin` could read its request and photo. |
| Anonymous/non-admin photo access | **PASS** | Listing returned HTTP 200 with an empty result; direct downloads and signed-URL creation were denied. Assertions checked result contents, not status alone. |
| Forged user metadata photo access | **PASS** | User-editable admin claim did not grant listing access. |
| Direct client photo upload/update | **PASS** | Authenticated non-admin upload and update attempts were denied. |
| Direct client photo deletion | **PASS, with API caveat** | Storage returned HTTP 200, but an admin follow-up read confirmed the photo still existed. Do not treat the HTTP status alone as proof of deletion. |
| Signed URL access and expiration | **PASS** | Administrator-minted URL worked before its 10-second expiration and failed afterward. A signed URL is a bearer credential until it expires. |
| Consent validation | **PASS — database guards** | Missing AI-processing, request-storage, conversation-storage, and photo consent were rejected. No customer-facing intake/chat function was under test. |
| Purge function authentication | **PASS** | Local function rejected missing and incorrect bearer secrets with HTTP 401. |
| Purge deletion and retry | **PASS** | Due, closed synthetic request/photo were deleted. A deliberately malformed object caused a controlled failure that retained the request; after removing the malformed object, retry deleted it. An open request remained. |
| Scheduled automatic deletion | **NOT TESTED** | The worker was invoked manually. No scheduler or hosted secret was configured. |
| Customer-facing AI, intake, photo upload, and OpenAI consent flow | **NOT TESTED** | Those Edge Functions are not implemented or deployed; database consent guards do not prove an AI request is blocked end to end. |
| Existing administrator system integration | **NOT TESTED** | Synthetic Supabase Auth/RLS roles were tested; no connection to the website's existing admin system was made. |
| Schema rollback | **NOT TESTED** | No schema rollback/reset was run. Synthetic test rows, Auth users, Storage objects, and a temporary probe were cleaned up instead. |
| Hosted project, public site, admin dashboard, and localStorage unchanged | **PASS** | All applied test changes were confined to the isolated local Supabase stack and its test-copy files. |

## Cleanup and current state

- Final suite: **38 PASS, 0 FAIL**.
- PostgreSQL migration suite: **28/28 pgTAP assertions passed**.
- Verified zero synthetic support requests, photo metadata, purge claims,
  Storage objects, and test Auth users.
- Retention returned to unset; the temporary diagnostic SQL function is absent.
- Ephemeral local function-secret file was removed without reading it.
- The local Supabase Docker stack remains running with its private test bucket
  and policies. The local purge function server was stopped.

## Test interpretation and follow-up

The successful results demonstrate local database/Storage RLS behavior and
the manually invoked purge worker under synthetic conditions. They do **not**
establish production readiness, end-to-end customer consent handling, secure
photo intake, AI/OpenAI integration, scheduled deletion, or compatibility with
the existing website administrator system.

Before any hosted implementation, separately review the function/API design,
configure an approved retention period, build the customer-facing Edge
Functions, and test the scheduler and full consent-to-upload flow in an
isolated environment. Obtain explicit approval before any hosted SQL, bucket,
secret, schedule, or deployment change.
