# Hanir & Darshana — Engagement Invitation

**Live:** https://hanir-darshana-engagement.vercel.app/

A one-page website for the engagement ceremony of **Hanir** and **Darshana**.
It is plain HTML, CSS and a little JavaScript, with no build step and no animation.

| | |
|---|---|
| **Event** | Engagement Ceremony (सगाई) |
| **Date** | Wednesday, 16 December 2026 |
| **Time** | 11:00 AM |
| **Venue** | 773/33 Shivam Nagar-4, Khote Nagar, Jalgaon |

## Layout

- **Desktop (wider than 900px):** the couple stands in a gold arch on the left and the invitation card is on the right. Everything fits on one screen.
- **Phone (900px or narrower):** the picture is at the top, under the ॥ श्री गणेशाय नमः ॥ badge, and the details are below it. Spacing adjusts to the screen height, so the whole invite fits without scrolling.

## Project structure

```
.
├── index.html                 # the whole page: markup, styles and the calendar script
├── public/
│   └── images/
│       ├── couple.png         # couple illustration (transparent PNG)
│       └── og-image.jpg       # 1200×630 link-preview image for WhatsApp, Facebook and X (~107 KB)
└── README.md
```

## Run locally

Open `index.html` in a browser. To serve it over HTTP instead, run:

```bash
npx serve .
# or
python -m http.server 8000
```

To see the phone layout on a computer, open DevTools (F12), turn on device mode (Ctrl+Shift+M) and pick a phone size.

## Features

- **Venue Map** opens Google Maps with a search for the venue address.
- **Add to Calendar** downloads `hanir-darshana-engagement.ics` (16 Dec 2026, 11:00 AM–1:00 PM IST). It works with Google Calendar, Apple Calendar and Outlook.
- The names appear in Hindi as **चि० हनिर** and **आयु० दर्शना**.
- Fonts come from Google Fonts: Cinzel, Cormorant Garamond, Great Vibes, Noto Serif Devanagari and Rozha One.

## Editing details

Everything is in `index.html`:

| To change | Look for |
|---|---|
| Names | `.couple-name` and `.couple-devanagari` |
| Date, time and venue text | the `.ceremony-box` section |
| Map link | the `href` on the **Venue Map** button |
| Calendar entry | `DTSTART`, `DTEND` and `LOCATION` in the `<script>` at the bottom. Times are in UTC: 11:00 AM IST is `053000Z`. |
| Colours | the CSS variables in `:root` |

## Deploying

The site is hosted on **Vercel** and redeploys automatically on every push to `master`.

Vercel project settings:
- **Application Preset:** `Other`
- **Root Directory:** `./`
- **Output Directory:** override it to `.`. Otherwise Vercel publishes only the `public/` folder and `index.html` returns 404.
- **Build Command:** none

Any other static host, such as GitHub Pages, Netlify or Cloudflare Pages, also works. Publish the folder as it is.

## Link preview (WhatsApp, Facebook, X)

The Open Graph and Twitter meta tags in `index.html` point to `public/images/og-image.jpg` by its full URL. WhatsApp needs a full `https://` URL, and works best with a 1200×630 image under 300 KB.

If the site moves to a new address, update `og:url`, `og:image`, `og:image:secure_url`, `twitter:url`, `twitter:image` and the `canonical` link.

WhatsApp keeps the first preview it fetches. To see a changed preview, share the link with something added to the end, such as `?v=2`. You can check what Facebook and WhatsApp fetch with the [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/).
