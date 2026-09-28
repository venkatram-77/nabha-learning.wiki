# Project Structure

```
nabha-learning/
├── index.html                  Entry point. Redirects to the public site.
├── README.md
├── test-logic.js               Roster, lookup, isolation, migration, passcodes
├── test-dom.js                 Sign-in flows, role gating, dashboard rendering
├── university_portal/          Public site
│   ├── index.html              Landing page + enrollment modal markup
│   ├── script.js               Smooth scroll, form validation, enrollment save
│   └── styles.css
└── web/                        Student portal
    ├── index.html              Sign-in, student view, staff view, lesson modal
    ├── app.js                  All portal behaviour
    ├── styles.css
    └── data/
        ├── lessons.js          Lesson library + track definitions + demo students
        ├── staff.js            Faculty and admin accounts with passcodes
        ├── access-note.js      The warning shown on the staff dashboard
        └── store.js            Roster resolution and progress storage
```

## Root

`index.html` is a redirect, not a page. It sends visitors to `university_portal/index.html` three ways, so it works even with JavaScript disabled:

```html
<meta http-equiv="refresh" content="0; url=university_portal/index.html" />
<link rel="canonical" href="university_portal/index.html" />
<script>window.location.replace('university_portal/index.html');</script>
```

The inline script runs last. The `<meta>` refresh is the fallback for a visitor arriving with scripting blocked.

## `university_portal/` — the public site

A single static page. `script.js` handles two things:

1. **Smooth scroll** for every `[data-scroll-to]` button, wiring the nav and hero CTA to their sections.
2. **The enrollment form**, a `<dialog>` modal with two steps. Step one collects the student (name, class, village, mobile, guardian). Step two collects the learning setup (track, device, language, time slot) plus a required consent checkbox.

Validation runs per step, so an invalid step one blocks step two. A live error handler clears each field's message as soon as you type in it. Choosing a class pre-selects the matching track via `suggestTrack()`, though you can override it.

On submit, `applicationId()` generates an ID such as `NLH-2026-4821`, the record is pushed to `localStorage`, and the confirmation panel shows the ID, track, device, language, and slot as chips.

The public site also renders static marketing content: a hero, a stats band, programs, features, curriculum, and impact. Some numbers in those sections (2,500+ students reached, 4.9 average rating) are illustrative placeholders, not measured figures.

## `web/` — the student portal

`index.html` holds three views, plus the lesson modal:

| Element | View |
| --- | --- |
| `#signinView` | Role switch, student lookup, staff passcode |
| `#portalView` | Lessons, progress ring, stats, Q&A pack list |
| `#staffView` | Class dashboard |
| `#lessonModal` | `<dialog>` for a single lesson |

`app.js` runs entirely inside a single `DOMContentLoaded` handler. Everything is a closure function over module-level state, which keeps the file dependency-free while staying testable — the test harness loads the real file into a sandbox and drives it through the DOM shim.

### `app.js` layout

| Lines | Responsibility |
| --- | --- |
| 1-140 | Element lookups, state, session restore, view switching |
| 141-260 | Sign-in, sign-out, role switching, match list |
| 261-376 | Student view: overview, chips, filters, lesson grid |
| 377-590 | Q&A pack generation, view, and download |
| 591-670 | Lesson modal and progress toggling |
| 671-904 | Staff dashboard: reports, filters, stats, subject summary, table |
| 905-968 | Event wiring and boot |

## `web/data/` — the data layer

These four files are loaded before `app.js` and attach globals to `window`. There is no module system, so the load order in `index.html` matters.

| File | Global | Purpose |
| --- | --- | --- |
| `lessons.js` | `NLH_LESSONS`, `NLH_TRACKS`, `NLH_DEMO_STUDENTS` | Lesson content and track definitions |
| `staff.js` | `NLH_STAFF` | Faculty and admin accounts |
| `access-note.js` | `NLH_ACCESS_NOTE` | The client-side-security warning |
| `store.js` | `NLH_ROSTER`, `NLH_PROGRESS` | Roster resolution and progress storage |

`store.js` is deliberately written in ES5 style with `var` and function expressions, and it defensively re-wraps every `localStorage` read in `try/catch`. It is the most portable file in the project and is the one most worth reading first. See [Data and Storage](Data-and-Storage).

## Naming and style conventions

* Lowercase-with-dashes for file and directory names: `university_portal/`, `access-note.js`.
* `NLH_` prefix on every data global, so nothing collides with a browser global.
* Existing globals use `PascalCase` (`NLH_LESSONS`) while method-bearing objects also get matching accessors. Internals inside `app.js` use `camelCase` for functions and variables.
* `store.js` uses ES5. Everything newer uses `const`, `let`, arrow functions, template literals, and `Set`/`Map`.
* CSS uses BEM-ish flat naming: `.ring`, `.ring-value`, `.stat-row`, `.subject-card`, `.mini.is-full`. No CSS preprocessor, no utility framework.
* Comments are used sparingly. The code is meant to read plainly.
