# Hanir & Darshana — Engagement Invitation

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
│       └── og-image.png       # full card image used for link previews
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

This is a static site, so any static host works: GitHub Pages, Netlify, Vercel or Cloudflare Pages. Publish the folder as it is.

After deploying, change the `og:image` and `twitter:image` meta tags in `index.html` to the full URL, for example `https://your-domain/public/images/og-image.png`. WhatsApp and other apps only show the preview image when the URL is absolute.
