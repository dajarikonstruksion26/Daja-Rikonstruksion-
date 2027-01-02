# DAJA AI Assistant — Stage 1 policy review

**Local drafts only.** No SQL has been run and no hosted resources have been created.

- [ ] **Consent first:** disclose AI use before sending customer text to OpenAI. Require separate affirmative consent before AI processing and request storage; separate opt-ins for stored chat history and photo upload. If declined, do not send/store that content and offer human/WhatsApp contact.
- [ ] **Private photos:** create a private bucket only after separate approval; allow JPEG/PNG/WebP, 10 MiB per file, and at most 5 photos per request. Use randomized request-scoped paths and short-lived signed URLs. The SQL enforces the five-photo cap; the Edge upload function must enforce MIME/size and consent.
- [ ] **Administrator-only access:** use Supabase Auth and server-assigned `app_metadata.role = 'admin'`. No staff access or reuse of the current browser-side admin login initially.
- [ ] **RLS:** RLS on each support table; no anonymous table privileges; authenticated SELECT only for the server-assigned admin role; no direct browser writes. Edge Functions validate and perform writes using server-only credentials.
- [ ] **Retention:** no duration is selected in the draft. The singleton retention setting starts `NULL`, and the database rejects request storage until an approved value is configured. The proposed range is 1–3650 days; the actual value remains subject to business/legal review.
- [ ] **Deletion:** the local purge-function draft removes Storage objects before deleting due closed request rows. A scheduler, secrets, and operational monitoring still require separate implementation/approval.
- [ ] **Spam/abuse:** proposed 20 chat turns per visitor per 10 minutes and 5 submissions per visitor per hour. Use short-lived HMACs rather than storing raw IPs; apply server-side validation and a bot challenge when appropriate.
- [ ] **Separate existing admin:** do not change the website, current administrator login, or `localStorage` records. Keep the support dashboard isolated and Supabase-Auth protected.

## Files for review

- Database draft: `supabase/migrations/20270101224900_stage1_support_security.sql`
- Private Storage RLS draft: `supabase/policies/support-request-photos.sql`
- Deletion Edge Function draft: `supabase/functions/purge-expired-support-data/index.ts`
- Full static findings, rollback procedure, and synthetic-only test plan: `STAGE-1-SECURITY-PLAN.md`

The Storage policy file does not create a bucket. Create the bucket through the Supabase Storage dashboard/API only after separate approval; it must be private. The policy SQL changes access rules on the existing `storage.objects` table, so inspect its effective policies before applying it.

The Edge Function draft is not deployed or runtime-tested. Its service-role key and purge bearer secret must be set as server-side Function Secrets only. No OpenAI assistant function is included in this phase.
