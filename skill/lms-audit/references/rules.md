# LMS audit rules

These rules turn the book *The Day Four Problem* into checks an agent can run on the LMS. The 11 groups (L01 to L11) are the book's one-page checklist. Each group is split into finer checks only where a chapter supports it.

Nothing here is new research. Every number comes from a source in the book's sources table, and the link is given with the rule. Meera Iyer, the book's author, is fictional; where a rule is her own practice and not a tested finding, it says **Judgement**.

## How to read a rule

- **Check:** what to look at.
- **How:** where to look. `B` browser (lms-public on port 5173, lms-admin on port 5174), `C` code (lms-backend NestJS + TypeORM, lms-public and lms-admin React), `D` data (what is in the database or on the live pages), `T` teaching content written by teachers.
- **Pass / Fail:** what you must see. Measure rules have no pass line; they report a number.
- **Severity:** see the scale below.
- **Evidence:** `Study` = a finding the source measured. `Judgement` = Meera's own practice in the book, built on the research but not tested itself. `Study + judgement` = a study finding, applied to an LMS by her advice. `Other setting` = the study was not about online courses (shop checkouts, product reviews, a university), so the number is a guide, not a law.
- **Source:** the book chapter and the original page.
- **Fix:** the React or NestJS change. A fix is a suggestion in the report; the audit itself changes no code.

## Severity

This scale is a house judgement built on Chapter 1: most students who leave, leave in the first week, so misses there cost the most.

| Severity | Meaning |
|---|---|
| Critical | A new student cannot reach or finish the first lesson: sign-up fails, lesson one is blocked, the first exercise cannot be submitted. |
| High | Hurts the course page or week one, where the book says most students are lost. |
| Medium | Hurts later visits, or the platform cannot see where students leave. |
| Low | A polish or content note, or a small gain the research itself calls uncertain. |

**Week-one bump:** a Medium or Low miss found inside the first module of a course goes up one level. (Judgement, from Chapter 1 Part 2: "If you have one week to improve a course, spend it on week one.")

Rank findings by severity, then by how many courses or pages show the miss.

---

## L01 Protect week one

The book's base finding: only 3.13% of all edX learners completed in 2017-18 ([Reich and Ruipérez-Valiente via Inside Higher Ed](https://insidehighered.com/digital-learning/article/2019/01/16/study-offers-data-show-moocs-didnt-achieve-their-goals)), and about half of dropouts in 42 Coursera courses left after about a tenth of the videos ([World Economic Forum on Glance](https://www.weforum.org/stories/education-and-skills/give-easily/)). So the agent tests the first module of every course first and hardest, and applies the week-one bump.

**L01.1 First and second visit are recorded**
- Check: the backend stores each student's first visit after sign-up and their second visit, so the gap between them can be charted.
- How: C. Look for timestamps on the user or enrolment entity, or for visit events in the events table (L11.1).
- Pass: both moments can be read from the database for every student.
- Fail: only sign-up time or last login is stored.
- Severity: Medium.
- Evidence: Judgement (Ch1, "For your React and NestJS build").
- Source: Ch1 · [World Economic Forum on Glance](https://www.weforum.org/stories/education-and-skills/give-easily/)
- Fix: NestJS: add `firstVisitAt` and `secondVisitAt` (`timestamptz`, nullable) to the `Enrollment` entity and set them in the service that serves the course player, only when they are null.

**L01.2 Watching counts as progress**
- Check: a student who watches lessons but skips quizzes still sees their progress move.
- How: B as a student: finish a video block without opening the quiz, then look at the course and dashboard progress. C: read how progress is computed.
- Pass: progress counts watched and read blocks, not only tests.
- Fail: progress moves only when a quiz or assignment is submitted.
- Severity: Medium.
- Evidence: Study + judgement. Kizilcec, Piech and Schneider found an "auditing" group who watch but rarely take tests, and recommend treating auditing as legitimate.
- Source: Ch1 Part 3 · [Kizilcec, Piech and Schneider, "Deconstructing Disengagement"](https://web.stanford.edu/~cpiech/bio/papers/deconstructingDisengagement.pdf)
- Fix: NestJS: count completed blocks of every type in the progress query. React: show watch progress on the dashboard card.

**L01.3 No test reminders to students who never took a test**
- Check: quiz and exam reminders go only to students who have started taking tests.
- How: C. Read the notification or reminder service and its query.
- Pass: the query filters on at least one quiz attempt by the student in that course.
- Fail: every enrolled student gets test reminders.
- Severity: Low.
- Evidence: Study + judgement. The same paper suggests not nagging auditors with test reminders.
- Source: Ch1 Part 3 · [Kizilcec, Piech and Schneider](https://web.stanford.edu/~cpiech/bio/papers/deconstructingDisengagement.pdf)
- Fix: NestJS: add an `EXISTS` sub-query on quiz attempts to the reminder job's query.

---

## L02 Write the first screen for a skimmer

Visitors have time to read at most 28% of a page's words, and Nielsen thinks about 20% is more likely ([Nielsen, "How Little Do Users Read?"](https://nngroup.com/articles/how-little-do-users-read/)).

**L02.1 The course page's first screen answers three questions**
- Check: on each public course page, the first screen says what the student will be able to do, how long it takes, and who it is for.
- How: B at 1440px and at 375px, logged out. Look only at what shows before any scrolling.
- Pass: all three are visible above the fold, above the long description, as a headline, the line under it or bold words.
- Fail: any of the three is missing above the fold, or a mission paragraph or the long description comes first.
- Severity: High.
- Evidence: Study (how little people read) + Judgement (the three questions are Meera's own rule, "my own and not a study").
- Source: Ch2 Part 1 · [Nielsen](https://nngroup.com/articles/how-little-do-users-read/)
- Fix: React: in the course page component, render outcome, length and audience in the hero, and move the description below. NestJS: add `outcome`, `durationText` and `audience` columns to `Course` if they are missing, required before a course can be sent for review.

**L02.2 The page shows the end and the first step**
- Check: the course page shows what a finished student made (a real project, portfolio piece or the certificate) and what the first lesson asks the student to do.
- How: B, logged out.
- Pass: both are on the page.
- Fail: either is missing.
- Severity: Medium.
- Evidence: Judgement, built on the edX finding that paying learners, who arrived with a reason, completed 46% of the time against 3.13% for everyone.
- Source: Ch2 Part 3 · [Inside Higher Ed](https://insidehighered.com/digital-learning/article/2019/01/16/study-offers-data-show-moocs-didnt-achieve-their-goals)
- Fix: React: a "What you'll make" block with a real student project or the certificate, and a "Your first lesson" line. NestJS: return the first lesson's title and its first task with the public course.

**L02.3 A preview lesson opens without sign-up**
- Check: a logged-out visitor can open one preview lesson from the course page.
- How: B, logged out: click the preview. C: the public course routes serve a lesson marked as preview.
- Pass: the lesson plays or shows without a sign-in wall.
- Fail: no preview, a sign-in wall, or an error page.
- Severity: Medium.
- Evidence: Judgement (Ch2 build advice).
- Source: Ch2 "For your React and NestJS build"
- Fix: NestJS: an `isPreview` boolean on `Lesson`, and a public `GET /courses/:slug/preview` route with no auth guard that returns only preview lessons. React: a "Watch a free lesson" button in the hero.

**L02.4 Course cards are easy to compare**
- Check: every course card in the catalogue shows the same facts in the same place.
- How: B on the catalogue at 1440px and 375px.
- Pass: each card shows the same set of facts (for example outcome or title, length, level, rating with count) in the same order.
- Fail: cards show different facts or the same fact in different places.
- Do not fail a catalogue for having many courses: a meta-analysis of 50 experiments with 5,036 people found the overall effect of more options "virtually zero".
- Severity: Medium.
- Evidence: Study (no reliable choice overload) + Judgement (same facts, same place).
- Source: Ch2 Part 4 · [EurekAlert on Scheibehenne, Greifeneder and Todd](https://www.eurekalert.org/news-releases/795845)
- Fix: React: one `CourseCard` component with fixed slots; a missing fact shows a placeholder line, not a shifted layout.

---

## L03 Show real proof

The Spiegel Research Center found a product with five reviews was 270% more likely to be bought than one with none, with less gain after about five; purchase likelihood peaked at 4.0 to 4.7 stars and fell near 5.0; a verified-buyer badge raised it by 15% ([Spiegel Research Center](https://spiegel.medill.northwestern.edu/How-Online-Reviews-Influence-Sales)). This was online shopping, not courses (Other setting).

**L03.1 The review count sits next to the rating**
- Check: wherever an average rating shows (course page, course card, teacher page), the number of reviews shows beside it.
- How: B.
- Pass: "4.6 (40 reviews)" or similar, everywhere.
- Fail: an average with no count anywhere.
- Severity: Medium.
- Evidence: Study + judgement. Other setting.
- Source: Ch2 Part 2 and build advice · [Spiegel](https://spiegel.medill.northwestern.edu/How-Online-Reviews-Influence-Sales)
- Fix: NestJS: return `ratingCount` with `ratingAverage`. React: render both in one `Rating` component.

**L03.2 Reviews from students who took the course are marked**
- Check: reviews carry a `verified` flag that only the backend sets, and only when the reviewer is enrolled and has finished at least some lessons. The page shows a small "took this course" label on those reviews.
- How: C: the review entity and the service that creates reviews. B: look for the label.
- Pass: the flag exists, the client cannot set it, and the label shows.
- Fail: no flag, the flag comes from the request body, or no label.
- Severity: Medium.
- Evidence: Study + judgement. Other setting.
- Source: Ch2 Part 2 and build advice · [Spiegel](https://spiegel.medill.northwestern.edu/How-Online-Reviews-Influence-Sales)
- Fix: NestJS: `@Column({ default: false }) verified: boolean` on `Review`, set in `ReviewsService.create()` from the enrolment and progress, and left out of `CreateReviewDto` so the `ValidationPipe` with `whitelist: true` drops it. React: a "Took this course" badge in mustard (mustard is for badges in the LMS palette).

**L03.3 Reviews are not curated to look perfect**
- Check: the reviews and testimonials on the landing page and course pages are real reviews, not a hand-picked set of five-star quotes with first names only.
- How: B on the landing page and course pages. C or D: where testimonials come from (a hard-coded array, a seed file, or the reviews table).
- Pass: reviews come from the reviews table and include ratings below 5.
- Fail: only 5.0 ratings shown, a filter that hides lower ratings, or hard-coded testimonials with no link to a real review.
- Severity: Medium.
- Evidence: Study. Other setting.
- Source: Ch2 Part 2 · [Spiegel](https://spiegel.medill.northwestern.edu/How-Online-Reviews-Influence-Sales)
- Fix: NestJS: a public `GET /reviews/featured` that picks recent verified reviews without a rating filter. React: render testimonials from it.

**L03.4 Courses with fewer than five reviews (data)**
- Check: count the visible reviews on every public course.
- How: D.
- Pass: five or more visible reviews from students who took the course.
- Fail: under five. Report this as a data finding for the owner, not a code bug.
- Severity: Low.
- Evidence: Study. Other setting.
- Source: Ch2 Part 2, checklist · [Spiegel](https://spiegel.medill.northwestern.edu/How-Online-Reviews-Influence-Sales)
- Fix: none in code; list the courses so the owner can ask finished students for reviews.

---

## L04 Land them in lesson one

Across 50 studies the average documented cart abandonment rate is about 70%; 18% of US shoppers who left said the site wanted them to create an account, 17% said the checkout was too long or complicated ([Baymard, cart abandonment](https://baymard.com/blog/cart-abandonment-rate)). The average checkout had 11.3 form fields in 2024 and Baymard says about 8 is enough ([Baymard, checkout form fields](https://baymard.com/blog/checkout-flow-average-form-fields)). These are shop checkouts (Other setting). Fogg: a behaviour happens when motivation, ability and a prompt meet at the same moment ([Fogg Behavior Model](https://behaviordesign.stanford.edu/resources/fogg-behavior-model)).

**L04.1 Sign-up asks only for what lesson one needs**
- Check: count the sign-up form's fields and mark which are required.
- How: B at 1440px and 375px. C: `CreateUserDto` (or the sign-up DTO) and its class-validator decorators.
- Pass: the only required fields are what lesson one needs (name, email, password). Anything else is optional and asked later on the profile screen.
- Fail: age, country, phone, bio, "how did you hear about us" or similar are required at sign-up.
- Report the field count either way.
- Severity: High.
- Evidence: Study (Other setting) + Judgement (Ch3 Part 2 and Part 4).
- Source: Ch3 · [Baymard, checkout form fields](https://baymard.com/blog/checkout-flow-average-form-fields)
- Fix: NestJS: mark extra fields `@IsOptional()` in the DTO and nullable in the entity. React: remove them from the sign-up form and ask on the profile screen.

**L04.2 A new student lands in the first lesson of the course they joined**
- Check: start from a course page as a logged-out visitor, click Join or Enroll, sign up, and see where you land.
- How: B. C: the sign-up flow passes the course, and the backend enrols in the same request.
- Pass: you land in lesson one of that course, already enrolled.
- Fail: you land on the dashboard, the home page, or the course page again with a second Enroll button to press.
- Severity: High.
- Evidence: Judgement ("my practice built on that research, not a tested law").
- Source: Ch3 Part 4 and build advice · [Fogg](https://behaviordesign.stanford.edu/resources/fogg-behavior-model)
- Fix: React: carry `?course=<slug>` through the sign-up route and `navigate()` to `/learn/<slug>/<firstLessonId>` on success. NestJS: accept an optional `courseSlug` in the sign-up DTO and create the `Enrollment` in the same transaction.

**L04.3 Email verification does not block lesson one**
- Check: sign up and do not verify the email. Try to start lesson one.
- How: B. C: which guards check `emailVerified`.
- Pass: lesson one works; only things that truly need it (such as a certificate) are blocked.
- Fail: lessons or enrolment are blocked until the email is verified.
- Severity: High. Critical if the student cannot reach any lesson at all.
- Evidence: Judgement (Ch3 build advice).
- Source: Ch3 "For your React and NestJS build"
- Fix: NestJS: move the email-verified guard off the lesson and enrolment routes and onto certificate routes only. React: a small "verify your email" banner instead of a block.

**L04.4 No tour before the first lesson**
- Check: what stands between sign-up and the first lesson: welcome videos, tours, stacks of pop-up tips.
- How: B.
- Pass: no tour first; a tip appears at the moment it is needed.
- Fail: a welcome video, a tour, or several tips before the first lesson.
- Severity: Medium.
- Evidence: Judgement.
- Source: Ch3 Part 4
- Fix: React: show each tip once, next to the control it explains, the first time the student reaches it; store seen tips per user.

**L04.5 Time from Join to the first answered question (measure)**
- Check: time the journey from clicking Join to answering the first question or finishing the first task, and count the screens and clicks.
- How: B, with a stopwatch, at 375px.
- Pass / Fail: none. The book gives no tested number. Report the time, screens and clicks. Meera's own paper redesign reached under three minutes; quote it only as her example.
- Severity: Low (report only).
- Evidence: Judgement.
- Source: Ch3 Part 4

---

## L05 Cut lessons into short pieces

Working memory holds about 3 to 5 meaningful chunks in young adults ([Cowan](https://pmc.ncbi.nlm.nih.gov/articles/PMC2864034)). Across 6.9 million edX video sessions, median engagement was at most six minutes whatever the video's length ([Guo, Kim and Rubin](https://up.csail.mit.edu/other-pubs/las2014-pguo-engagement.pdf)).

**L05.1 Lessons are made of small ordered blocks**
- Check: a lesson is a list of blocks (video, text, quiz, task), not one long video.
- How: C: a block entity with `order` and `type` columns, or equal. B: the lesson outline shows its steps.
- Pass: lessons are built from blocks and the student moves through them.
- Fail: one video or one page per lesson.
- Severity: High.
- Evidence: Study. Mayer's segmenting principle held in 7 of 7 tests (median effect size 0.67).
- Source: Ch4 Part 3 and build advice · [Mayer](https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf), [Ohio State, segmenting](https://u.osu.edu/multimedialearning/multimedia-learning-principles/6-the-segmenting-principle)
- Fix: TypeORM: a `LessonBlock` entity (`lesson`, `order`, `type` enum, `durationSeconds`, content columns) with `@ManyToOne(() => Lesson)`. React: the lesson player renders blocks in order with a Next button.

**L05.2 Each video is under six minutes**
- Check: the length of every video block.
- How: D or C (stored duration), else B (the player's time).
- Pass: under 6:00.
- Fail: 6:00 or longer. List each one with its course, lesson and length.
- Severity: Medium (High in the first module, by the week-one bump).
- Evidence: Study. Guo, Kim and Rubin recommend segments under six minutes.
- Source: Ch4 Part 2 · [Guo, Kim and Rubin](https://up.csail.mit.edu/other-pubs/las2014-pguo-engagement.pdf)
- Fix: NestJS: return each block's `durationSeconds`; in lms-admin, warn the teacher on upload when a video is 6 minutes or more.

**L05.3 Each block's length is shown**
- Check: the lesson outline shows how long each block takes.
- How: B.
- Pass: "4 min" (or similar) on every block.
- Fail: no lengths, or only a total for the course.
- Severity: Medium.
- Evidence: Judgement.
- Source: Ch4 build advice
- Fix: React: render `durationSeconds` as minutes in the outline.

**L05.4 The student controls the pace**
- Check: between pieces there is a step the student takes (Next, a small task); videos can be paused and moved back and forward.
- How: B.
- Pass: the student moves on when ready.
- Fail: videos chain into each other by autoplay, or seeking is blocked.
- Severity: Medium.
- Evidence: Study (segmenting: learner-paced segments).
- Source: Ch4 Part 3 · [Ohio State, segmenting](https://u.osu.edu/multimedialearning/multimedia-learning-principles/6-the-segmenting-principle)
- Fix: React: turn off autoplay of the next block; show Next after each block.

**L05.5 A video resumes where the student stopped**
- Check: play a video to the middle, leave the page, come back.
- How: B. C: an endpoint that saves the position.
- Pass: it resumes near where you left.
- Fail: it starts from 0:00.
- Severity: Medium.
- Evidence: Judgement.
- Source: Ch4 build advice
- Fix: NestJS: `PATCH /progress/blocks/:id` with `{ positionSeconds }`, called every few seconds or on pause. React: set `video.currentTime` from it on load.

**L05.6 Lesson content (teachers' content, report to the admin)**
- Check, on a sample of lessons, starting with each course's first module:
  - The lesson has one goal: one thing the student can do after it. (Judgement.)
  - It starts with a short piece that names the new ideas. Mayer's pre-training held in 10 of 10 tests, median 0.78. (Study.)
  - It has no interesting-but-unneeded material. Mayer's coherence held in 18 of 19 tests, median 0.86. (Study.)
  - It speaks to the learner as "you" and "I". Mayer's personalisation helped in 13 of 15 tests, median 1.00. (Study.)
  - Videos show the teacher's face at good moments or draw as they talk, rather than slides alone. (Study: Guo, Kim and Rubin.)
- How: T, B.
- Pass / Fail: per item.
- Severity: Low (Medium in the first module).
- Source: Ch4 Parts 2 to 4 · [Mayer](https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf), [Guo, Kim and Rubin](https://up.csail.mit.edu/other-pubs/las2014-pguo-engagement.pdf)
- Fix: none in code; list the lessons for the teacher.

---

## L06 Make them do something

Koedinger and colleagues found each learn-by-doing activity was linked to about six times as much learning as each video watched or page read; students with activities scored 66% against 57% on the final and were 30% more likely to finish and sit it ([Carnegie Mellon on Koedinger et al.](https://www.cmu.edu/news/stories/archives/2015/september/moocs-vs-oli.html)).

**L06.1 Every lesson has at least one thing to do**
- Check: each lesson has at least one interactive block: a quiz question, a code exercise or a short written answer.
- How: C or D: count lessons with no interactive block. B: open the first module's lessons.
- Pass: every lesson has one.
- Fail: list each lesson with none.
- Severity: High.
- Evidence: Study (the doer effect) + Judgement ("every lesson").
- Source: Ch5 Parts 1 and 4 · [Carnegie Mellon](https://www.cmu.edu/news/stories/archives/2015/september/moocs-vs-oli.html)
- Fix: lms-admin: block "Send for review" when a lesson has no interactive block. NestJS: the same check in the service that changes a course's status.

**L06.2 Feedback comes back at once**
- Check: answer a practice question or submit an exercise.
- How: B. C: the submit endpoint's response.
- Pass: the same response that saves the answer returns right or wrong and why, and the screen shows it at once.
- Fail: feedback comes later, or only a score shows.
- Severity: Medium.
- Evidence: Judgement (Ch5 Part 4, "Give feedback at once").
- Source: Ch5 Part 4 and build advice
- Fix: NestJS: return `{ correct, explanation, next }` from the submit handler. React: render it under the question.

**L06.3 Help sits inside the exercise**
- Check: the exercise has a hint and a link to the short video for that idea; the video is not a required step before the exercise.
- How: B.
- Pass: hint and video link inside the exercise.
- Fail: no help, or the exercise is locked until the video is watched.
- Severity: Medium.
- Evidence: Judgement, built on Cathy Moore's action mapping: "focus on what people need to do, not what they might need to know", with information pulled during practice.
- Source: Ch5 Part 3 · [Cathy Moore](https://blog.cathy-moore.com/action-mapping-workflow-at-a-glance/)
- Fix: NestJS: `hint` and `helpBlockId` on the question or exercise. React: a Hint button and a "Watch the 3-minute video" link.

**L06.4 What the student made stays visible**
- Check: the student's submitted code and answers are kept as their own records and shown in a "what you made" list on the dashboard.
- How: B as a student who has submitted work. C: submissions stored per student.
- Pass: the list exists and shows real work.
- Fail: work disappears after submit.
- Severity: Medium.
- Evidence: Judgement ("Leave a trace").
- Source: Ch5 Part 4 and build advice
- Fix: NestJS: `GET /me/work` returning recent submissions. React: a "What you made" card on the dashboard.

---

## L07 Quiz to teach

After one week, students who tested themselves remembered 61%, against 40% for students who only reread ([Washington University on Roediger and Karpicke](https://source.washu.edu/2006/03/repeated-testtaking-better-for-retention-than-repeated-studying/)). Spaced study beat back-to-back study in all but 12 of 271 comparisons ([Cepeda et al.](https://escholarship.org/content/qt3rr6q10c/qt3rr6q10c.pdf?t=lnr1h0)). Feedback's average effect size was 0.79 across 12 meta-analyses, and praise of the person was least effective ([Hattie and Timperley](https://www.uky.edu/~gmswan3/575/Hattie_Timperly_2007.pdf)).

**L07.1 Lesson quizzes are low-stakes practice**
- Check: quizzes inside lessons allow unlimited tries, do not count towards the final grade, and have no timer. Timers and single attempts are only on exams.
- How: B. C: quiz settings and grading.
- Pass: as above.
- Fail: a lesson quiz has a timer, an attempt limit, or counts towards the grade.
- Severity: Medium.
- Evidence: Study + judgement. Kizilcec's team suggested presenting tests as tools for learning, not judgements of ability.
- Source: Ch6 Part 4 and build advice · [Kizilcec, Piech and Schneider](https://web.stanford.edu/~cpiech/bio/papers/deconstructingDisengagement.pdf)
- Fix: NestJS: a `mode` on `Quiz` (`PRACTICE` or `GRADED`); practice quizzes skip attempt limits and grade totals.

**L07.2 Every question explains its answer**
- Check: after an answer, the student sees why the right answer is right, what the wrong one missed, and where to go next.
- How: B. C: an `explanation` field on the question entity, returned after answering.
- Pass: every question shows an explanation.
- Fail: only "Correct" or "Wrong", or no explanation field.
- Severity: Medium.
- Evidence: Study (Hattie and Timperley's three questions: Where am I going? How am I going? Where to next?).
- Source: Ch6 Part 3 and build advice · [Hattie and Timperley](https://www.uky.edu/~gmswan3/575/Hattie_Timperly_2007.pdf)
- Fix: TypeORM: `@Column('text', { nullable: true }) explanation` on `QuizQuestion`; required in lms-admin before a quiz can be published.

**L07.3 Feedback is about the work, not the person**
- Check: read every feedback and result message.
- How: B. C: search the code for feedback strings.
- Pass: messages talk about the answer and the next step.
- Fail: messages that only praise the person ("Great job, you're so clever!") with nothing about the work.
- Severity: Medium.
- Evidence: Study.
- Source: Ch6 Part 3 · [Hattie and Timperley](https://www.uky.edu/~gmswan3/575/Hattie_Timperly_2007.pdf)
- Fix: rewrite the strings to name what was right and what to do next.

**L07.4 Old questions come back**
- Check: later quizzes mix in questions from earlier lessons that are due for review.
- How: C: a per-student, per-question record of when it was last answered and whether it was right, and a service that pulls due questions into later quizzes.
- Pass: the review queue exists and is used.
- Fail: every question is asked once and never again.
- Severity: Medium.
- Evidence: Study (spacing) + judgement (the queue design).
- Source: Ch6 Part 2 and build advice · [Cepeda et al.](https://escholarship.org/content/qt3rr6q10c/qt3rr6q10c.pdf?t=lnr1h0)
- Fix: TypeORM: `QuestionReview` (`student`, `question`, `lastAnsweredAt`, `lastCorrect`); NestJS: a `ReviewService.pickDue(studentId, courseId, limit)` query used when building a quiz.

**L07.5 Questions come often, not only at the end**
- Check: where quizzes sit in a module.
- How: B, C.
- Pass: a question or two after short pieces through the module.
- Fail: one big test at the end of the module and nothing before it.
- Severity: Medium.
- Evidence: Study (testing effect) + judgement (placement).
- Source: Ch6 Parts 1 and 4 · [Roediger and Karpicke](https://source.washu.edu/2006/03/repeated-testtaking-better-for-retention-than-repeated-studying/)
- Fix: lms-admin: let teachers add a quiz block between any two blocks (see L05.1).

**L07.6 Questions ask the student to produce the answer where they can**
- Check: the mix of question types in practice quizzes.
- How: C or D.
- Pass: some questions ask for a written answer or code, not only picking from a list.
- Fail: every practice question is multiple choice.
- Severity: Low.
- Evidence: Judgement, from how Roediger and Karpicke's study was run (students wrote down what they remembered).
- Source: Ch6 Part 4 · [Roediger and Karpicke](https://source.washu.edu/2006/03/repeated-testtaking-better-for-retention-than-repeated-studying/)
- Fix: content; the quiz types already exist.

**L07.7 Practice is called practice**
- Check: the label on lesson quizzes in the student UI.
- How: B.
- Pass: "Practice" or "Check yourself".
- Fail: "Test" or "Exam" on a low-stakes lesson quiz.
- Severity: Low.
- Evidence: Study recommendation (Kizilcec's team).
- Source: Ch6 Part 4 · [Kizilcec, Piech and Schneider](https://web.stanford.edu/~cpiech/bio/papers/deconstructingDisengagement.pdf)
- Fix: React: change the label.

---

## L08 Show the near finish line, end on a success

Café customers with a 12-stamp card that had 2 stamps already filled finished in a median of 10 days, against 15 days for a plain 10-stamp card; both needed 10 purchases ([Columbia on Kivetz, Urminsky and Zheng](https://business.columbia.edu/insights/chazen-global-insights/goal-gradient-hypothesis-resurrected-purchase-acceleration)). Mastery experience is the strongest source of self-efficacy ([Simply Psychology on Bandura](https://www.simplypsychology.org/self-efficacy.html)). A gentler ending changed how 682 patients remembered a procedure; the authors called it a proof of concept ([Redelmeier, Katz and Kahneman](https://sparq.stanford.edu/sites/g/files/sbiybj19021/files/media/file/redelmeier_et_al._2003_-_memories_of_colonoscopy.pdf)).

**L08.1 Module progress comes first**
- Check: the progress a student sees on the dashboard and course page.
- How: B as a student a few lessons into a course.
- Pass: module progress ("Lesson 2 of 6") is the main figure; whole-course progress is smaller and secondary.
- Fail: only a whole-course percentage, or the course percentage is the bigger figure.
- Severity: High when the only progress is a whole-course percentage; Medium when module progress exists but is the smaller figure.
- Evidence: Study (goal gradient) + Judgement (the design advice, "not a separate experiment").
- Source: Ch7 Parts 1 and 2 and build advice · [Columbia](https://business.columbia.edu/insights/chazen-global-insights/goal-gradient-hypothesis-resurrected-purchase-acceleration)
- Fix: NestJS: return `moduleDone`, `moduleTotal` and `courseDone`, `courseTotal` from the same enrolment query. React: show "Lesson 2 of 6" large and the course bar small.

**L08.2 Every finished block moves the bar**
- Check: finish one block and look at progress.
- How: B.
- Pass: progress moves after one block, so a ten-minute visit shows movement.
- Fail: progress moves only after a whole lesson or module.
- Severity: Medium.
- Evidence: Judgement.
- Source: Ch4 and Ch7 build advice
- Fix: NestJS: count completed blocks, not only lessons.

**L08.3 No fake progress**
- Check: whether progress moves for things that are not real work (opening a page, logging in).
- How: B, C.
- Pass: only real work counts (a finished block, a first exercise, a set-up profile).
- Fail: progress moves for nothing.
- Severity: Medium.
- Evidence: Judgement ("Do not invent fake progress; students notice").
- Source: Ch7 Part 2
- Fix: NestJS: remove the non-work events from the progress query.

**L08.4 Halfway and the last step are marked**
- Check: the module and course progress mark the halfway point and the last step.
- How: B.
- Pass: both are marked.
- Fail: neither.
- Severity: Low.
- Evidence: Judgement.
- Source: Ch7 Part 2
- Fix: React: a marker on the progress bar at 50% and a "Last lesson" label.

**L08.5 Repeated failure leads to an easier step**
- Check: fail the same practice question several times.
- How: B.
- Pass: the platform offers an easier step or a worked example.
- Fail: the student is left on the failure.
- Severity: Medium.
- Evidence: Judgement, built on Bandura (mastery experience) and the peak-end rule.
- Source: Ch7 Parts 3 and 4 and build advice · [Bandura](https://www.simplypsychology.org/self-efficacy.html), [Redelmeier et al.](https://sparq.stanford.edu/sites/g/files/sbiybj19021/files/media/file/redelmeier_et_al._2003_-_memories_of_colonoscopy.pdf)
- Fix: NestJS: count wrong attempts per question per student and return a `workedExample` or easier question after the set number. React: show it in place of the next retry.

**L08.6 The end of a module is a real moment**
- Check: finish a module.
- How: B.
- Pass: a short screen shows what the student made and what comes next.
- Fail: the next lesson just loads, or nothing happens.
- Severity: Medium.
- Evidence: Judgement, built on the peak-end rule.
- Source: Ch7 Part 4 and build advice · [Redelmeier et al.](https://sparq.stanford.edu/sites/g/files/sbiybj19021/files/media/file/redelmeier_et_al._2003_-_memories_of_colonoscopy.pdf)
- Fix: React: a `ModuleComplete` screen listing the module's submissions (L06.4) and the next module's first lesson.

---

## L09 Make people visible

In 23 online courses at two community colleges, the quality of interpersonal interaction related positively and significantly to grades ([CCRC on Jaggars and Xu](https://ccrc.tc.columbia.edu/?p=30286)). The Community of Inquiry model names social, teaching and cognitive presence ([University of Denver](https://www.du.edu/otl/inclusive-teaching/community-inquiry-model)).

**L09.1 The teacher shows on the lesson screen**
- Check: the lesson screen shows the course's teacher with name, photo and a short bio.
- How: B as a student inside a lesson.
- Pass: shown on the lesson screen.
- Fail: only on the public course page, or nowhere.
- Severity: Medium.
- Evidence: Judgement, built on teaching presence.
- Source: Ch8 Part 4 and build advice · [University of Denver](https://www.du.edu/otl/inclusive-teaching/community-inquiry-model)
- Fix: NestJS: include the teacher's `name`, `photoUrl` and `bio` in the lesson response. React: a small teacher card beside the lesson.

**L09.2 Unanswered questions are easy for teachers to see**
- Check: questions store `answeredAt` beside `createdAt`; teachers see a list of their oldest unanswered questions; admins can see the average wait.
- How: C: the Q&A entity. B in lms-admin as a teacher.
- Pass: all three.
- Fail: no `answeredAt`, no oldest-first list, or no wait figure.
- Severity: High.
- Evidence: Study (interaction quality) + Judgement (the list). The book sets no target wait time; the owner decides it.
- Source: Ch8 Parts 1 and 4 and build advice · [CCRC](https://ccrc.tc.columbia.edu/?p=30286)
- Fix: TypeORM: `@Column({ type: 'timestamptz', nullable: true }) answeredAt` on the question entity, set when the first teacher answer is saved, with an index. NestJS: `GET /teacher/questions?status=unanswered&sort=oldest`. lms-admin: put the list on the teacher dashboard.

**L09.3 Asking and answering send notifications**
- Check: ask a question as a student, answer it as the teacher.
- How: B with both roles, C: the notification calls.
- Pass: the teacher gets an in-app notification and an email when a student in their course asks; the student is notified when it is answered.
- Fail: either is missing, or the notice goes to the wrong role.
- Severity: Medium.
- Evidence: Judgement (Ch8 build advice). The LMS's channels are in-app and email only.
- Source: Ch8 build advice
- Fix: NestJS: emit `question.created` and `question.answered` events and handle both in the notifications module.

**L09.4 Students can see others' questions under a lesson**
- Check: each lesson shows other students' questions with the teacher's answers.
- How: B.
- Pass: shown.
- Fail: not shown. If the LMS keeps Q&A private between a student and their teacher on purpose, report it as the owner's call, not a bug.
- Severity: Medium.
- Evidence: Judgement, built on Kizilcec's finding that completers were the most active in forums and the recommendation to build community.
- Source: Ch8 Parts 3 and 4 and build advice · [Kizilcec, Piech and Schneider](https://web.stanford.edu/~cpiech/bio/papers/deconstructingDisengagement.pdf)
- Fix: NestJS: `GET /lessons/:id/questions` returning answered questions without the asker's email. React: a "Questions from other students" list under the lesson.

**L09.5 The class is visible**
- Check: the student can see that others are on the same lesson or course.
- How: B.
- Pass: a count or similar ("38 students on this lesson").
- Fail: nothing.
- Severity: Low.
- Evidence: Judgement.
- Source: Ch8 Part 4
- Fix: NestJS: a count of active enrolments at that lesson. React: one line under the lesson title.

**L09.6 Hard lessons say they are hard**
- Check: lessons where many students fail the practice carry a note before them ("most students need two tries at this one").
- How: D (which lessons have the lowest first-try pass rate), B.
- Pass: those lessons carry such a note.
- Fail: no note.
- Severity: Low.
- Evidence: Judgement. The belonging study behind it was about university life, not online courses, and the book says not to stretch it.
- Source: Ch8 Part 3 · [Stanford SPARQ on Walton and Cohen](https://sparq.stanford.edu/solutions/when-students-feel-they-belong-they-thrive)
- Fix: lms-admin: an optional "before you start" note on a lesson, suggested when the first-try pass rate is low.

---

## L10 Prompt with something new

Planning prompts at the start raised completion by 29% (relative) and paid certificates by 40% in three HarvardX courses, and plans built around specific times were linked to lower completion ([MIT TSL, Yeomans and Reich](https://tsl.mit.edu/research/planning-prompts-increase-and-forecast-course-completion-in-massive-open-online-courses/)). At scale (about 250,000 learners, 250 courses) the effects were about ten times smaller and faded after the first weeks: "not a silver bullet" ([Cornell Chronicle on Kizilcec et al.](https://news.cornell.edu/node/319503)). Duolingo found a message wears out the more often and more recently a person has seen it; rotating messages raised daily active users by 0.5% and new-user next-day retention by 2.2% ([Yancey and Settles](https://research.duolingo.com/papers/yancey.kdd20.pdf)).

**L10.1 An optional plan question at enrolment**
- Check: enrolment asks, optionally, how the student will fit the course into their week, and stores the answer.
- How: B, C.
- Pass: an optional open question, stored.
- Fail: none, or a required time-slot picker only.
- Severity: Low, because the large study found the effect small and fading.
- Evidence: Study.
- Source: Ch9 Parts 1 and 2 · [MIT TSL](https://tsl.mit.edu/research/planning-prompts-increase-and-forecast-course-completion-in-massive-open-online-courses/), [Cornell Chronicle](https://news.cornell.edu/node/319503)
- Fix: TypeORM: `@Column('text', { nullable: true }) plan` on `Enrollment`. React: one optional text box on the enrolment step.

**L10.2 The same reminder is never sent twice in a row, and reminders stop**
- Check: how reminders are chosen and how many are sent.
- How: C: the reminder job and what it stores per student.
- Pass: `lastNotifiedAt` and the template used are stored per student; the job never repeats the last template and stops after a set number.
- Fail: one fixed message sent on a timer with no limit.
- Severity: Medium.
- Evidence: Study (Duolingo) + judgement (the stop).
- Source: Ch9 Parts 3 and 4 and build advice · [Yancey and Settles](https://research.duolingo.com/papers/yancey.kdd20.pdf)
- Fix: TypeORM: `ReminderLog` (`student`, `course`, `template`, `sentAt`). NestJS: a `@Cron()` job in `@nestjs/schedule` that skips the last template and stops at the set count.

**L10.3 Reminders say something new and point to one small step**
- Check: read the reminder emails and in-app notices.
- How: C (templates), B (in-app), and the email HTML if it can be rendered.
- Pass: each reminder is built from the student's data (the next lesson's title and length, the last thing they made, a new answer to their question) and links straight to that next step.
- Fail: generic text such as "We miss you!" or "Come back to the course".
- Severity: Medium.
- Evidence: Judgement, built on Fogg (a prompt works when the step is easy) and Duolingo.
- Source: Ch9 Part 4 and build advice · [Fogg](https://behaviordesign.stanford.edu/resources/fogg-behavior-model)
- Fix: NestJS: fill the template from a query for the next block's title and `durationSeconds`, the latest submission and any new answer; link to `/learn/<slug>/<lessonId>`.

**L10.4 Students choose how often they get emails**
- Check: a setting for reminder email frequency.
- How: B as a student, C.
- Pass: the setting exists and the job respects it.
- Fail: no setting.
- Severity: Low.
- Evidence: Judgement.
- Source: Ch9 Part 4 and build advice
- Fix: NestJS: `emailFrequency` on the user's notification settings, read by the reminder job. React: a select on the settings screen.

---

## L11 Measure every step

Nielsen: a test with five users finds about 85% of usability problems; better to run several rounds of five with fixes between ([Nielsen, "Why You Only Need to Test with 5 Users"](https://nngroup.com/articles/why-you-only-need-to-test-with-5-users/)). The agent cannot watch real students, so it ends every report with a reminder to run such a round on sign-up and lesson one.

**L11.1 Learning events are recorded**
- Check: an events table records lesson opened, video played and how far, quiz started, quiz submitted and assignment submitted, with student id, course id, lesson id, block id, event type and timestamp, and indexes on the filtered columns.
- How: C: an entity, and calls in an interceptor or in each relevant controller or service.
- Pass: all the events above are written.
- Fail: no events table, or some events are missing. List which.
- Severity: High. ("You cannot fix a drop-off you cannot see.")
- Evidence: Judgement, built on Glance's finding of where students leave and Guo's video measure.
- Source: Ch1 and Ch10 build advice · [World Economic Forum on Glance](https://www.weforum.org/stories/education-and-skills/give-easily/), [Guo, Kim and Rubin](https://up.csail.mit.edu/other-pubs/las2014-pguo-engagement.pdf)
- Fix: TypeORM: `LearningEvent` with `@Index()` on `courseId`, `studentId` and `createdAt`; NestJS: a `LearningEventsService.record()` called from the lesson, quiz and assignment services, or a small interceptor on those routes.

**L11.2 An admin "Course health" page shows each step**
- Check: lms-admin shows, per course: course page to sign-up, sign-up to first finished lesson (count and time), second visit within a week, where in a lesson students stop, lessons finished with practice done, unanswered questions and their wait, and completion by course and by module.
- How: B in lms-admin as admin, C.
- Pass: every step is shown.
- Fail: only totals (sign-ups, completions). List the missing steps.
- Severity: Medium.
- Evidence: Judgement (Meera's list, "each one tied to a chapter").
- Source: Ch10 Part 1 and build advice
- Fix: NestJS: one query per step over `LearningEvent`, exposed at `GET /admin/courses/:id/health`. lms-admin: a Course health page with one row per step, read as a chain.

**L11.3 Teachers see students who faded after a strong start**
- Check: a list, shown to the teacher, of students whose activity dropped after a strong start.
- How: B in lms-admin as a teacher, C.
- Pass: the list exists.
- Fail: none.
- Severity: Medium.
- Evidence: Study recommendation (Kizilcec's team recommended early-warning tools for likely disengagers).
- Source: Ch10 Part 2 and build advice · [Kizilcec, Piech and Schneider](https://web.stanford.edu/~cpiech/bio/papers/deconstructingDisengagement.pdf)
- Fix: NestJS: a query for students with events in their first week and none in the last N days. lms-admin: a "Students fading" list on the teacher dashboard.

**L11.4 A change can be compared fairly**
- Check: when two versions of a screen or message are tested, the version each student saw is recorded.
- How: C.
- Pass: a stored variant per student per test.
- Fail: no way to tell which version a student saw.
- Severity: Low.
- Evidence: Judgement, built on how Duolingo tested its notifications against the old system with separate user groups.
- Source: Ch10 Part 4 and build advice · [Yancey and Settles](https://research.duolingo.com/papers/yancey.kdd20.pdf)
- Fix: TypeORM: `ExperimentAssignment` (`student`, `experiment`, `variant`, `assignedAt`).

---

## Rule count

11 groups, 53 checks. When a check is added, give it the next number in its group and keep the format above. Never add a number or a claim without a source link; if it is the owner's or the agent's own judgement, mark it Judgement.
