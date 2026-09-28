# Local Development

No install step. There is no `package.json`, no lockfile, and no dependencies. Clone and run.

## Requirements

| Tool | Needed for | Notes |
| --- | --- | --- |
| Node.js | Test suites only | Any modern LTS. Developed against v26. |
| Python 3 | Static file server, optional | Or any other static server |
| A browser | Viewing the site | Any current browser |

The site itself runs in a browser and needs none of these. Node is only for the tests, and Python is only a convenient server.

## Getting the code

```bash
git clone https://github.com/venkatram-77/nabha-learning.git
cd nabha-learning
```

## Running it

Because `index.html` redirects using both a `<meta>` refresh and `window.location.replace`, opening the file directly with `file://` will hit browser restrictions on cross-directory navigation and on `localStorage`. Serve it over HTTP instead.

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>. That redirect takes you to the public site. The student portal is at <http://localhost:8000/web/index.html>.

Any static server works. If you prefer Node:

```bash
npx serve .
```

To point a phone at the same server on your LAN, find the machine's address and use it in place of `localhost`.

## Trying the three roles

Sign in at `/web/index.html`.

**Student** — no password. Type a name or an ID:

| Try this | Result |
| --- | --- |
| `Aarav` | Demo student, Class 8, middle track |
| `Mehak` | Demo student, Class 7, middle track |
| `Simranjit` | Demo student, Class 4, primary track |
| `demo-aarav-sharma` | Same as Aarav, by exact ID |
| `aarav sharma` | Full name works too, and matching is case-insensitive |
| `a` | Rejected, under the 2-character minimum |
| `Nobody` | "No student record matches that name" |
| `na` | No match. No demo name starts with `na` |

The match picker only appears when a prefix is shared by more than one record, which the three demo students do not produce. Enrol two students whose names start with the same letters and the picker becomes reachable.

**Faculty** — switch to the "Faculty or admin" tab and enter `nabha-faculty-2026`.

**Administrator** — same tab, `nabha-admin-2026`. Lands on the same dashboard with an Administrator badge.

To watch the dashboard reflect real activity, sign in as a student in one browser profile, mark a lesson complete, then open the dashboard in another and reload. Progress lives per browser profile, so use two profiles or a private window.

To see a self-enrolled student, submit the enrollment form on the public site in the same browser profile. The new record appears in the lookup immediately, because both share `localStorage`.

## Tests

Two dependency-free Node scripts, both run from the repository root.

```bash
node test-logic.js   # 28 assertions
node test-dom.js     # 76 assertions
```

### `test-logic.js` — data rules

Loads the data files into a sandbox with a fake `localStorage` and checks:

* Roster integrity, that every student resolves subjects per track, that the demo ID is deterministic, and that the middle track total matches the lesson count.
* Lookup behaviour, including full-name match, generated-ID match, the 1-character rejection, and unknown names.
* Per-student isolation, that student A's save leaves student B untouched, and that packs and `updatedAt` persist.
* Enrollment additions, that a new enrollment appears, keeps its `NLH-` ID, and creates no duplicate demo rows.
* Legacy migration, including that it is idempotent.
* Passcodes, that faculty and admin work, no faculty shares the admin code, a bad code matches nothing, and every entry has a role.
* A cross-file guard, that `university_portal` uses the shared enrollment key and links to the student portal.

### `test-dom.js` — UI behaviour

No jsdom, no test framework. It hand-rolls a DOM shim and runs the **real** `app.js` inside a `vm` context, so the tests exercise the shipping file rather than a copy:

```js
vm.createContext(sandbox);
for (const f of ['data/lessons.js', 'data/staff.js', 'data/access-note.js', 'data/store.js', 'app.js']) {
  vm.runInContext(fs.readFileSync(path.join(web, f), 'utf8'), sandbox, { filename: f });
}
```

The shim provides element stubs, a `Map`-backed `localStorage`, and a `Blob` stand-in. `documentShim._ready()` fires the real `DOMContentLoaded` handler. The 76 assertions cover boot while signed out, role switching, student sign-in and unknown-name handling, the staff dashboard, the admin passcode, and sign-out.

When you add a feature, add a test here. Because the harness drives the real file, a test that fails points at a genuine defect rather than a stale fixture.

## Editing lessons

Add or change entries in `web/data/lessons.js`, keeping the shape documented in [Data and Storage](Data-and-Storage). Two consequences worth remembering:

1. **Never change an existing lesson `id`.** IDs are the keys in saved progress. Renaming one silently resets that lesson for every student who had it complete.
2. **Each section is a revision question.** The `heading` is the question and the `body` is the answer, and the section count drives the question total shown in the portal and on the downloadable sheet. Write headings that work as questions.

The revision sheets need no maintenance. They are generated from the lesson data on every view and download.

## Things that will bite you

* **Do not touch the global names.** `NLH_LESSONS`, `NLH_TRACKS`, `NLH_ROSTER`, `NLH_PROGRESS`, `NLH_STAFF`, `NLH_ACCESS_NOTE`, and `NLH_DEMO_STUDENTS` are read as `window` properties with no module system. A rename means updating every reference, and a typo fails silently by becoming `undefined`.
* **Script load order matters.** The four `data/` files must load before `app.js`. `web/index.html` gets this right; keep it that way.
* **Bump the query string when you edit a cached file.** See [Deployment](Deployment).
* **`store.js` is ES5 on purpose.** It is the most defensive file in the project. If you add a helper there, keep the `try/catch` wrappers.
* **Use `textContent`, not `innerHTML`, for user data.** Student names and enrollment fields are user-supplied. The lesson data in the downloadable pack is interpolated into an HTML string, so it goes through `escapeHtml()` (`web/app.js:369`).

## Working on the wiki

This wiki is a separate git repository:

```bash
git clone https://github.com/venkatram-77/nabha-learning.wiki.git nabha-learning-wiki
cd nabha-learning-wiki
```

Edit the markdown, then commit and push. `Home.md` is the landing page, and every filename with a hyphen becomes an underscore in the URL.
