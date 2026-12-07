# By Saqib — Agency Website

A single-page static website for Saqib (Rai Saqib Mukhtar), a video editor who edits
long-form YouTube videos for business coaches, consultants and founders.

## Live site

- Test site (GitHub Pages): https://saqib37editor.github.io/agency-website/
- Production hosting: Vercel (free tier) — to be connected

## What's in this repo

- `index.html` — the whole website in one file (structure, styling and scripts,
  with the work-video thumbnails embedded). No build step, no framework.

## How it works

- **Work videos** — the four portfolio videos (Kamila Gornia, Dimitri, Josh Lyons,
  Lion Fludd) play in place on the page via YouTube embeds.
- **Booking form** — submits to a free Google Apps Script endpoint, which emails
  Saqib and logs the enquiry in a Google Sheet.
- **Book a call buttons** — open a Google Calendar appointment schedule
  (30-minute discovery calls, Mon–Fri 6–10pm PKT) with Google Meet.
- **Booked calls** — logged hourly into the same Google Sheet by the Apps Script.

## Updating the site

Edit `index.html` and commit. The live site updates on the next deploy
(GitHub Pages rebuilds on push; Vercel redeploys once connected).

## Links

- YouTube: https://www.youtube.com/@raisaqibmukhtar1181
- Instagram: https://www.instagram.com/by_saqib
- Email: raisaqibmukhtar36@gmail.com
