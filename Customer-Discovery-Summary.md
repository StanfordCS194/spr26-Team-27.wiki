# Customer Discovery Summary

**Product:** InLecture — AI-powered live lecture companion
**Team 27:** Kelly Bonilla Guzmán, Vedant Singh, Zara Rutherford, Amrit Baveja
**Repo:** https://github.com/StanfordCS194/spr26-Team-27

---

## 1. Rationale for Target Audience

Our target user is a Stanford undergraduate enrolled in a dense, lecture-format STEM course (CS 109, CS 161, EE 261, CS 229) who routinely falls behind mid-lecture and lacks a safe, low-friction way to recover in the moment.

We chose this user for three reasons. First, the problem is universal: large-lecture formats are the standard delivery mechanism for Stanford's core CS and engineering curriculum, and every student in these rooms experiences confusion that compounds in real time. Second, the friction to act is asymmetric — raising your hand in a 200-person lecture carries real social cost, while doing nothing carries no immediate cost but compounds into a worse outcome at exam time. Third, existing workarounds (rewatching recordings at 2x, saving questions for section, asking Claude) all break the lecture-time feedback loop; the student still loses the in-context moment when the confusion occurred. This asymmetry between the problem's severity and the weakness of current solutions is the gap InLecture fills.

The "desperate user" is specifically the student who is confused *right now*, during the live lecture, and will not raise their hand.

---

## 2. How We Became Experts on This Target Audience

We pursued three parallel paths to understand the target user:

**Direct interviews.** Team members conducted informal 1:1 conversations with Stanford undergraduates in target classes (CS 109, CS 161, EE 261, CS 229, CS 106B) and with course staff (section leaders and TAs). We targeted a range of levels — freshmen, upperclassmen, and graduate-adjacent juniors — to understand how the problem evolves with academic experience. We also interviewed one section leader to get the course-staff perspective on real-time confusion signals.

**Prototype walkthroughs at our SGM.** We walked teammates and a small group of classmates through InLecture's navigable mock-data frontend during our Stanford Group Meeting (SGM). This gave us direct behavioral observation: where users paused, what they tapped first, what they ignored.

**Secondary research.** We reviewed existing literature on lecture engagement tools (iClicker, Mentimeter, Poll Everywhere) and read published user research on why students don't ask questions in large lectures. This grounded our interview design in known pain points rather than letting us ask leading questions.

---

## 3. Interactions with Target Audience

We conducted **5 real-time user interactions** — 4 individual interviews with students and 1 interview with course staff — plus a group prototype walkthrough at our SGM (approximately 3–4 additional participants). Key details:

| # | Role | Class context | Format |
|---|---|---|---|
| 1 | Sophomore, student | CS 109 (Probability, ~250 students) | 1:1 informal interview |
| 2 | Senior, student | EE 261 (Fourier, ~60 students) | 1:1 informal interview |
| 3 | Freshman, student | CS 106B (Intro Programming) | 1:1 informal interview |
| 4 | Junior, section leader | CS 161 (Algorithms) | 1:1 informal interview |
| 5 | Junior, student | CS 229 (Machine Learning) | 1:1 informal interview |
| + | Mixed, students | Various | Group walkthrough at SGM |

All individual interviews were conducted in the week leading up to this submission.

---

## 4. Prototypes and Response Measurement

**What we showed:** The Week 1 navigable mock-data frontend — a Next.js + Tailwind + shadcn/ui app that covers both the student flow (join-by-code, chat UI with fake streaming answers, lost button, concept-check modal) and the instructor flow (session create, slide upload UI, live dashboard shell). No real RAG backend is wired yet; answers are static mock text. The full interaction surface is navigable end-to-end on mock data.

**How we got it in front of users:**
- *SGM walkthrough:* screenshare + narration, participants clicked through both surfaces. We asked them to think aloud.
- *1:1 interviews:* we described the product in detail and discussed behavioral scenarios ("walk me through the last time you got lost in a lecture") rather than showing the UI directly, since the mock state was not yet representative of real answers.

**Measurement approach:**
- *Qualitative:* we took structured notes against 6 interview questions (same questions for each participant) to allow cross-comparison.
- *Observational (SGM):* noted which UI elements users clicked first, which they skipped, and what prompted questions/confusion.
- *Reaction probes:* for each feature (live Q&A, lost button, concept checks, post-lecture summary), we asked "would you use this?" and "what would have to be true for you to trust it?" This gave us a weak signal on feature priority.

**Key friction point observed:** two participants during the SGM confused the "lost button" for a feedback/report button. The label and placement need iteration.

---

## 5. Data Collected

### Interview Response Table

| Interviewee | Class context | Falls behind in lecture? | Current workaround | Reaction: live AI Q&A | Reaction: lost button | Reaction: concept checks | Reaction: post-lecture summary | Would pay? | Anonymity required? |
|---|---|---|---|---|---|---|---|---|---|
| Sophomore (CS 109) | Large intro (~250) | Often | Zones out; plans to rewatch (rarely does) | Positive — *only if grounded in current lecture content* | Implied yes | Did not ask | Not surfaced | No | Yes — hard requirement |
| Senior (EE 261) | Math-heavy (~60) | Sometimes | Saves Qs for section Friday (loses context by then) | Positive — especially as a post-lecture tool | Yes | Positive — wants poll results visible | Highest value feature for this user | No | Did not ask |
| Freshman (CS 106B) | Large intro CS | Often (~30% of lecture) | Opens Claude / checks Ed Forum after class | Positive — *context is the unlock* vs. generic LLM | Did not ask | Positive, familiar with iClicker analogy | Not surfaced | No | Did not ask |
| Section Leader (CS 161) | Course staff | n/a | Runs section 3 days later; gets midterm data 2 weeks later | Positive — would change how section is planned | Positive but concerned about gaming | Wants the aggregate data | Extremely valuable for pre-section planning | n/a | n/a |
| Junior (CS 229) | Dense ML (~200) | Frequently | Rewatches full lecture at 2x at home | Mixed — only useful for first ~20 min; disengages after | Did not ask | Did not ask | Killer feature — would replace 2x rewatch | No | Yes |

### Quantitative Observations (N=5)

| Signal | Count |
|---|---|
| Would not personally pay; expect institution to fund | 5/5 |
| Named anonymity as a hard requirement | 3/5 (2 did not address) |
| Positive on real-time grounded answers (conditional on latency + correctness + citation) | 5/5 |
| Explicitly named post-lecture summary as equal or higher value than live chat | 3/5 |
| Course staff flagged instructor defensiveness about live "lost" counter as adoption risk | 1/1 course staff interviewed |
| "Lost button" label confusion observed in prototype walkthrough | 2/~4 SGM participants |

---

## 6. PRD Updates Based on Customer Discovery

Based on these findings, we are making the following updates to our [PRD](https://docs.google.com/document/d/1Gvem81Z-tLmOGFXxC-xu5KA1wRQ3ARRCqGBhnHZoBs8/edit?tab=t.0):

**1. Post-lecture summary elevated to primary value proposition.**
Three of five interviewees independently identified the post-lecture clustered summary — not the live chat — as the feature they'd use most. The PRD treated this as a Week 3 polish item; we are promoting it to co-equal status alongside live Q&A in the product narrative and acceptance criteria.

**2. Citation rendering is now an acceptance criterion for live answers.**
Two interviewees stated they would stop using the tool after the first uncited wrong answer. "Show me where in the slides this came from" is a hard requirement, not a nice-to-have. We are moving citation rendering (slide reference + transcript chunk) from P2 to P0 for the live answer surface.

**3. Anonymity is a hard data model requirement.**
Multiple interviewees said named questions are a non-starter. We are locking the data model: no participant name is ever surfaced to the instructor side, not even as a configurable option. This is now a security/trust requirement.

**4. Lost button gaming mitigation is now a PRD-level requirement.**
The CS 161 section leader identified this risk. We are promoting the existing engineering mitigation (rate-limit one lost-press per 30 seconds per anonymous participant) from an implementation detail to a named PRD acceptance criterion.

**5. Live-during-lecture framing softened for advanced courses.**
The CS 229 student reported the live surface is only valuable for the first ~20 minutes of a hard lecture before disengaging entirely. The PRD will not over-promise live use across full lecture for dense math courses; we will emphasize the post-lecture surface as the primary value for those users.

**6. "Lost" button label and placement to be iterated.**
Two SGM participants mistook the lost button for a feedback/report button. We are adding a UX iteration task to the backlog to test alternative labels ("I'm confused", "Wait — rewind") and placement options before Demo Day 1.

**7. Course staff added as a v1.5 user segment.**
The CS 161 section leader interview revealed substantial institutional pull from course staff (clustered question themes improve section planning). We are adding "section leader / TA" as a named secondary user segment in the PRD for v1.5, with the post-lecture summary and question cluster view as the primary surface for that segment.
