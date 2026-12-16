# EXAMIFY — starter source project

**Your Learning. Your Progress. Your Success.**

This ZIP is a working React/Vite application foundation with student and admin navigation, Supabase client integration, SQL schema/RLS policies, and Edge Function examples. It is **not yet a fully production-verified commercial platform**: configure a Supabase project, apply migrations, create the first admin securely, configure payment verification and scheduled jobs, and test every workflow before accepting real users or payments.

## 1. Run locally

1. Install Node.js 20 LTS or newer.
2. Extract this ZIP.
3. Run `npm install`.
4. Copy `.env.example` to `.env` and fill in your Supabase Project URL and anon key.
5. Run `npm run dev`.

## 2. Configure Supabase

1. Create a Supabase project.
2. Open SQL Editor and run `supabase/migrations/001_initial_schema.sql`.
3. Confirm RLS is enabled on all exposed tables.
4. In Authentication settings, enable the sign-in method you intend to use. The UI currently uses email/password as the secure Supabase Auth baseline; mobile-number login needs an OTP/phone-auth provider or a carefully designed server-side phone-to-auth mapping. Do not store plaintext passwords or build a client-side password lookup.
5. Create the first account, then promote it to admin using the documented one-time SQL procedure in `supabase/BOOTSTRAP_ADMIN.md` from the SQL Editor as project owner. Never expose service-role credentials.
6. Create a private Storage bucket named `learning-materials`; add policies before uploading paid content.

## 3. Deploy

- Push the project to GitHub.
- Import the repository into Netlify. Build command: `npm run build`; publish directory: `dist`.
- Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in Netlify environment variables.
- Redeploy after changing environment variables.

## 4. Included modules

- Public homepage and auth screens
- Student dashboard and profile overview
- Admin dashboard with management navigation
- Exams, Question Bank, Notes & PDF, Leaderboard
- Weekly result-card view scaffold
- Study Tracker with start/pause/resume/finish UI and persistence hooks
- Referral credits overview, revision, daily question, badges, friend challenges, study partner, ambassador and monthly awards sections
- Supabase SQL schema and starter RLS policies
- Edge Function example for server-side privileged operations

## 5. Important business rules encoded/planned

- Weekly leaderboard is ranked by valid completed exam count only; weekly period uses Asia/Dhaka. College/district are filters over the same rule.
- Referral rewards are 2 separate referral credits. Each credit is redeemed for one eligible paid exam participation OR one Question Bank submission.
- Creator marketplace split is 50/50; minimum withdrawal ৳150. Payment approval remains manual until a verified payment gateway is integrated.
- Exam creation packages: 10 Exam Credits ৳100/10, 15 Exam Credits ৳170/15; one credit per successfully published exam.
- Weekly report cards must be generated from verified records, not client-submitted totals.
- Study history is retained for the account lifetime; timer values must be server validated.
- Demo quizzes are the explicit free-content exception.

## 6. Before production

This starter does not claim that every feature is complete merely because a page exists. Implement and test the remaining workflows listed in `docs/IMPLEMENTATION_CHECKLIST.md`, configure scheduled weekly jobs, add payment provider verification, review legal/privacy requirements for minors, and run security tests. Never accept real payments until payment, entitlement, refund, audit and reconciliation workflows are tested.

## Consolidated guide and add-on migration
- Read `DEPLOY_GUIDE_BANGLA.md` for exactly where each folder/file should be uploaded or run.
- Read `docs/MASTER_FEATURE_SCOPE.md` for the full agreed EXAMIFY feature scope.
- After migration 001, run `supabase/migrations/002_ratings_subscriptions_ai.sql` for rating/review, subscription plan defaults and AI job tracking foundations.


## Final agreed configuration
See `FINAL_SETUP_BANGLA.md` and run migration `003_examify_manual_bkash_tournaments.sql` after migrations 001 and 002. Payment v1 is manual bKash + Admin verification. The code/schema is a development foundation, not a production-verified payment or AI system.
