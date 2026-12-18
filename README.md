# G Nagaraja — Portfolio

A static one-page portfolio. No build step, no framework — plain HTML/CSS/JS, so it deploys as-is.

## Deploy to GitHub Pages

1. Create a new GitHub repo (e.g. `portfolio`).
2. Upload all files in this folder, keeping the `assets/` structure intact.
3. Go to **Settings → Pages** → set source to the `main` branch, root folder.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## Deploy to Vercel

1. Push this folder to a GitHub repo (same as above).
2. Go to [vercel.com](https://vercel.com), click **New Project**, import the repo.
3. Framework preset: **Other** (no build command needed). Deploy.
4. Vercel gives you a live URL immediately, and you can attach a custom domain later.

## The contact form — your own Apps Script, same pattern as Cognitec

The form is set up to use a Google Apps Script you deploy yourself — the exact same
technique used for the Cognitec campaign (Sheet logging + instant email), rather than a
third-party form service. The script is in `apps-script/Code.gs`.

### Setup (5 minutes, one time)

1. Create a new Google Sheet — this becomes your leads log. Name it something like
   "Portfolio Leads."
2. In the Sheet, go to **Extensions → Apps Script**. Delete the starter code and paste
   in everything from `apps-script/Code.gs`.
3. In the Apps Script editor, select **setupSheet** from the function dropdown (top
   toolbar) and click **Run**. The first time, Google will ask you to authorize the
   script — that's expected, since it's your own script running on your own Sheet.
   This creates the header row: Timestamp, Name, Phone, Email, Message.
4. Click **Deploy → New deployment**. For "Select type," choose **Web app**.
   - Execute as: **Me**
   - Who has access: **Anyone**
5. Click **Deploy**, then copy the Web app URL it gives you.
6. Open `script.js`, find this line near the top of the contact-form section:

   ```javascript
   const GAS_ENDPOINT = ""; // <-- paste your deployed Apps Script Web App URL here
   ```

   and paste your URL between the quotes.
7. Redeploy your site (push the updated `script.js` — GitHub Pages/Vercel picks it up
   automatically).

Test it yourself right after deploying: submit the form once, check that a row appears
in your Sheet and an email lands in your inbox.

**Until you complete this setup**, the form still works — it automatically falls back to
[FormSubmit](https://formsubmit.co) (email only, no Sheet log), so nothing is broken in
the meantime. FormSubmit needs one-time activation too: the first submission triggers a
confirmation email from FormSubmit asking you to click "activate."

## Why this works reliably

This version is fully self-contained: your photo, the Cognitec screenshot, the favicon,
and all fonts are embedded directly inside `index.html` / `styles.css` as data (not
separate files). That means there's no `assets/img` or `assets/fonts` folder that could
get left behind if a file gets uploaded individually, a zip only partially extracts, or
a hosting UI doesn't preserve subfolders — the two files (`index.html`, `styles.css`,
`script.js`) carry everything they need on their own — including your resume PDF, which is
also embedded as data rather than a separate file. There is nothing external left to go
missing on any host.

## Updating your resume

Your resume is embedded directly inside `index.html` (as data, like your photo and the
screenshots) — not a separate PDF file — so the "↓ Resume" button always works, no matter
how the site gets deployed or which folders a host does or doesn't preserve.

To swap in a newer resume later:
1. Send me the updated PDF and I'll re-embed it, or
2. Do it yourself: convert the PDF to base64 (e.g. `base64 -w0 yourfile.pdf`), then in
   `index.html` find the `<a ... class="nav-cta">↓ Resume</a>` line and replace the long
   `data:application/pdf;base64,...` string with your new one.

## Folder structure

```
index.html
styles.css
script.js
assets/
  fonts/     — Sora & Inter, self-hosted
  img/       — your photo, favicon, and the Cognitec case study screenshot
```

## Updating content later

All text lives directly in `index.html` — no CMS, no data file. Open it in any text editor,
search for the section you want to change (each is commented, e.g. `<!-- HERO -->`), and edit
the text between the tags.
