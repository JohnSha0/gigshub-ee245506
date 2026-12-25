# Fledg (Local Gigs Hub)

Hyper-local marketplace for quick gigs in your town (tutoring, design, photography, events, errands), built with **TanStack Start, React 19, Tailwind CSS, and Supabase**.

## Free Hosting Setup
This repo is already configured for **Cloudflare Workers** (`wrangler.jsonc`) + **Supabase Free Tier**:

1. **Database & Email OTP (Supabase Free):**
   * Connect your Supabase project (`VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`).
   * Add your deployed domain under **Supabase → Authentication → URL Configuration → Redirect URLs**.
   * *(Recommended)* Under **Auth → SMTP Settings**, connect a free SMTP provider like **Resend** (100 emails/day) or **Brevo** (300 emails/day) so Email OTP isn't limited to Supabase's built-in ~2–4 emails/hour cap.
2. **App Hosting (Cloudflare Workers Free):**
   * In **Cloudflare Dashboard → Workers & Pages → Create → Import a Git repository**, select `JohnSha0/gigshub-ee245506`.
   * Build command: `npm run build`
   * Deploy command: `npx wrangler deploy`
   * Add environment variables: `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`, and `VITE_SITE_URL` (`https://<your-worker>.workers.dev`).
