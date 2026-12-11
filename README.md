# Chat Musicians

A simple public, nickname-only realtime group chat.

## What it does
- Anyone can join using a nickname. No email or password form.
- Supabase anonymous authentication is used behind the scenes.
- Everyone signed in anonymously can read and send messages.
- Messages older than one hour are deleted by a scheduled database job.
- Text-only, responsive layout for phones and desktop.

## 1. Configure Supabase
1. Open your Supabase project.
2. Go to Authentication > Sign In / Providers (or Sign-in methods).
3. Enable **Anonymous Sign-Ins**.
4. Open SQL Editor > New query.
5. Paste and run all contents of `supabase/schema.sql`.
6. If the SQL reports that `pg_cron` or `cron.schedule` is unavailable, do not upgrade. Tell us the exact error so we can choose a free alternative. The one-hour deletion is not fully automated until the scheduled job is successfully created.

## 2. Add the public key
Open `index.html` and replace:
`PASTE_YOUR_PUBLISHABLE_KEY_HERE`
with your Supabase **publishable** key. It is intended for browser use when RLS is enabled. Never put a `service_role` or secret key in this file.

## 3. Publish with GitHub Pages
1. Upload `index.html`, the `supabase` folder, and `.github` folder to the root of your `main` branch.
2. In GitHub, open Settings > Pages.
3. Under Build and deployment, choose **Deploy from a branch**.
4. Choose `main` and `/ (root)`, then Save.
5. Wait for the Pages deployment to finish.

Expected site URL:
https://drumwellapp.github.io/Chat-Musicians/

## Free-plan notes
Supabase Free currently includes quotas and projects can pause after a period of inactivity. This is a small testing project, not unlimited hosting. Monitor the Supabase Usage page. Do not upgrade or add a payment method unless you intentionally choose to.
