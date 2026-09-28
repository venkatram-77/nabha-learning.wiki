# Roles and Access

The portal has three roles. What separates them is which view the session unlocks, not a permission table.

| Role | Signs in with | Sees |
| --- | --- | --- |
| Student | Name or enrollment ID, no password | Their own lessons, marks, and progress ring |
| Faculty | Passcode | Class dashboard: every student's progress, subject breakdown, last active |
| Administrator | Passcode | Same dashboard, across the whole campus |

## Student sign-in

There is no student password. The student types their name or enrollment ID into `#lookupInput` and `NLH_ROSTER.find()` (`web/data/store.js:58`) matches on either:

```js
student.name.toLowerCase().indexOf(needle) === 0 || student.id.toLowerCase() === needle
```

Name matching is **prefix** matching from the start of the name, not a substring search, and the query must be at least 2 characters. Both rules are asserted in `test-logic.js`, including the rejection of 1-character input.

A query returning several records renders a picker of match cards rather than guessing. A query returning none shows an error pointing at the public site's enrollment form. The lookup happens on form submit only, so no list of classmates is ever rendered into the page at rest.

`signInStudent()` (`web/app.js:215`) then loads that student's record into the closure state and derives everything on screen from it: `trackLessons()` filters the library to the student's track, `progress()` divides completed lessons by the track total, and the grid only ever iterates that filtered list. There is no code path that renders a lesson outside the signed-in student's track.

## Faculty and admin sign-in

`staffForm` compares the entered passcode against `window.NLH_STAFF` (`web/app.js:927`):

```js
const match = staffRoster.find((entry) => entry.passcode === entered);
```

A match signs in and shows `#staffView`; no match shows an error and stays put. The passcode field is cleared after a successful sign-in, and the form is fully hidden from students.

The dashboard is built by `renderStaff()` (`web/app.js:858`):

* A progress ring and "lessons completed by all students" counter across the filter.
* Five stat boxes: students enrolled, average per student, tracks finished, not started, study time logged.
* Class filter chips, each labelled with its student count.
* A subject completion grid.
* A table of student, class, village, progress bar, per-subject percentages, and last active.
* A toggle to hide students at 100%.
* The access note from `NLH_ACCESS_NOTE`.

Faculty and admin currently get the same dashboard. The distinction is the `label` and `role` shown in the header chip and dashboard badge. A test asserts the admin badge renders correctly.

## Role gating

`setRole()` (`web/app.js:147`) switches the sign-in panel and updates the blurb, so the form a visitor sees matches the tab they picked. The staff hint tells them where the passcodes live, which is intentional for a demo.

`showView()` (`web/app.js:139`) is the single gate. It toggles the three views and the header chip together, so the states cannot drift out of sync:

```js
signinView.hidden  = next !== 'signin';
portalView.hidden  = next !== 'student';
staffView.hidden   = next !== 'staff';
who.hidden         = next === 'signin';
signOut.hidden     = next === 'signin';
```

On boot, `web/app.js:954` picks exactly one of staff, student, or sign-in from the stored session. `test-dom.js` asserts that the student view stays hidden for faculty, and that signing out returns to the sign-in view with the staff view hidden.

## Sign-out

`signOutUser()` (`web/app.js:246`) clears the session, empties the in-memory `completed` and `packs` sets, and returns to the sign-in view. The progress record itself stays in `localStorage`; signing back in with the same ID restores it.

## This is a demo, not real security

Stated plainly, because it is the most important thing to know before this is used with real students:

* **Passcodes are committed in plaintext.** `web/data/staff.js` is a public file. Anyone can read the faculty and admin codes by viewing source or opening the raw file.
* **All data is client-side.** Every progress record lives in one browser's `localStorage`. Nothing syncs between devices, and clearing site data wipes it.
* **A student can read or edit any record.** Open developer tools and every student's progress is readable and writable. There is no server to validate a passcode against and no record of who actually looked.
* **Student isolation is a UI guarantee, not a security boundary.** One student's progress cannot be written over another's by the interface, which is what the tests verify. But the same browser holds every record, so this protects against accidental crossover, not against a determined student on the same tablet.

`web/data/access-note.js` renders this warning directly on the staff dashboard, so anyone demonstrating the build sees it.

### What real accounts would need

1. A server-side login endpoint. Passcodes must be hashed and verified server-side, never shipped to the client.
2. A shared database. Progress has to live off the device so a mentor and a teacher see the same numbers and a cleared browser does not lose a term of work.
3. Server-side authorization on every read, so scoping a query to one student happens in the query rather than in the browser.
4. An audit trail, which matters more than usual when a shared tablet is used by many students.

None of that exists yet, and none of it is hidden. The site is honest about being a demo.

## Adding a role

1. Add the account to `web/data/staff.js` with a `role` that matches what `renderStaff()` badges.
2. If the role needs a different dashboard, branch inside `renderStaff()` on `staff.role` and add a matching view in `web/index.html`.
3. Remember `showView()` is the only gate. A new view needs a line there.
4. Add a test to `test-dom.js` covering the gating, alongside the existing role tests.
