# M-Pesa Wrapped

A Spotify-Wrapped-style recap of your M-Pesa spending. Drop in M-PESA statement PDFs (password-locked is fine) or CSV exports and it plays an animated story of your year: money out and in, your number one person, the shop you kept going back to, transaction fees, Fuliza, busiest hours, and a share card sized for WhatsApp Status.

Everything runs in the visitor's browser. Statements are never uploaded anywhere. The site is a single static `index.html` with no server and no build step.

## Put it live on GitHub Pages

1. Create a new **public** repository on your personal GitHub account, for example `mpesa-wrapped`.
2. Upload `index.html` (and this README) to the repository's `main` branch.
3. Go to **Settings → Pages**. Under "Build and deployment", set **Source** to "Deploy from a branch", choose `main` and `/ (root)`, then save.
4. After a minute the site is live at `https://<your-username>.github.io/mpesa-wrapped/`.

## Or: Netlify Drop (no account setup needed to try it)

Open https://app.netlify.com/drop and drag this folder onto the page. You get a live link straight away, and you can claim it with a free account to keep it.

## Notes

- PDF reading uses pdf.js 3.11.174, and fonts come from Google Fonts. Both load from public CDNs, so visitors need an internet connection.
- Category changes a visitor makes are saved in their own browser only.
- Unofficial tool, not made by or affiliated with Safaricom.
