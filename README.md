# QxFlow website

A static, single-page site built for GitHub Pages. No build step.

## Put it online

1. Upload everything in this folder to the root of your `<name>.github.io` repository (keep the `assets/` folder and the `.nojekyll` file).
2. In the repository, open **Settings > Pages** and set the source to the `main` branch, root folder.
3. The site appears at `https://<name>.github.io/` a minute or two later.

## The demo buttons

"Try the demo", "Try the free demo" and "Open the free demo" all open `demo/`, the interactive review workspace. It is one self-contained file, `demo/index.html`, built from the `actuarial-runcheck-demo-engine` project. To update it, rebuild that project and replace this file.

There is no contact link on the page yet. To add one, set `CONTACT_EMAIL` in the script at the bottom of `index.html` and give any link the attribute `data-mail`.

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
- `demo/index.html`: the interactive demo the buttons open
- `.nojekyll`: tells GitHub Pages to serve the files as they are

Fonts load from Google Fonts (Inter, Inter Tight, JetBrains Mono, STIX Two Text).
