# InLecture — User Testing Plan
 
**Team 27 · Spring 2026 · Midpoint Review of Progress**
 
This is our plan for learning from external testers at the midpoint review. It is meant to be opened on a laptop (or printed) next to whoever is being tested so we keep the session crisp and consistent across testers.
 
> **Product in one line:** InLecture is an AI lecture companion that listens to live class audio, grounds answers in your course's actual slides and transcript, and gives instructors a live confusion gauge — so students stay unstuck and instructors can react in real time.
 
---
 
## 1. Welcome & Orientation (≈ 30 seconds)
 
Read this verbatim to every tester so the framing is consistent.
 
> Thank you for testing InLecture with us! InLecture is built for students sitting in a 300+ person lecture hall and the instructors teaching them. On the student side, you can ask questions privately and get answers grounded in *your* class's slides and what the professor just said. On the instructor side, you'll see a live transcript, a confusion gauge that shows when students are lost, and a feed of the questions students are asking right now.
>
> Today you'll spend about 5–7 minutes playing one of those two roles. We care more about your honest reactions than about you "completing" anything — please think out loud, and if something is confusing or annoying, tell us. There are no wrong moves.
 
---
 
## 2. Setup (≈ 60 seconds)
 
We are testing the **deployed** app, not a local build. Testers do not need to install anything.
 
| Step | Action |
| --- | --- |
| 1 | Open `https://www.inlecture.org` on your laptop or phone. |
| 2 | Pick a persona below (we'll tell you which one as you sit down). |
| 3 | A teammate will be sitting next to you taking notes — please ignore them and act naturally. |
 
**Personas / accounts**
 
| Persona | What they do | How they sign in |
| --- | --- | --- |
| New student | Sees InLecture for the first time mid-quarter | Tap **Create an account** at `/signup`, enter any email + password, leave the course code as **`cs-109`** |
| Returning student | Already enrolled, comes in for today's lecture | Use the credentials we'll write on the index card: `tester+returning@inlecture.org` / `inlecture-tester` |
| Instructor | Running CS 109 — Lecture 2 is happening right now | Go directly to `https://www.inlecture.org/teach/cs-109/lectures/2` (no separate login UI yet — instructor access is by URL) |
 
**Course state we've pre-seeded** (this is the "fast-forward" the assignment talks about — testers shouldn't have to build up history themselves):
 
- **Lecture 1 — Counting**: already completed. Full transcript, ~12 deferred questions answered, citations into the slide deck.
- **Lecture 2 — Combinatorics**: instructor presses record to start *live* lecture. This is where most testing will happen.
- **Lecture 3 — What is Probability?**: scheduled — appears under "Upcoming" but not yet open.
---
 
## 3. Pre-baked Workflows
 
Each tester gets **one** of the scripts below, depending on which persona we assigned them. We follow the assignment's guidance: enough direction to hit the flows we care about, no more.
 
### 3A. New-student script (5–7 min)
 
> Imagine your CS 109 professor mentioned in class that there's a new tool you should try, and you're opening it for the first time during today's lecture. Start at **inlecture.org** and create an account using course code `cs-109`. Once you're in, the lecture is already live — open it, listen to the transcript scrolling, and **ask at least two questions** (one as you'd normally ask it, one using a "quick prompt" button). Try queuing one question for *after* lecture using the "After" toggle. Wander wherever you want from there. We're looking for ~5 minutes — feel free to keep going if you have more reactions.
 
### 3B. Returning-student script (5–7 min)
 
> You used InLecture in last week's lecture and now Lecture 2 is live. Sign in with the credentials on your card, find Lecture 2 from your dashboard, and open it. **Ask one question while the lecture is live** and pay attention to where the answer says it came from — those little numbered chips are citations into the slides and transcript. Then open Lecture 1 (the completed one) and skim the transcript. We want to know whether you trust the answer and whether it feels like a study tool you'd actually use.
 
### 3C. Instructor script (5–7 min)
 
> You're teaching CS 109. Open **inlecture.org/teach/cs-109/lectures/2** directly. Tap **Record** — your browser will ask for mic access; allow it. Talk into your laptop for about a minute as if you were lecturing about combinatorics (anything works — "today we're going to talk about permutations versus combinations…"). While you're talking, watch the live transcript panel and the confusion gauge. We have a second teammate at another laptop pretending to be a student tapping "Re-explain that" and asking questions — react however you naturally would. Try the **Copy link**, **Advanced → Load sample**, and **End** buttons before you wrap.
 
---
 
## 4. What We Are Trying To Learn
 
Mapped to the four assignment areas. Each item is a thing a teammate-observer should specifically watch for.
 
### 4.1 Basic required functionality (does it work?)
 
| Flow | Pass / fail signal |
| --- | --- |
| Sign-up → dashboard with `cs-109` course code | Tester lands on `/learn` and sees CS 109 with Lecture 2 marked **Live** |
| Login → dashboard | Returning persona lands on `/learn` without a 401 or stale state |
| Open live lecture → Ask Panel renders | Empty state appears; transcript pane on desktop, single column on mobile |
| Send a question ("Now" mode) | Token-by-token streaming response, tool-call chip appears, citation pills resolve |
| Send a question ("After" mode) | Queued chip appears at bottom of panel, question shows up in instructor's feed as "deferred" |
| Quick prompt button | Answer streams, instructor's Confusion gauge increments within ~1s |
| Instructor Record button | Mic permission prompt → red "live" timer → transcript lines appear within 8–12s |
| Instructor End button | Confirm dialog → student dashboard flips the lecture out of "Live now" |
| Instructor Advanced → Load sample | Transcript backfills with seeded lecture content; RAG works against it immediately |
| Instructor Advanced → Reset | Transcript is wiped; gauge resets to "all clear" |
 
### 4.2 UI / UX comparisons (A/B-ish)
 
We have two specific decisions we want tester reactions on. Observer should explicitly ask about each one near the end of the session if it didn't come up organically.
 
| Comparison | What we want to know |
| --- | --- |
| "Now" vs. "After" toggle in Ask Panel | Do testers discover it on their own? Does the metaphor land? Would they prefer two separate buttons? |
| Quick-prompt chips ("Re-explain that" / "Give an example" / "What just happened?") | Do these feel like shortcuts, or do they feel limiting? Did anyone tap one expecting a different kind of behavior? |
| Citation pills vs. sources tray | When the answer comes back, do testers click the inline numbered chips, the bottom sources tray, both, or neither? |
| Mobile single-pane vs. desktop dual-pane (Ask + Transcript) | Pull up the lecture on both a laptop and a phone for at least one tester. Which one do they say feels like the "real" experience? |
| Confusion gauge: numbers vs. semantic labels ("all clear" / "5 signals") | Does the instructor read the number, the label, or skip the gauge entirely and look at the bar chart? |
 
### 4.3 Core feature / benefit evaluation (the value-prop test)
 
These map directly to our PRD's core differentiators. We are not just asking "does it work" — we're asking "does this feel different from ChatGPT?"
 
**Benefit 1: Grounded in *this* class's materials, not the open web.**
- Have a student tester ask a question whose answer obviously requires the slides (e.g. "what was the worked example you just did?"). After the answer streams, ask them: *Where do you think this answer came from?* Then click a citation. We want to know if the grounding is visible enough.
- A/B value-prop ask: "If this were just ChatGPT with your course PDFs uploaded, would that be enough? What would be missing?"
**Benefit 2: Real-time context — InLecture knows what slide / point in the lecture you're on.**
- During the instructor flow, when the teammate-student taps "What just happened?", point out to the instructor that the gauge knows *which transcript line* the student was on (the "Jump to MM:SS" chip). Ask: would you actually use that mid-lecture?
**Benefit 3: Cross-lecture connections.**
- Returning-student persona: ask them to open Lecture 1 (completed) and then ask a question in Lecture 2 that references material from Lecture 1 ("how does this connect to what we did last week?"). Do they get a useful, grounded answer?
**Benefit 4: Private Q&A → reduces friction of asking in a 300-person hall.**
- After the session, ask: "Imagine you're in the back row of Hewlett 200 and you didn't understand a definition. Would you raise your hand, text a friend, or open InLecture? Why?" This is the question we most want sticky-noted on the wall after testing day.
**Fast-forward simulations we've already done so testers don't have to build state:**
- Lecture 1 has a full transcript and ~12 deferred Q&As already attached — simulates a student returning to a finished lecture later that night to review.
- The course materials index already has the CS 109 slide deck embedded, so RAG citations resolve to real slide titles.
### 4.4 Performance testing
 
| Scenario | How we set it up | What we measure |
| --- | --- | --- |
| Multi-student burst on a single live lecture | 3 teammates on phones all hitting "Re-explain that" within 5 seconds while instructor is recording | (a) does the gauge update in <2s? (b) does any student client drop the realtime subscription? (c) does the transcript stall? |
| Sustained recording | Instructor records continuously for ≥3 minutes | (a) chunk upload success rate from console logs (b) any visible drift between spoken word and transcript appearance |
| Long transcript scroll | Open Lecture 1 (already-completed, full transcript) on a low-end device (one of us will bring a 2018 iPad) | Does transcript scrolling feel smooth? Does KaTeX rendering choke on the math-heavy sections? |
| Streaming SSE under load | Have 2 students send live "Now" questions to the same active session simultaneously | Both answers stream without the second one stalling waiting for the first |
 
---
 
## 5. Feedback Mechanism
 
We are using **two channels in parallel** because we want both unfiltered live reactions and structured reflection:
 
### 5.1 Channel 1 — Live observer notes (primary)
 
- One teammate per tester sits beside them as a silent observer.
- Observer fills out the sheet below in real time. **One sheet per tester.**
- Sheets get photographed at the end of the session and uploaded to the team Wiki under `/midpoint-review/raw-notes/`.
**Observer note template** (printed, one per tester):
 
```
Tester ID:          ___________   Persona: [ ] new-student [ ] returning-student [ ] instructor
Device:             [ ] laptop  [ ] phone  [ ] tablet
Started:  __:__     Ended: __:__
 
— TIMELINE —
Time | What they did | What they said | Friction (1–5)
_____|_______________|________________|________________
     |               |                |
     |               |                |
     |               |                |
     |               |                |
 
— GOT STUCK ON —
1.
2.
3.
 
— BIG QUOTE (the one sentence we want to remember) —
 
 
— DID THEY DISCOVER ON THEIR OWN? —
[ ] "After" toggle    [ ] Quick prompts    [ ] Citation pills
[ ] Transcript panel  [ ] Deferred queue   [ ] "Jump to MM:SS" (instructor only)
 
— FEATURE WE EXPECTED THEM TO USE BUT THEY DIDN'T —
 
 
— SURPRISE INTENT (something they tried to do that we didn't anticipate) —
```
 
### 5.2 Channel 2 — Post-test form (structured)
 
After the live session, we hand the tester a phone or laptop with a short Google Form, ~2 minutes to complete. Live notes catch in-the-moment reactions; the form catches reflection-after-the-fact and gives us numbers we can compare across testers.
 
**Form questions** (Likert 1–5 unless noted; we'll build this in Google Forms before the review):
 
1. On a scale of 1–5, how confident were you that the answers were grounded in *your* course's actual materials? *(1 = "felt like ChatGPT", 5 = "clearly anchored in my class")*
2. On a scale of 1–5, how likely would you be to open this during a real 75-minute lecture? *(students only)*
3. On a scale of 1–5, how confident did you feel that the confusion gauge accurately reflected what students needed? *(instructors only)*
4. What one thing would make you stop using InLecture? *(free text)*
5. What one thing would make you tell a friend to use it? *(free text)*
6. Was there anything you tried to do that the app didn't let you do? *(free text)*
7. Compared to ChatGPT with a slide deck PDF uploaded, where does InLecture win for you? Where does it lose? *(free text)*
Form responses auto-export to a Google Sheet under `/midpoint-review/form-responses.xlsx`.
 
### Why two channels?
 
- Live notes alone are biased by the observer's framing and miss reflective thoughts.
- A form alone forces context-switching during the session and loses the "in the moment" reactions.
- Together they triangulate: friction we *saw* (notes) + friction the tester *remembers* (form). When the two disagree, that gap is itself a finding.
---
 
## 6. When To Intervene
 
**Default posture:** let the tester struggle. The most valuable data is watching where they get unstuck on their own and where they don't.
 
**Intervene if:**
 
1. They've been frozen on the same screen for **>45 seconds** without speaking — give them the gentlest possible nudge: *"What are you looking for right now?"* Don't tell them where it is unless they explicitly ask.
2. They hit a **hard bug** (500 page, blank screen, mic permission denied with no recovery affordance) — at that point unstick them, take a screenshot, and log the bug into our GitHub issues board with the `tester-found` label before continuing.
3. They start **apologizing** ("I'm sorry, I'm bad at this") — gently remind them this is a test of the software, not them, and that frustration is useful data.
**Do NOT intervene to:**
- Show them a feature they didn't discover. We *want* to know which features are undiscoverable.
- Defend a design decision. If they say "this is weird," write it down and probe as to why — don't explain.
---
 
**Target tester mix** (3–5 testers across the review window):
 
- 1 new-student persona
- 2 returning-student persona
- 2 instructor persona

---
 
## Appendix A — App at a glance (for observers who haven't used it recently)
 
```
inlecture.org/                          Landing page (marketing)
inlecture.org/signup                    Create account (with course code field)
inlecture.org/login                     Sign in
inlecture.org/learn                     Student dashboard — enrolled courses, live banner
inlecture.org/learn/cs-109              CS 109 detail — live / upcoming / past sessions
inlecture.org/learn/cs-109/lectures/2/ask       Ask Panel + transcript (live lecture)
inlecture.org/learn/cs-109/lectures/1/transcript Read-only transcript of completed lecture
inlecture.org/teach/cs-109/lectures/2   Instructor view — record + dashboard
```
 
**Key components testers will touch:**
- `AskPanel` — message stream, quick-prompt chips, Now/After toggle, citation pills
- `TranscriptPanel` — live-scrolling transcript, jump anchors
- `SessionBar` (instructor) — Record / Stop / metrics / Copy link / Advanced / End
- `ConfusionGauge` (instructor) — 60-second rolling count + "Jump to MM:SS" anchor
- `QuestionFeed` (instructor) — immediate + deferred questions, realtime
**Stack notes for the observer FAQ "is it slow because of X?":**
- Audio chunks: 8–10s segments → `/api/transcribe` (Groq Whisper) → `transcript_items` insert → Supabase Realtime broadcast to subscribed students
- Q&A: streaming SSE from `/api/qa`, RAG over `transcript_items` + `course_material_chunks` via pgvector HNSW cosine indexes
- Auth: Supabase Auth via `@supabase/ssr`
---