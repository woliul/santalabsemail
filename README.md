# SantaLabs Email Signature Generator

A single-page tool that builds the SantaLabs email signature. Fill in the form, check the live
preview in a Gmail-style compose window, then click **Generate** to save a ready-to-use
`signature.html`.

## Files

| File | What it is |
|---|---|
| `generator.html` | The app. One self-contained file: open it in a browser, nothing to install or build. |
| `signature.html` | The signature the generator produced last. Paste its content into your email signature. |
| `bg.svg` | The signature background (gradient, pattern, SANTALABS logo and tagline), all vector. |
| `figma/` | Design source: the Figma file, the logo (`santalabs-logo.svg`) and an earlier `bg.svg` variant. |

## Using the generator

1. Open `generator.html` in Chrome (or any modern browser).
2. Edit the fields: **Name**, **Designation**, **Email**, **LinkedIn**, **Phone**, **Website**.
   **Reset** clears them so the placeholders show.
3. The **Preview** updates as you type. The sign-off line uses your first name and skips a
   leading "Md", "Mohammad", "Mohammed", "Muhammad" or "Mr". The month in the greeting is the
   current month. These lines are only in the preview, never in the saved file.
4. Click **Generate**. In Chrome a save window opens: choose `signature.html` to replace it.
   Other browsers download the file to your Downloads folder.
5. Open `signature.html` in a browser, select the signature, copy it, and paste it into your
   email app's signature settings (for example Gmail: Settings > See all settings > Signature).

All fields are required. Email and LinkedIn are checked for a valid format, and LinkedIn must
start with `http://` or `https://`.

## How the signature is built

- **Layout:** an HTML table with inline styles only (email apps drop `<style>` blocks). The
  background is `bg.svg`, set both as the `background` attribute and as `background-image`.
- **Responsive:** text, padding and card height scale with the screen width, with the 600px
  design as the maximum (name 16px, designation 13px, contact lines 12.5px). The card is
  `width: 100%` up to 600px and keeps its shape, so the logo stays at the bottom right.
  Apps that do not understand the scaling keep the normal 600px sizes.
- **Links:** email is a `mailto:` link, phone a `tel:` link (digits and `+` only), website and
  LinkedIn open in a new tab. The website may be typed with or without `https://`.

## Background image address

`generator.html` has one setting near the top of its script, `BACKGROUND_URL`. It is used by
both the preview and the generated file:

```js
const BACKGROUND_URL = 'https://cdn.jsdelivr.net/gh/woliul/santalabsemail@main/bg.svg';
```

Emails load the image from this public address when they are opened, so it must keep working.

- **After editing `bg.svg`:** push it to GitHub. jsDelivr caches `@main` for up to about 12
  hours; refresh it with `https://purge.jsdelivr.net/gh/woliul/santalabsemail@main/bg.svg`.
- **Freeze a design:** `@main` always serves the latest file, so changing `bg.svg` also changes
  signatures that were already sent. To keep old emails unchanged, tag a release and use the
  tag instead of `main`, for example `.../santalabsemail@v1.0.0/bg.svg`, then update
  `BACKGROUND_URL`.
- **Do not use** `raw.githubusercontent.com` links with a `?token=` part. Those tokens are
  temporary and the image breaks when they expire.

## Version, header and footer

The version number is the `v1.0.0` tag in the header (search for `class="version"`). The footer
year updates automatically.

## Known limits

- The background image is an SVG. Gmail on the web and on phones showed it in testing, but
  Outlook and some other apps do not support SVG backgrounds. Always send yourself a test
  email before rolling a new signature out.
- In the small Gmail compose popup the background can be cropped on the left, because Gmail
  may ignore `background-size` there. It looks correct in full screen and on mobile.
- The scaling uses the screen width, so apps that do not support it show the fixed 600px design.

## Updating the design

1. Edit the design in `figma/Santalabs Email Signature.fig`.
2. Export the background as an SVG and replace `bg.svg` (keep it 600 x 150 so it fits the card).
3. Push to GitHub, refresh the jsDelivr cache (see above), then click **Generate** again.
