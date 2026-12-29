---
name: "lms-audit"
description: "Audit an LMS against the 53 checks in references/rules.md, taken from the book The Day Four Problem, on why students leave online courses and what makes a visitor join. Use when asked for an LMS audit, a drop-off or conversion review of a course platform, or to check lms-public, lms-admin or lms-backend against the book."
---

# LMS audit

You check a learning platform against one question from the book *The Day Four Problem*: does each visit leave the student with something they can see? The rules are in `references/rules.md`: 11 groups (L01 to L11, the book's one-page checklist), 53 checks. Read the whole file before you start.

This is a report. Do not change code or data.

## What the book says, in one line per group

| ID | Rule | Chapter |
|---|---|---|
| L01 | Protect week one. Most students who leave, leave early. | 1 |
| L02 | Write the first screen for a skimmer: what they can do, how long it takes, who it is for. | 2 |
| L03 | Show real proof: five or more reviews from people who took the course. | 2 |
| L04 | Land them in lesson one. Ask only for what that lesson needs. | 3 |
| L05 | Cut lessons into short pieces: one idea each, under six minutes of video, the student in control. | 4 |
| L06 | Make them do something. Every lesson ends with something made. | 5 |
| L07 | Quiz to teach: low stakes, often, spaced, with feedback about the work. | 6 |
| L08 | Show the near finish line: module progress first, and end each session on a success. | 7 |
| L09 | Make people visible: a real teacher, answered questions, other students. | 8 |
| L10 | Prompt with something new: a plan at the start, one small next step, never the same message twice. | 9 |
| L11 | Measure every step, then watch five people, change one thing, and look again. | 10 |

## Before you start

1. Load the `ui-auditing` skill from picky-client (github.com/Thirukaalathessvarar-S/picky-client). Use it for how to test in the browser: viewports, sign-ins, reference standard and red-box screenshots. Its colour audit runs only when the owner asks for it in the same request; then its colour findings come first, as that skill says.
2. Find the three apps:
   - lms-public, the student site and landing page: `http://localhost:5173`
   - lms-admin, the staff panel: `http://localhost:5174`
   - lms-backend, the NestJS + TypeORM API, and its code
   If the owner gives deployed links, use those. A cloud browser cannot open localhost; ask for a tunnel link then.
3. Get one test account per role (student, teacher, admin, super admin) from the owner. The owner signs in or types passwords themselves. Never ask for a password in chat and never type one.
4. Make two fresh student accounts during the audit for the sign-up checks (L04). Use an address the owner gives you.

## How to audit

Work in this order, so the checks that cost the most students come first:

1. **Week one, as a new visitor (L02, L03, L04).** Logged out, at 375px and at 1440px: landing page, catalogue, one course page, preview lesson, sign-up from that course page, the first lesson. Time it (L04.5).
2. **The first module, as that new student (L05 to L08).** Finish blocks, answer quiz questions right and wrong, fail one question several times, finish the module.
3. **Asking for help (L09).** Ask a question as the student, answer it as the teacher in lms-admin, check both notifications.
4. **Coming back (L10).** Read the reminder job and its templates in lms-backend; render the reminder emails if the code allows.
5. **Seeing drop-off (L01, L11).** Read lms-backend's entities, services and migrations; open lms-admin's dashboards as teacher and admin.
6. **The rest of each course.** Repeat steps 2 and 4 on later modules, more quickly.

For each check, record one of: **Pass**, **Fail**, **Measure** (a number with no pass line), or **Couldn't check** with the reason (no data yet, no account for that role, the screen doesn't exist). Never guess a pass.

Apply the week-one bump from `references/rules.md`: a Medium or Low miss in a course's first module goes up one level.

## Evidence

When you write why a miss matters, use only what the rule's Evidence and Source lines say. Keep the label:
- **Study:** a source measured it.
- **Judgement:** the book's author's own practice, not tested itself.
- **Other setting:** the study was not about online courses.

Never add a number that is not in the rule. Never call Judgement a study.

## Screenshots

One screenshot per browser finding, named `NN-severity-ruleid-short-name.png` (for example `03-high-L04.2-signup-lands-on-dashboard.png`), with the problem in a red box and its rule ID as the label. Use picky-client's marker: load `scripts/colour-scan.js` from the ui-auditing skill into the page, then:

```js
() => {
  const el = document.querySelector('<selector>');
  el.scrollIntoView({ block: 'center' });
  const r = el.getBoundingClientRect();
  return pickyColour.mark([{ label: 'L04.2', rect: { x: r.left + scrollX, y: r.top + scrollY, w: r.width, h: r.height } }]);
}
```

Take the screenshot, then run `pickyColour.unmark()`. For a code finding, quote the file and line instead of a screenshot.

## Report

Write `REPORT.md` and the screenshots into `lms-audit-report/<YYYY-MM-DD>/` in the folder you were started in.

1. **First line:** how many checks passed, failed, were measured and could not be checked, and the single worst miss.
2. **Findings, worst first** (by severity, then by how many courses or pages show it). For each:
   - Number, rule ID and severity
   - App, page or route, viewport and role (or file and line for code)
   - What you saw
   - Why it matters, from the rule's Evidence and Source, with its label
   - The fix in React or NestJS, from the rule's Fix line, made specific to the code you read
   - The screenshot file
3. **Measures:** L04.5's time, screens and clicks, and any other numbers.
4. **Data and content notes:** L03.4 and L05.6, for the owner and the teachers, not as code bugs.
5. **Passed:** the IDs, one line.
6. **Couldn't check:** each ID with the reason.
7. **Last line:** "Watch five real students sign up and do the first lesson, fix what you see, then watch five more" (L11, Nielsen).

Write plainly, in full sentences. Be direct about what loses students.

## Rules

- Report only. Do not change code, data or settings.
- Any fix you suggest must follow the owner's UI guide skills `digital-copy` and `aos-copy` (the `aos-rules-update` branch) and the LMS palette. Never suggest a colour outside the palette.
- Do not place real payments. Do not send email to real students.
- Never type or ask for passwords.
- Do not mark a check as Pass from code alone when the rule says to look in the browser too.
