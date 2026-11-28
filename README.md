# Invisible Pressure

A one-page interactive piece about body image. Visitors scroll, a balloon fills with what they keep seeing, they let the air out, and they can leave an anonymous answer.

There is no database and no build step. The site is three files:

- `index.html`: the page, the text, and the 3D scene
- `CMM_logo.svg`: the City Memory Mosaic logo
- `three.module.min.js`: the three.js library (version 0.170), kept beside the page so nothing depends on a CDN

## 1. Set the email address

Open `index.html` and edit the `SETTINGS` block near the top:

```js
window.SETTINGS = {
  EMAIL: "your-email@example.com",   // responses are emailed here
  SUBJECT: "Invisible Pressure: new response",
  ARTIST: "Annie Fang",              // credited on the opening screen and in the footer
  ROLE: "Artist and researcher"
};
```

Responses are relayed by FormSubmit (formsubmit.co), a free form-to-email service. It needs no account, but it has to be activated once:

1. Publish the site (step 2).
2. Open the live page and send one test answer.
3. FormSubmit emails the address above with an activation link. Click it.
4. Send a second test answer and check that it arrives.

Until the address is changed from the placeholder, the Send button offers a "send it from your own email" link and nothing is relayed.

The address in `SETTINGS.EMAIL` is visible to anyone who views the page source. After activation, FormSubmit gives you a random string you can put in `EMAIL` in place of the address to hide it.

## 2. Publish on GitHub Pages

1. Create a new public repository on GitHub, for example `invisible-pressure`.
2. Upload `index.html`, `CMM_logo.svg` and `three.module.min.js` to the root of the repository.
3. Go to Settings > Pages. Under "Build and deployment", choose "Deploy from a branch", pick `main` and `/ (root)`, and save.
4. After about a minute the site is live at `https://YOUR-USERNAME.github.io/invisible-pressure/`.

## 3. Point the QR code at it

A printed QR code cannot be changed. Either print a new code for the new address, or add a link to the new page at the top of the Google Doc the current code opens.

## Editing the text

All wording is plain HTML inside the `<main>` element of `index.html`. Each `<section>` is one screen. The `KEYS` table in the script sets how full, red and shaky the balloon is on each screen.

## Testing on your own computer

Opening `index.html` by double-click shows the text but not the balloon, because browsers block the library when a page is opened from disk. To see everything, run a small local server in this folder and open the address it prints:

```
python3 -m http.server
```
