# TypeEasy

TypeEasy is a single-page touch typing practice app created by Rashid Zada. It teaches QWERTY typing across 10 daily lessons, starting with home-row drills and building up to full sentences with numbers and punctuation.

## Features

- 10-day typing course with progressive drills
- WPM, accuracy, progress, error, and repeat counters
- On-screen QWERTY keyboard with target key highlighting
- Automatic local progress saving in the browser
- Mobile-friendly layout for phones, tablets, and desktops
- No backend, database, or build step required

## Project Files

```text
.
|-- index.html
|-- README.md
`-- vercel.json
```

## Run Locally

Because this is a static HTML app, you can open `index.html` directly in a browser.

For local server testing, run:

```bash
python -m http.server 3000
```

Then open:

```text
http://localhost:3000
```

## Deploy on Vercel

1. Create a GitHub repository and upload these files.
2. Go to Vercel and choose **Add New Project**.
3. Import the GitHub repository.
4. Keep the framework preset as **Other**.
5. Leave build command empty.
6. Leave output directory empty or set it to `.`.
7. Click **Deploy**.

Vercel will serve `index.html` as the app entry page.

## Notes

- Progress is saved only on the current browser/device using `localStorage`.
- No user data is sent to a server.
- The WhatsApp button opens a direct contact link in a new tab.
