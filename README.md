# Facebook Profile Dashboard

A single-page dashboard: paste any Facebook profile, page or group link and open the full profile on Facebook, with search analytics.

**Live:** https://ta360.github.io/Facebook-Intelligence-Dashboard-/

## Features

- **Open a profile** from almost any link format: `facebook.com/username`, `profile.php?id=…`, `m.facebook.com`, `fb.com`, `/people/Name/ID`, `/pages/…`, groups, or a plain username
- **Quick links** to About, Photos, Friends, Videos, Reels, Check-ins, Reviews and Events
- **Page preview** for public Facebook Pages (Facebook's official Page Plugin)
- **Recent profiles** list with counts
- **Search analytics**
  - Pie chart by profile, profile type, or weekday vs weekend
  - Dotted graph of searches per date or per day of week, one coloured dot per search
  - Each profile gets its own colour; the profile you just searched is highlighted
  - Table view, and 7 / 14 / 30 days / all-time ranges
- **Search calendar** showing which profiles were searched on each date
- **Light / Dark / Auto** theme

## How data is stored

Everything stays in your own browser (`localStorage`). Nothing is sent to any server.

When the same page is opened as a Claude artifact on claude.ai, it also offers sign in / sign up with a Claude account, which saves each person's history privately to their account.

## Limits

Facebook does not allow other websites to embed personal profiles or read their posts, friends or details, so the dashboard opens the real profile on Facebook. What you see there depends on that person's privacy settings and whether you're logged in.

## Run locally

Open `index.html` in any modern browser. No build step or dependencies.
