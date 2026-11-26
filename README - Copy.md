# FitNexa — React + Supabase

A responsive React implementation of the FitNexa student fitness concept. Features: email sign-up/sign-in, daily challenge completion saved to Supabase, workout timer, points leaderboard, BMI calculation/history, and editable student profile.

## Connect Supabase
1. Create a Supabase project.
2. In Project Settings → API, copy the **Project URL** and **anon/public or publishable key**.
3. Copy `.env.example` to `.env` in the project root and paste the values:
   `VITE_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co`
   `VITE_SUPABASE_ANON_KEY=YOUR_PUBLIC_ANON_OR_PUBLISHABLE_KEY`
4. In Supabase → SQL Editor, run all of `supabase/schema.sql`.
5. In Authentication → URL Configuration, add your local development URL and later your deployed website URL to allowed redirect URLs.

**Security:** Never expose the Supabase `service_role` or secret key in frontend code. Use only the public anon/publishable key. Row-level security policies are included in the SQL.

## Run
Install Node.js 18+ then run in this folder:
```bash
npm install
npm run dev
```
Open the local URL Vite prints (usually http://localhost:5173).

Build for hosting:
```bash
npm run build
```
Set the same two `VITE_SUPABASE_*` environment variables in your hosting provider.

## Important notes
- The original Figma Make site is retained as the visual reference; this ZIP is a separate React implementation and does not automatically edit or publish to Figma.
- Daily progress, BMI records and profile are stored per authenticated user.
- The leaderboard points are calculated from saved completed tasks.
- The streak page currently shows today's completion pattern, not a verified multi-day consecutive streak. A production streak needs date-aware server-side logic and a chosen timezone.
- BMI is a screening estimate, not a diagnosis. For children and teens, interpretation needs age- and sex-specific charts; this app does not calculate those.
