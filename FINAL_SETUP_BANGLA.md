# EXAMIFY — Final agreed setup (Bangladesh)

## Confirmed decisions
- All standard exams are paid; the explicitly configured Demo Quiz module is the only free exception if Admin publishes one.
- Exam credit packages: **10 exams = ৳100**, **15 exams = ৳170**.
- One credit is consumed only when a paid exam attempt is successfully completed/submitted.
- Students can register before purchase, but cannot start paid exams with a zero credit balance.
- Payment v1 is **manual bKash + Admin verification**. The bKash number is stored in `app_settings.payment_instructions` and should be editable only by Admin.
- AI exam request: Class, student-entered Subject, up to 10 source images, Easy/Medium/Hard, 30 MCQ, 30 minutes. Generated content must be reviewed before publishing.
- Tournament: Admin-defined title/class/subject/fee/capacity/start time/duration; default duration 60 minutes; top 10 gift winners are selected from verified results.
- Student phone number is Admin-only. Do not display it publicly or in leaderboard data.

## Migration order
Run these in Supabase → SQL Editor, in order:
1. `supabase/migrations/001_initial_schema.sql`
2. `supabase/migrations/002_ratings_subscriptions_ai.sql`
3. `supabase/migrations/003_examify_manual_bkash_tournaments.sql`

Run each file once. If migration 001 or 002 was already applied to the same project, do not blindly rerun it; run only the new migration 003 and resolve any reported duplicate/conflicting objects carefully.

## Environment variables
Set in Netlify → Site configuration → Environment variables:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

Never put a Supabase service-role key or OpenAI secret in a `VITE_` variable or browser code.

## Manual bKash workflow
1. Admin sets the correct bKash Personal number in `app_settings.payment_instructions`.
2. Student chooses a package/tournament, sends payment using the displayed instructions, then submits payer number and transaction ID.
3. The payment remains `pending`; the student sees "Awaiting Admin verification".
4. Admin checks the transaction in the bKash account independently and approves/rejects it.
5. Only a trusted server-side transaction should grant credits or confirm tournament registration. Approval must be idempotent (the same payment cannot grant credits twice).

This project schema stores the payment request and review fields. A secure approval Edge Function/RPC and full student payment form must still be implemented and tested before accepting money.

## First Admin
1. Register your own account through EXAMIFY.
2. Supabase → Authentication → Users → copy your account UUID.
3. Open `supabase/BOOTSTRAP_ADMIN.md`; use its one-time SQL in SQL Editor as project owner.
4. Never expose service-role credentials.

## Build and deploy
- Node.js 20+
- `npm install`
- `npm run build`
- Netlify build command: `npm run build`
- Publish directory: `dist`

## Not production-ready yet
The source project contains the app shell, Supabase schema foundation and several scaffold modules. The following still need implementation/integration and tests before a public paid launch:
- Secure manual-payment approval function that atomically grants credits and handles refunds/rejections.
- Student purchase submission UI, payment status history and Admin approve/reject actions.
- Server-side exam credit deduction on successful exam submission; server-timed exam attempt and scoring.
- Actual AI Edge Function: image upload, OCR/vision extraction, MCQ generation, validation, moderation, token/cost limits.
- Complete tournament create/edit, paid registration, timed attempt, verified ranking and prize workflow.
- Full Admin CRUD for every module, private Storage policies, notifications, backups and security review.
