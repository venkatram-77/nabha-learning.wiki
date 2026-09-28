# Deployment

The site is published by GitHub Pages from the `main` branch. There is no build step, so deployment is a push.

* **Live:** <https://venkatram-77.github.io/nabha-learning/>
* **Source:** <https://github.com/venkatram-77/nabha-learning>

## The whole workflow

```bash
git add .
git commit -m "Add a career track lesson on renewable energy"
git push origin main
```

GitHub Pages rebuilds and the change is live. There is nothing to compile, no artifact to upload, and no environment to configure. Because the whole site is static, the deploy is genuinely just the push.

## The cache-busting version bump

This is the one non-obvious step, and skipping it is the most common way a change fails to appear.

`web/index.html` loads its assets with a version query string:

```html
<link rel="stylesheet" href="styles.css?v=2" />
<script src="data/lessons.js?v=2"></script>
<script src="data/staff.js?v=1"></script>
<script src="data/access-note.js?v=1"></script>
<script src="data/store.js?v=1"></script>
<script src="app.js?v=3"></script>
```

`university_portal/index.html` does the same with `styles.css?v=5`.

Browsers cache these aggressively. If you edit `app.js` and push without bumping `?v=`, returning visitors keep running the old file and the change appears to do nothing. Bump the query string on every file you changed:

| You edited | Bump |
| --- | --- |
| `web/app.js` | `app.js?v=3` to `?v=4` |
| `web/styles.css` | `styles.css?v=2` to `?v=3` |
| `web/data/lessons.js` | `data/lessons.js?v=2` to `?v=3` |
| `web/data/store.js` | `data/store.js?v=1` to `?v=2` |
| `university_portal/script.js` | `script.js?v=5` to `?v=6` |
| `university_portal/styles.css` | `styles.css?v=5` to `?v=6` |
| `university_portal/index.html` | no bump needed, but browsers may serve a cached copy of the HTML itself |

During development the local server sends no-cache headers, so this only bites in production. If a change looks like it did not land, bump first and check second. As a last resort, hard-reload with `Ctrl+Shift+R` or an incognito window, which bypasses the cache and confirms which case you are in.

## Before you push

Run the tests. They are the only automated check in the project.

```bash
node test-logic.js
node test-dom.js
```

Both should report zero failures. A quick manual pass is also worth it, since neither suite is exhaustive:

1. Open the public site, submit the enrollment form, and confirm you get an `NLH-` ID.
2. Open the student portal, sign in with that new name, and confirm the record appears.
3. Mark a lesson complete, reload, and confirm the progress survived.
4. Sign in with the faculty passcode and confirm the new student shows on the dashboard with progress.
5. Open a lesson, download the Q&A sheet, and confirm it opens standalone.

## Previewing before pushing

Serve locally and check the change in a browser:

```bash
python -m http.server 8000
```

Local and production differ in one way that matters: the local server will not reproduce the browser caching described above. So if a change works locally but not on the site, suspect the version bump before suspecting the code.

## What GitHub Pages does and does not do

* Serves files straight from the repository. `.gitignore` still applies.
* `index.html` is served at the root, so the redirect works.
* No server-side execution. There are no API routes, no environment variables, and no secrets.
* HTTPS is automatic.

`python -m http.server` on a public port is not equivalent and should not be used to serve this site to anyone.

## Making it a real deployment

The current target is fine for a demo or a school pilot on a known set of devices. Before it carries real student data, the static constraint is the thing to change, and it is a server project rather than a config change. See the closing section of [Roles and Access](Roles-and-Access) for what would have to move server-side.

## Content warning

Some figures in `university_portal/index.html` are illustrative placeholders rather than measured results: 2,500+ students reached, 4.9 average rating, 12 live sessions. Review these before presenting the site to parents, officials, or a funder.

## Maintaining this wiki

The wiki is a separate repository cloned from `nabha-learning.wiki.git`. Content does not sync with the main repository in either direction, so update it when behaviour changes:

```bash
git clone https://github.com/venkatram-77/nabha-learning.wiki.git nabha-learning-wiki
```

Anything that changes the localStorage keys, the lesson format, the role model, or the test counts should be reflected in [Data and Storage](Data-and-Storage) and [Local Development](Local-Development) in the same sitting.
