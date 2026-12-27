# Monument Apps

Public website for Monument Apps, LLC at [monumentapps.com](https://monumentapps.com).

The site is plain HTML and CSS with no framework, dependencies, or build step. GitHub Pages serves it directly from the root of the `main` branch.

## Local preview

```sh
python3 -m http.server 8000
```

Open <http://localhost:8000>.

## Deployment

Changes deploy automatically after they are pushed to `main`:

```sh
git push origin main
```

GitHub Pages is configured to publish from `main` and `/ (root)`. The root `CNAME` file assigns the custom domain `monumentapps.com`.

## Site structure

```text
index.html                   Home page and app listings
upto/index.html              UpTo product page
privacy/index.html           Privacy Policy
privacy/upto/index.html      UpTo Privacy Policy
privacy/scrollcycle/index.html  ScrollCycle Privacy Policy
scrollcycle/index.html       ScrollCycle product page
scrollcycle/support/index.html  ScrollCycle Support (App Store Support URL)
terms/index.html             Terms of Service
terms/scrollcycle/index.html ScrollCycle Terms of Service
guidelines/index.html        Community Guidelines
cookies/index.html           Cookie Policy
assets/styles.css            Shared site styles
assets/analytics.js          Analytics loader (skips legal pages)
assets/monument-apps-logo.png  Illustrated logo (not currently used on the site)
assets/favicon.svg           Favicon (favicon.png is the fallback)
assets/scrollcycle/          ScrollCycle icon and screenshots
assets/studiotrackr/         StudioTrackr screenshots
assets/upto/                 UpTo screenshots
```

### Product pages

`upto/index.html` is the app's public home page, and Google OAuth verification depends on
it. Google requires the app name on the OAuth consent screen to match the app name shown on
the **Application home page** URL registered for the project, so that field points at
`https://monumentapps.com/upto/` and the page leads with `UpTo` in its `<title>` and `<h1>`.
Renaming the app, moving this page, or burying the name breaks verification — change the
consent screen at the same time.

## Add or update an app

Each app has its own `<section>` inside `#apps` in `index.html`. Copy an existing one and update its name, tagline, description, links, and screenshot. Apps that are not available should use the `.soon` label in place of the App Store button.

Screenshots are plain captures of the app, with no captions or stickers. The `.phone` and `.window` classes add the frame; set `--w` to size a phone. After changing `assets/styles.css`, bump the `?v=` number on its link in every page so visitors don't get the cached copy.

## Legal content

Approved policies are stored directly in their respective HTML pages. Preserve the shared header, footer, and `.legal` layout when updating policy text.

## Domain configuration

The apex domain uses GitHub Pages A records, and `www` is a CNAME to `monumentapps.github.io`. Preserve all email-related DNS records when making domain changes. HTTPS is managed through the repository’s **Settings → Pages** screen.
