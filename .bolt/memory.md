# Project memory

## Product intent & audience

- wacrm: self-hosted WhatsApp CRM. No public sign-up site — each team deploys its own copy; team members sign in to that instance.
- Core modules: inbox, contacts, pipelines/deals, automations, flows, broadcasts, templates, notifications, API keys, webhooks, AI config.
- Onboarding path: marketing landing page → `/signup` → `/dashboard`. Modules remain empty until a WhatsApp number is connected via Meta's WhatsApp Business API.
- Audience: small teams running their own server/instance with their own WhatsApp number.

## Brand personality & voice

- Self-sovereign, practical tone ("you run it yourself"); documentation assumes a non-expert deploying via guided steps.

## Visual design & UX direction

- Next.js app (framework per project). Public landing page at `/`, auth at `/signup`, post-login app at `/dashboard` with module-based navigation.
- Setup is guided step-by-step; app surfaces empty-state guidance when WhatsApp isn't connected yet.

## Decisions, constraints & rationale

- Database: Supabase. Full schema (70 migrations) applied — migrations 001–061 pre-applied; 062–070 applied and verified. Recent additions include contact phone-country filtering, referral-source tracking, access grants, automation dedup, message insert rules, WhatsApp config protections, dashboard overview function, private media storage, WhatsApp app-secret column.
- Auth: Supabase-based team sign-in (email/password via `/signup`).
- Secrets: WhatsApp access tokens (and AI keys) encrypted at rest with AES-256-CBC using `ENCRYPTION_KEY` (64-char hex). Reference that a key is configured in env; never store the value in memory. Key rotation makes existing ciphertext unreadable — treat as immutable.
- Required env to run: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` (plus service-role key and `ENCRYPTION_KEY` for WhatsApp features).
- Commands: `npm run dev` (Turbopack, :3000), `npm run build`, `npm start`, `npm run lint`.
- Production build could not be verified in this environment due to sandbox file-system errors ("Resource temporarily unavailable"); typecheck passes. Not a code issue — avoid redundant rebuild retries.
- Deployment target: Hostinger Managed Node.js Hosting (rebuilds on push to main); Docker/self-host docs exist in-repo (`docs/docker.md`).

## Open questions & assumptions

- WhatsApp number not yet connected via Meta for Developers — inbox/contacts/broadcasts stay empty until then (guide 3 of setup).
- Deployment to Hostinger not yet done; localhost-only until deployed.
- Assume user will provide Meta app credentials through the app's settings flow; do not request tokens in chat.