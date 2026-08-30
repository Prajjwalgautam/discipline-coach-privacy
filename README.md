# AI Discipline Coach — Privacy Policy

The published privacy policy for **AI Discipline Coach** for Android
(`com.prajjwalgautam.disciplinecoach`).

**Live page:** https://prajjwalgautam.github.io/discipline-coach-privacy/

This repository is public for one reason: Google Play requires the privacy
policy to be reachable at a URL that opens without a login. It contains the
policy and nothing else — the app's source is not here.

## Files

| File | Purpose |
|---|---|
| `index.html` | The policy itself. Self-contained: no build step, no external assets, no fonts or scripts loaded from anywhere |
| `.nojekyll` | Tells GitHub Pages to serve the file directly rather than running it through Jekyll, so the page cannot fail to build |

## Publishing

Settings → Pages → Source: **Deploy from a branch** → `main` / `/ (root)` → Save.
The URL above goes live about a minute later, and that is the URL to paste
into Play Console under *Policy → App content → Privacy policy*.

## If the app's data practices ever change

The policy states, as fact, that the app collects nothing and holds no
`INTERNET` permission. Both are true of the shipped build and both are
verifiable from the app's permission list.

**If an advertising or analytics SDK is ever added, sections 2, 4 and 7 stop
being accurate.** Update this page *before* that build reaches Play, not
after, and move the effective date at the top of `index.html` forward.
