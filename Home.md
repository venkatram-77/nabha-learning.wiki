# Nabha Learning Hub

Digital learning platform for rural school students in Nabha, Punjab.

* **Live site:** https://venkatram-77.github.io/nabha-learning/
* **Repository:** https://github.com/venkatram-77/nabha-learning
* **This wiki:** https://github.com/venkatram-77/nabha-learning/wiki

## What it is

A learning platform for students in villages around Nabha, built around tablets, local mentors, and mobile-first lessons. Students get a lesson library for their grade, track their own progress, and can download a short revision sheet that works with no internet connection. Faculty and administrators get a class-wide progress dashboard.

Plain HTML, CSS, and JavaScript. No build step, no framework, no dependencies, no backend. Editing a file and pushing to `main` is the entire deploy workflow.

## The two entry points

| Section | Path | Who it is for |
| --- | --- | --- |
| Public site | `university_portal/` | Prospective students and guardians. Landing page plus a two-step enrollment form. |
| Student portal | `web/` | Enrolled students and staff. Sign in, lessons, progress, dashboards. |

`index.html` in the repository root redirects to the public site. The two sections cross-link to each other, so the whole site is browsable from either entry point.

## At a glance

| | |
| --- | --- |
| Tracks | Primary (Gr 1-5), Middle (Gr 6-8), Career (Gr 9-12) |
| Lessons | 18 total, 6 per track |
| Subjects | English, Mathematics, Science, Digital Skills, Career Guidance |
| Revision questions | 39, generated from the lesson data |
| Roles | Student, Faculty, Administrator |
| Persistence | Browser `localStorage` only |
| Tests | 104 assertions across two Node scripts |
| Demo students | Aarav Sharma, Mehak Kaur, Simranjit Singh |
| Demo passcodes | `nabha-faculty-2026`, `nabha-admin-2026` |

## Pages in this wiki

* **[Project Structure](Project-Structure)** — what every file does, and how the two sections fit together.
* **[Data and Storage](Data-and-Storage)** — the lesson data format, the roster, and the five `localStorage` keys.
* **[Roles and Access](Roles-and-Access)** — what each role can see, and why this is a demo rather than real security.
* **[Local Development](Local-Development)** — running the site locally and the two test suites.
* **[Deployment](Deployment)** — GitHub Pages, the cache-busting version bump, and things to watch out for.

## Demo passcodes

| Role | Name | Passcode |
| --- | --- | --- |
| Faculty | Meharjit Kaur | `nabha-faculty-2026` |
| Faculty | Gurpreet Singh | `nabha-faculty-2026` |
| Administrator | Principal | `nabha-admin-2026` |

These are committed in plaintext in `web/data/staff.js` on purpose, so reviewers and mentors can try the build. See [Roles and Access](Roles-and-Access) for what that means before this goes anywhere real.
