# QxFlow website

A static, single-page site built for GitHub Pages. No build step.

## Put it online

1. Upload everything in this folder to the root of your `<name>.github.io` repository (keep the `assets/` folder and the `.nojekyll` file).
2. In the repository, open **Settings > Pages** and set the source to the `main` branch, root folder.
3. The site appears at `https://<name>.github.io/` a minute or two later.

## Demo requests

The three "Request a demo" buttons (top bar, under the headline, and in the blue band at the bottom) open a short form: work email, company name, phone (optional) and **Send request**. Visitors leave their details and see a thank-you; nothing opens their email app and the site never emails them. Each request arrives as an email at the address in `CONTACT_EMAIL`, with the visitor's address as reply-to, and you reply yourself.

`CONTACT_EMAIL` is set in the script at the bottom of `index.html`. It is written in parts there so robots that scan pages for addresses don't pick it up (this README is public too, so the address isn't repeated here).

Requests are delivered by [Web3Forms](https://web3forms.com), free up to 250 a month. Set it up once:

1. Go to https://web3forms.com, enter the `CONTACT_EMAIL` address and create the access key. The key arrives in that inbox.
2. Paste the key into `DEMO_FORM_KEY` in the same script.
3. Send yourself a test request from the live site.

Until the key is set, Send request can't deliver anything and shows the contact address instead.

`https://qxflow.ca/#request-demo` opens the form directly, for emails and posts. Any link with the attribute `data-mail` becomes a link to `CONTACT_EMAIL`.

## The interactive demo

The demo is still at `demo/`, so you can show it in a meeting or send the link afterwards. Nothing on the page links to it, and `robots.txt` asks search engines to leave it out. It is one self-contained file, `demo/index.html`, built from the `actuarial-runcheck-demo-engine` project. To update it, rebuild that project and replace this file.

## Add or change a case demo

1. Put the clip and its poster image in `assets/`, for example `case-sensitivity.mp4` and `case-sensitivity.jpg`.
2. Add one entry to the `CASES` list in the same script:

```js
{ n: '05', role: 'prep', roleName: 'Preparer', secs: 12,
  title: 'Short title of the case',
  text: 'One or two sentences on what the agent does.',
  src: 'assets/case-sensitivity.mp4', poster: 'assets/case-sensitivity.jpg' }
```

`role` sets the tag colour: `prep` (teal), `rev` (blue) or `appr` (amber).

Clip guidelines: 5 to 20 seconds, 1920x1080 (so it stays sharp in full screen), H.264 `.mp4`, no audio, about 5 MB or less. Clips play muted and advance to the next case when they end.

## Files

- `index.html`: the page, its styles and its script
- `assets/hero-reel.mp4` and `.jpg`: the 90-second narrated QxFlow Audit video under the headline, and its poster. It waits for a click, then plays with sound and the browser's controls.
- `assets/case-*.mp4` and `.jpg`: the four case clips and their posters
- `assets/favicon.svg`, `assets/og.jpg`: browser icon and link-preview image
- `demo/index.html`: the interactive demo, not linked from the page
- `robots.txt`: keeps `demo/` out of search results
- `.nojekyll`: tells GitHub Pages to serve the files as they are

Fonts load from Google Fonts (Inter, Inter Tight, JetBrains Mono, STIX Two Text).
