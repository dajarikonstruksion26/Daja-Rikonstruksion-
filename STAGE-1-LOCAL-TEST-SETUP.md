# Stage 1 isolated local test setup

**Local testing completed.** The isolated stack is `daja-stage1-test` on
PostgreSQL 17.12. Migration tests passed 28/28 pgTAP assertions; Storage/Auth/
purge integration tests passed 38 checks with no failures. No hosted Supabase
project, website, administrator dashboard, or browser storage was changed.
See [the full report](./STAGE-1-LOCAL-STORAGE-AUTH-REPORT.md).

## Recommended environment

Use the Supabase CLI with its local Docker stack in a disposable copy of this
draft. This runs PostgreSQL, Auth, and Storage on this computer; it does not
need a Supabase login or a connection to the hosted project. It is the most
faithful option for testing RLS, `auth.jwt()`, and Storage together.

Current Windows test environment:

- Docker Desktop is running the isolated local Supabase stack.
- Portable Node.js 26.15.1 and Supabase CLI 3.8.0 are in this test copy.
- The database reports PostgreSQL 17.12.
- The private `support-request-photos` bucket and test policies remain local.
- The purge function server is stopped. Its ephemeral secret file was removed.

## Software used

Docker Desktop is required for the local stack and Node.js is required by the
Supabase CLI. Both were already installed/available for this approved local
test phase; no new software is needed to review the saved results. The portable
Node.js and CLI are confined to this test copy, not the public website.

## Isolation guard

The test copy's `supabase\config.toml` is pinned to
`project_id = "daja-stage1-test"` and `major_version = 17`. These values select
local containers; they do not identify or link to the hosted project. The
test runner independently requires loopback URLs and PostgreSQL 17 before it
continues. No `supabase link`, hosted SQL, `--remote`, or deploy command was
used. Keep this copy isolated from the website project.

## What was run

1. Confirmed the test-copy config pins project ID `daja-stage1-test` and
   PostgreSQL major version 17.
2. Started the local Supabase services and verified loopback endpoints and
   PostgreSQL 17.12. No hosted login/link or `--remote` command was used.
3. Ran the local pgTAP migration suite: 28/28 assertions passed.
4. Created the private test bucket and applied only its draft policies to the
   local database.
5. Ran `scripts\local-storage-auth-edge-tests.ps1` with synthetic Auth users,
   synthetic requests, and a generated 1×1 PNG. A temporary high-entropy
   function secret was stored in a temporary environment file, used only by
   the local function, then deleted without reading it.
6. Stopped the local function server and verified cleanup: zero synthetic
   requests, photo metadata, purge claims, Storage objects, or test users;
   retention unset; temporary diagnostic function absent.

The full check-by-check results and limitations are in
[STAGE-1-LOCAL-STORAGE-AUTH-REPORT.md](./STAGE-1-LOCAL-STORAGE-AUTH-REPORT.md).

## Optional rerun

The integration runner requires the local stack and private bucket/policies to
remain in place. Its purge checks also require the local function to be served
with a newly generated, high-entropy `PURGE_FUNCTION_SECRET` in a temporary
env file; the runner reads that file and verifies that missing/wrong secrets
are rejected. Keep the file path private, never print the secret, stop the
function after testing, and remove only the exact temporary file created for
that run. The runner itself guards the local project ID, loopback URLs, and
PostgreSQL major version before making test requests.

Do not run `supabase link`, any `--remote` command, or deploy a function.
Starting/stopping the local stack or destructive volume cleanup is separate
from rerunning the checks and should be explicitly approved first.

## Coverage in the draft pgTAP suite

- PostgreSQL objects and RLS-enabled state.
- Retention unset by default; request creation blocked until configured;
  invalid retention and later unsetting rejected.
- Synthetic request, message-consent, and five-photo-limit behavior.
- Anonymous read denial; non-admin and forged `user_metadata.role` have no
  access; server-assigned admin `app_metadata.role` can read.
- Authenticated administrators cannot call server-only purge RPCs.
- Only due, closed requests are claimed; child rows cascade on purge; early
  requests remain; released claims can be retried.

The local integration checks exercised Storage API authorization and the
manually invoked purge worker. They do not prove scheduler operation or any
customer-facing AI/intake/photo-upload flow.

## Rollback and test-data safety

- The pgTAP script's explicit transaction and final rollback discard its
  synthetic database rows.
- Test only in the disposable local stack. Do not connect this copy to the
  hosted project or reuse real customer names, phone numbers, addresses,
  messages, or images.
- Save test output before stopping the stack. Do not use database reset,
  volume deletion, hosted restore, or destructive cleanup as a shortcut.
- No migration, policy, bucket, or function is to be applied to the hosted
  project as part of this test setup.
