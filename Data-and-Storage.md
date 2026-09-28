# Data and Storage

There is no database. Every piece of state in this project lives either in a committed JavaScript file or in the browser's `localStorage`. Understanding the split is the whole model.

## The two halves

| Where | What | Editable by |
| --- | --- | --- |
| `web/data/*.js` | Lessons, tracks, staff, demo students | Anyone with a clone |
| `localStorage` | Enrollments, progress, session | The visitor's own browser |

Content is read-only at runtime. State is written at runtime. That split is what lets the site work with no backend.

## Lesson data

`web/data/lessons.js` exports `window.NLH_LESSONS`, `window.NLH_TRACKS`, and `window.NLH_DEMO_STUDENTS`. Everything is a plain global assignment, loaded by a `<script>` tag before `app.js`.

### Track definitions

```js
window.NLH_TRACKS = {
  primary: { label: 'Primary', grades: 'Grades 1-5' },
  middle:  { label: 'Middle',  grades: 'Grades 6-8' },
  career:  { label: 'Career',  grades: 'Grades 9-12' }
};
```

Grades map to tracks in `NLH_ROSTER.trackFor()` (`web/data/store.js:69`): grades 1-5 to `primary`, 6-8 to `middle`, 9-12 to `career`.

### Lesson shape

```js
{
  id: 'pri-eng-01',                              // unique, stable, never reuse
  track: 'primary',                              // must be a key of NLH_TRACKS
  subject: 'English',                            // groups lessons in the UI
  title: 'Alphabet and Phonics Fun',
  duration: 12,                                  // minutes, shown in the portal
  level: 'Foundation',                           // free text label
  summary: 'Learn letter sounds and match them to everyday village words.',
  sections: [
    { heading: 'Sounds around us', body: 'Every letter carries a sound...' },
    { heading: 'Word building',    body: 'Start with a sound and add one more...' }
  ]
}
```

Rules the code depends on:

* `id` must be unique across the whole library. It is the key for completed-lesson tracking, so changing an existing ID silently resets that lesson's progress for every student.
* `track` must be a key of `NLH_TRACKS`, or the lesson will not appear in any student's grid.
* `subject` is free text but is used as a grouping key, so keep spelling consistent.
* `sections` must be a non-empty array. Section order is preserved everywhere.

Current spread: 18 lessons, 6 per track. English 5, Mathematics 6, Science 4, Digital Skills 2, Career Guidance 1.

### Sections double as revision questions

A section's `heading` becomes the question and its `body` becomes the answer. `trackPack()` (`web/app.js:377`) counts one question per section, and `buildPackDocument()` (`web/app.js:449`) renders them as `Q1. heading` / `body`.

This is why no separate question bank exists. Writing three good sections gets you three revision questions for free, and the sheet can never drift out of sync with the lesson. The current total is 39 questions: 13 primary, 14 middle, 12 career.

To change that count, change the number of sections. The heading text is the question, so write it as a question rather than as a section title.

### Demo students

`window.NLH_DEMO_STUDENTS` is a small always-present roster so the portal is never empty:

```js
{ name: 'Aarav Sharma',   grade: '8', village: 'Nabha Kalan', track: 'middle' },
{ name: 'Mehak Kaur',     grade: '7', village: 'Bhadson',     track: 'middle' },
{ name: 'Simranjit Singh',grade: '4', village: 'Sangowal',    track: 'primary' }
```

Demo students get the ID `demo-<slugified-name>`, hardcoded in `NLH_ROSTER.all()` (`web/data/store.js:25`), so it is deterministic across reloads and machines. They are merged after real enrollments and skipped if an enrollment already claims the same slug.

## Staff data

`web/data/staff.js` exports `window.NLH_STAFF`:

```js
{
  id: 'faculty-1',
  role: 'faculty',                 // 'faculty' or 'admin'
  label: 'Faculty',                // shown in the header chip
  name: 'Meharjit Kaur',
  subject: 'Mathematics and Science',
  passcode: 'nabha-faculty-2026'   // plaintext, on purpose
}
```

Matching is a plain `passcode` string comparison (`web/app.js:930`). Both faculty accounts deliberately share one code, which the test suite asserts. `role` is what the dashboard badges, and the test suite requires every entry to have one.

## `localStorage` keys

| Key | Written by | Shape |
| --- | --- | --- |
| `nabha-learning-hub-enrollments` | `university_portal/script.js:151` | Array of enrollment records |
| `nabha-learning-hub-progress-v2` | `NLH_PROGRESS.save()` | Object keyed by student ID |
| `nabha-learning-hub-session-v2` | `web/app.js:117` | `{ student, staff }`, either may be null |
| `nabha-learning-hub-portal` | legacy, read-only | Pre-v2 single-student progress |
| `nabha-learning-hub-packs` | legacy, read-only | Pre-v2 pack list |

### Enrollments

Written by the public site, read by the portal. Both sides share the literal key `nabha-learning-hub-enrollments`, and a test asserts they never drift apart.

```json
[{
  "id": "NLH-2026-4821",
  "fullName": "Aarav Sharma",
  "grade": "8",
  "village": "Nabha Kalan",
  "mobile": "9876543210",
  "guardian": "Gurjit Singh",
  "track": "middle",
  "device": "Shared tablet",
  "language": "Punjabi",
  "slot": "Evening",
  "submittedAt": "2026-09-27T14:02:11.412Z"
}]
```

Note the field name mismatch: the enrollment form writes `fullName`, and `NLH_ROSTER` maps that to `name` internally. If you add a field to the form, map it in `NLH_ROSTER.all()` too.

### Progress, keyed per student

`NLH_PROGRESS` (`web/data/store.js:77`) stores one record per student ID:

```json
{
  "demo-aarav-sharma": {
    "completed": ["pri-eng-01", "pri-eng-02"],
    "packs": ["primary"],
    "updatedAt": "2026-09-27T14:05:33.901Z"
  }
}
```

This is the mechanism behind per-student isolation. `forStudent(id)` returns a fresh copy, `save(id, record)` writes only that one key, and the session holds a single `student`. There is no path where one student writes into another's record, which is what the per-student isolation tests in `test-logic.js` pin down.

`updatedAt` is what powers the dashboard's "Last active" column through `relativeTime()` (`web/app.js:671`).

### Legacy migration

`NLH_PROGRESS.migrate()` (`web/data/store.js:108`) runs once at boot. If the v2 store is empty and the legacy single-student keys exist, it copies them into the v2 shape under the legacy student ID. It returns early if the v2 store already has any keys, so it is idempotent and will never clobber live data. Two tests cover both the migration and its idempotence.

The legacy keys are safe to delete once the migration has shipped.

## Reading and writing safely

Both `store.js` and `app.js` wrap storage access, and every call is guarded:

```js
function readJson(key, fallback) {
  try {
    const raw = window.localStorage.getItem(key);
    return raw ? JSON.parse(raw) : fallback;
  } catch (error) {
    return fallback;
  }
}
```

This matters for real deployments. In private browsing, in a `file://` context, or when a browser is out of quota, `localStorage` access throws. The portal degrades to working with no saved state rather than showing a blank page. If you add a storage call anywhere, route it through these helpers instead of touching `localStorage` directly.

## What is not stored

Deliberately, the site records no lesson text, no answers, and no session history. Progress is a set of completed lesson IDs. There is no way to reconstruct what a student read, only what they finished, which is a reasonable default for a shared village tablet.
