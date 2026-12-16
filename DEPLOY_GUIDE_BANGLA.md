# EXAMIFY — কোথায় কী Drop করবে (বাংলা গাইড)

## এক নজরে
- **GitHub:** পুরো `examify` project folder-এর সব ফাইল repository-তে upload করবে।
- **Supabase SQL Editor:** `supabase/migrations/001_initial_schema.sql` আগে, তারপর `002_ratings_subscriptions_ai.sql` run করবে।
- **Netlify:** GitHub repository connect করবে; Build command `npm run build`, Publish directory `dist`।
- **Netlify Environment variables:** `VITE_SUPABASE_URL` এবং `VITE_SUPABASE_ANON_KEY` যোগ করবে। একই values local development-এর জন্য `.env` ফাইলে থাকবে।

## ধাপে ধাপে
1. ZIP extract করে `examify` folder বের করো।
2. GitHub-এ নতুন private repository তৈরি করে ওই folder-এর সব content upload করো (folder-এর ভিতরের ফাইলগুলো repository root-এ থাকবে)।
3. Supabase-এ নতুন project তৈরি করো। Project Settings → API থেকে Project URL ও anon/publishable key নাও। `service_role` key কখনো frontend, GitHub বা Netlify-এর `VITE_` variable-এ দেবে না।
4. Supabase → SQL Editor → New query খুলে `001_initial_schema.sql`-এর সম্পূর্ণ content paste করে Run করো। সফল হলে `002_ratings_subscriptions_ai.sql` একইভাবে Run করো।
5. Supabase Authentication-এ Email/Password sign-in configure করো। Starter UI-তে email/password baseline আছে; mobile-number/password login-এর জন্য secure phone auth/OTP flow আলাদা করে configure করতে হবে।
6. `BOOTSTRAP_ADMIN.md` পড়ে প্রথম Admin account নিরাপদে promote করো। Admin role কখনো public registration form থেকে দেওয়া যাবে না।
7. Netlify → Add new site → Import from Git → GitHub repository select করো। Build command `npm run build`; Publish directory `dist`।
8. Netlify → Site configuration → Environment variables-এ `VITE_SUPABASE_URL` ও `VITE_SUPABASE_ANON_KEY` যোগ করে Deploy করো।
9. আগে test account দিয়ে registration, login, RLS, admin access, review moderation, membership activation এবং payment review পরীক্ষা করো।

## AI, Subscription ও Rating নিয়ে জরুরি কথা
- **Rating/Review:** Migration table ও RLS policy যোগ করে। Review average কেবল approved review থেকে গণনা হবে। Verified-use status trusted backend/admin-এর মাধ্যমে সেট করতে হবে; client নিজে verified করতে পারবে না।
- **Subscription:** Monthly/Quarterly/Half-Yearly/Yearly plan seed করা আছে। Price Admin সেট করবে। Payment approve ও membership activate করার কাজ server-side Edge Function-এ করতে হবে। Membership থাকলেও আলাদা paid item স্বয়ংক্রিয়ভাবে free হবে না।
- **AI Generator:** AI job table আছে। OpenAI API call অবশ্যই Supabase Edge Function/server-side-এ হবে; API key কখনো browser code-এ রাখবে না। File upload validation, size limit, malware scanning, prompt/output validation এবং Admin approval যোগ করতে হবে।
- **Payment:** এই starter manual payment review-এর foundation দেয়; এটি কোনো live payment gateway integration নয়। Real payment নেওয়ার আগে provider verification, webhook signature, duplicate transaction protection, refunds ও audit testing করতে হবে।

## বর্তমান package-এর সীমা
এটি source starter + database foundation + deployment guide। সব listed module-এর end-to-end production workflow এখনো সম্পূর্ণ implement ও security-tested নয়। ZIP deploy করলেই সব feature স্বয়ংক্রিয়ভাবে live হবে না। Production launch-এর আগে checklist অনুযায়ী বাকি backend, UI wiring, Edge Functions, storage policies, scheduled jobs এবং tests সম্পন্ন করতে হবে।
