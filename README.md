# KHELBOOK PWA — Zero-Cost Launch Guide (₹0/month)

## Step 1: Host on GitHub Pages (Free)
1. Create a new public GitHub repository named `khelbook`.
2. Unzip `khelbook-pwa.zip` on your laptop and push all files to `main`.
3. In GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch (`main` / `root`) → Save**.
4. Your installable PWA goes live at `https://<your-username>.github.io/khelbook/`.

## Step 2: Connect Free Supabase Backend (₹0/month)
1. Create a free project at [supabase.com](https://supabase.com).
2. Open **SQL Editor** and run:
   - `supabase/01_schema_and_rls.sql`
   - `supabase/02_booking_engine.sql`
3. Go to **Project Settings → API** and copy your **Project URL** and **anon public key**.
4. Paste both into `config.js`, commit, and push. KHELBOOK automatically switches from **Demo Mode** to **Live Mode**!

## Step 3: Free Email OTP via Brevo SMTP (300 emails/day free)
1. Create a free account at [brevo.com](https://www.brevo.com) → **SMTP & API → SMTP**.
2. In Supabase: **Project Settings → Authentication → SMTP Settings → Enable Custom SMTP** and enter your Brevo SMTP host (`smtp-relay.brevo.com`, port `587`), login, and SMTP key.
3. Under **Authentication → URL Configuration**, add your GitHub Pages URL as the Site URL.
