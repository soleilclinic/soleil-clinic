# Soleil AI Social — Professional Edition (Prototype)

A responsive front-end prototype for Soleil Clinic's social media command center.

## Included in this build
- Dashboard overview
- Content creation workflow with draft preview
- Approval queue (manual approval-first UX)
- Editorial calendar
- Social channel connection status placeholders
- Media library, analytics and workspace settings placeholders
- Responsive layout for desktop and mobile

## Run locally
Open `public/index.html` in a modern browser. No build step is required for this prototype.

## Important prototype boundary
This is a working UI prototype with local, in-browser demonstration interactions. It does **not** yet call OpenAI, store data in a backend, authenticate users, connect Instagram/Facebook/TikTok, or publish posts. Approval buttons demonstrate the intended workflow only. Do not treat demo status or metrics as live platform data.

## Production architecture
- Frontend: Next.js + TypeScript
- API: Next.js Route Handlers or a separate Node service
- Auth: Supabase Auth; roles: owner, editor, reviewer
- Database: PostgreSQL/Supabase
- Media: Supabase Storage or S3-compatible object storage
- AI: OpenAI API (server-side only); structured content generation with clinic-specific brand instructions
- Social: Meta Graph API for eligible Instagram professional accounts and Facebook Pages; TikTok Content Posting API
- Scheduling: background queue (e.g. Redis + BullMQ) with retries and idempotency keys
- Observability: audit log, delivery logs, error monitoring

## Core publishing state machine
`draft -> pending_approval -> approved -> scheduled -> publishing -> published`
Alternative terminal/review states: `rejected`, `failed`, `cancelled`.

The publish worker must refuse to publish unless the record is `approved`. Approval should capture reviewer ID, timestamp, content version and an audit event. Editing an approved post should invalidate the approval and return it to `pending_approval`.

## Suggested database tables
- `workspaces(id, name, timezone, created_at)`
- `members(id, workspace_id, user_id, role)`
- `social_accounts(id, workspace_id, platform, external_account_id, token_ref, status)`
- `content_items(id, workspace_id, type, topic, language, caption, media_path, status, scheduled_at, created_by, approved_by, approved_at, version)`
- `content_channels(id, content_item_id, social_account_id, platform_payload, publish_status, external_post_id)`
- `media_assets(id, workspace_id, storage_path, mime_type, metadata, consent_status)`
- `audit_events(id, workspace_id, actor_id, entity_type, entity_id, action, details, created_at)`

## Security and compliance gates before launch
1. Keep API keys and OAuth tokens server-side; encrypt token references/secrets.
2. Use least-privilege scopes and official platform OAuth flows.
3. Verify account eligibility, app review requirements and current platform publishing restrictions.
4. Enforce approval on the server, not only in the browser.
5. Add consent/authorization records for patient photos and videos; avoid patient-identifying health information in generated content.
6. Require human clinical review of all health claims, treatment outcomes and promotional claims.
7. Add rate limits, CSRF protection, secure sessions, audit logs and backup/retention policies.

## Environment variables (production; never commit secrets)
See `.env.example`.
