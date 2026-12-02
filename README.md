# QxFlow website

A static, single-page site built for GitHub Pages. No build step.

## Put it online

1. Upload everything in this folder to the root of your `<name>.github.io` repository (keep the `assets/` folder and the `.nojekyll` file).
2. In the repository, open **Settings > Pages** and set the source to the `main` branch, root folder.
3. The site appears at `https://<name>.github.io/` a minute or two later.

## Demo requests

The three "Request a demo" buttons (top bar, under the headline, and in the blue band at the bottom) open a short form: first and last name, work email, company name, phone (optional) and **Send request**. Visitors leave their details and see a thank-you; nothing opens their email app and the site never emails them. Each request arrives as an email at the address in `CONTACT_EMAIL`, with the visitor's address as reply-to, and you reply yourself.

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

1. Put the clip and its poster image in `assets/`, for example `case-08-sensitivity.mp4` and `case-08-sensitivity.jpg`.
2. Add one entry to the `CASES` list in the same script:

```js
{ n: '08', role: 'rev', roleName: 'Sensitivity', secs: 28,
  title: 'The scenario question the clip opens with',
  text: 'One or two sentences on what the agent does.',
  src: 'assets/case-08-sensitivity.mp4', poster: 'assets/case-08-sensitivity.jpg' }
```

`roleName` is the tag on the card and `role` sets its colour: `prep` (teal), `rev` (blue) or `appr` (amber). `secs` is the length shown on the card.

3. Add its French card text to `CASES_FR`, under the same number: `'08': { roleName: '…', title: '…', text: '…' }`. Without it, the French page shows that card in English.

Clip guidelines: 1920x1080 (so it stays sharp in full screen), H.264 `.mp4` with AAC audio, narration with burned-in captions, about 8 MB or less. The poster is a 1280x720 `.jpg`; the current ones are each clip's opening question card.

Clips start muted (browsers block sound until the visitor acts), so the captions carry the words. The sound button on the clip and under it turns sound on and restarts the clip; clicking the clip opens full screen with sound. Clips advance to the next case when they end, keeping the sound setting.

## English and French

The page is in English and Canadian French, one page with an **EN | FR** switch in the top bar (on phones it shows the other language's button only).

- Which language a visitor sees: the language in the address, if any (`https://qxflow.ca/?lang=fr`, `https://qxflow.ca/?lang=en`), else the language they last chose, else French if their browser is set to French, else English. Choosing a language puts it in the address, so a copied link opens in the same language.
- The French text is in two lists in the script at the bottom of `index.html`: `CASES_FR` for the case cards and `FR` for everything else. Every translated element in the page carries a `data-i18n` key (text) or `data-i18n-attr` (labels such as `aria-label` and `placeholder`), and `FR` holds the French for each key. **When you change an English text in the page, change its French twin in `FR` too.** A key without a French entry stays in English.
- To add a new translated text: give the element `data-i18n="some.key"` and add `'some.key': '…'` to `FR`.
- The videos are narrated and captioned in English only; the French page says so under the headline video and in the Cases intro.
- Demo requests from the French page arrive with "(French)" in the subject and `language: French` in the email, so you know to reply in French.
- French typography follows Quebec usage: a non-breaking space before a colon (`&nbsp;` in page text, `\u00a0` in labels and messages), none before `;` `?` `!`.

## Team

The **Team** link in the top bar jumps to the team section, three cards in `index.html` under `<section id="team">`. To change a person, edit their card: photo (or initials), name, credentials line, one line of experience and profile links. Photos are square 160×160 images in `assets/`, named `team-<name>.webp`.

## Files

- `index.html`: the page, its styles and its script, with the French text in the script
- `assets/hero-reel.mp4` and `.jpg`: the 90-second narrated QxFlow Audit video under the headline, and its poster. It waits for a click, then plays with sound and the browser's controls.
- `assets/case-*.mp4` and `.jpg`: the seven narrated QxFlow Audit case clips (28 s each) and their posters
- `assets/team-*.webp`: team photos on the Team cards
- `assets/favicon.svg`, `assets/og.jpg`: browser icon and link-preview image
- `demo/index.html`: the interactive demo, not linked from the page
- `robots.txt`: keeps `demo/` out of search results
- `.nojekyll`: tells GitHub Pages to serve the files as they are

Fonts load from Google Fonts (Inter, Inter Tight, JetBrains Mono, STIX Two Text).
