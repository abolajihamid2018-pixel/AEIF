# AEIF website

Static one-page site for the Abolaji Entrepreneurship & Innovation Foundation.

## Deploy to Vercel (about 5 minutes)
1. Create a GitHub repository (e.g. `aeif-website`) and upload `index.html`, `vercel.json` and this README.
2. Go to vercel.com → sign in with GitHub → **Add New → Project** → import the repository → **Deploy**.
3. Your site is live at `https://<project-name>.vercel.app`. Add a custom domain under **Settings → Domains**.

No-GitHub option: install the Vercel CLI (`npm i -g vercel`), run `vercel` inside this folder.

## Receive applications
Open `index.html`, find the `CONFIG` block near the bottom, and either:
- **Option A (built-in form):** create a free form at formspree.io and paste its endpoint into `FORM_ENDPOINT`. Submissions arrive by email and in the Formspree dashboard (export to CSV/Sheets).
- **Option B (external form):** build the form in Tally or Google Forms and paste its link into `APPLY_URL`. All "Apply" buttons will open it.

Also update `CONTACT_EMAIL`, `INSTAGRAM` and `LINKEDIN`.
Without either option the form runs in demo mode (nothing is sent).
