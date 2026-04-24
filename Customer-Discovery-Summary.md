# Customer Discovery Summary

## Rationale for Determining Our Target Audience

InLecture is most interested in addressing the long documented *student* pain points of the large, traditional lecture, serving as an application students are meant to use *in* lecture to improve their lecture experience. These lectures are most commonly delivered at universities, where they remain a logistical necessity for the current foreseeable future. Thus, our target audience is university students enrolled in large lecture courses. While these students may vary in major, learning styles, or academic goals, they all, at minimum, want to understand the content delivered in lecture.

Consequently, a sub-target audience becomes instructors, who must, at minimum, permit the use of the tool in their classrooms. Especially since the real-time lecture audio as context feature is currently envisioned as a first-class experience, instructors must be in agreement with InLecture's recording and use of their lecture. Further, we recognize the plethora of opportunities InLecture presents to enhance instructors' teaching experiences; however, for the initial iteration and scope, InLecture remains a student-first, student-centered experience.

Both students' and instructors' wants and needs will directly shape the architecture and design of the application. Therefore, understanding these wants and needs upfront are essential to implementing the correct features.


## How We Became Experts on This Target Audience

We conducted 13 semi-structured interviews with Stanford students, 1 semi-structured interview with a Stanford professor, and 1 semi-structured interview with a long term CS section leader and summer quarter instructor.

### Students

For students, interviews were split into two parts. First, before revealing the prototype, we began with general prompts aimed at understanding the current student experience in large lectures.

- Have you taken any large lecture courses before? Are you currently enrolled in any large lecture courses? Which ones?
- Walk us through what a typical large lecture looks like for you. You walk in, sit down, and then what?
- Do you currently have any pain points in lecture? Explain.
- What do you do if you have a question while in lecture? Explain.
- Have you ever gotten lost mid-lecture? If so, did you do anything about it? What did you do and why or why not?

Then, we revealed and explained the prototype, asking for:

- Immediate gut reactions. What comes to mind? Questions? Concerns?
- What else would you like to see from an application like this?
- What would you actually want an application to provide you during lecture?

Considering our hypothesis that the quality of AI-generated answers would directly impact the user experience and perceived value, we also probed the following:

- How would you know if the AI was making stuff up?
- Would you trust a math answer without seeing the work?
- Do you need to see the source material?

Finally, we asked for any final thoughts regarding the proposed application or the lecture experience overall.

### Instructors

For instructors, interviews were kept brief out of respect for their limited time. We asked and probed on the following questions:

- What are your current pain points during lecture?
- In your experience, what do you feel are students' largest pain points during lecture?
- What would an ideal lecture look like for you?

Similarly to students, we asked for any final thoughts regarding the proposed application or the lecture experience overall.


## Interactions with Target Audience

### Students

| # | Year | Course(s) |
|---|------|-----------|
| 1 | Senior | CS 106A, MATH 20 |
| 2 | Coterm | CS 231, CS 224R |
| 3 | Senior | BIOE 131, CS 106E, STAT 60 |
| 4 | Sophomore | CS 109 |
| 5 | Senior | EE 261 |
| 6 | Freshman | CS 106B |
| 7 | Section Leader | CS 161 |
| 8 | Junior | CS 229 |
| 9 | Junior | CS 106B, 107, 161, 221, 229 |
| 10 | Sophomore | CS 106B, 111, 231N |
| 11 | Junior | CS 106B, 106A, 103 |
| 12 | Senior | CS 229 |
| 13 | Sophomore | EE 102B |

### Instructors

| # | Role | Course(s) |
|---|------|-----------|
| 1 | Associate Professor (Teaching) of CS | CS 109, CS 106A |
| 2 | Associate Professor (Teaching) of CS | CS 109, CS 106B, CS 107E, CS 106A, CS 107 |
| 3 | Section Leader (Teaches CS lectures over the summer) | CS106A, CS106B |


## Prototype

<img width="918" height="600" alt="Screenshot 2026-04-24 at 12 42 27 AM" src="https://github.com/user-attachments/assets/c764b544-31d2-4f0b-baa0-7a7bd9703b06" />


We shared a mock-data frontend prototype, observing users' impressions, reactions, and how they interacted with the application. In addition, we conceptually explained the prototype and potential features. To assess users' thoughts on our AI-generated answers feature, we described an example user flow:

1. Student asks "what's a marginal distribution?"
2. System does embedding search to find relevant slide chunks
3. LLM generates an answer grounded in those chunks
4. Answer streams back with a citation (shows slide number, timestamp, or transcript excerpt)


## Measurement

- We took notes on each person's responses to the pre-prototype questions, walkthrough of the application, reaction to features and ideas, and what they asked follow-up questions about
- We observed what users clicked and searched for, asking why they were clicking on or searching for specific things
- We asked users questions like: "would you trust this answer?" and "what would have to be true for you to use this instead of asking Claude?"
- Beyond observations, plenty of qualitative data was collected regarding student experiences and perceptions


## Data

| Finding | Evidence | Product Implication |
|---------|----------|---------------------|
| Every student disengages when confused and catches up later — no one has a real-time solution | Students refrain from asking in the moment during lecture. Rather, they catch up later via some post-lecture workaround. | Validates the core problem. The gap InLecture fills is real and unmet. |
| All current workarounds are post-lecture and context-free | All students already mentioned using AI during or after lecture to clarify content and ask questions, uploading lecture content themselves and attempting to make sense of it all. | Live lecture grounding is InLecture's actual differentiator. Generic AI already exists — students need AI that knows what just happened in the room. Moreover, students are already in the behavior — InLecture doesn't need to create a new habit, just serve an existing one better. |
| Students already struggle to split attention between listening and note-taking — the tool must not add a third thing to manage | "I feel like I have to choose when I listen actively and not take notes or I take notes" / "I know I'll be in there trying to ask specific questions about this and that… but I shouldn't be doing that in class I should be doing that outside of it" / Instructors highly echoed that they felt students' largest struggle is staying focused during lecture, explicitly stating that InLecture needed to ensure students focus on lecture despite it being another tool that asks for students' attention at times. One instructor mentioned the difficulty with pacing during lecture, and being generally unsure as to when to move on or continue explaining a certain topic. | Receiving answers to questions in real-time could further hinder the lecture experience by distracting students from the lecture that InLecture is meant to enhance. InLecture can allow students to ask questions in real-time so they don't forget, but receive answers after lecture. Additionally, InLecture can allow students to save/bookmark/flag pieces of the lecture/transcript/slide to revisit. InLecture can also allow students to switch between receiving an answer immediately (e.g. for an urgent question) or waiting until after lecture. Ultimately, we should not be stealing their attention from lecture. |
| The largest shared pain point isn't question-asking — it's passive, uninterrupted lecture format with no mechanism for engagement | Students described attention dropping significantly in 80-min lectures. One student explicitly wants more peer interaction, another zones out, another noted students learn more in interactive formats, and another noted that they only stay engaged for the first 20 min of dense lectures. | Instructor-facing features that actively shape the lecture experience — concept checks, pacing signals, confusion thresholds — may drive more student benefit than student-facing features alone. Instructor tools aren't secondary; they may be an equally high-leverage intervention. |
| Social cost of asking questions publicly is a genuine barrier | One student mentioned getting passed over and noticing peer judgment. Another said they can't formulate complex thoughts concisely in front of class. Another said they don't ask because they don't want to prolong the lecture and waste other students' time. | The privacy and anonymity InLecture can provide is essential — it's the reason students would use this over just asking aloud. |
| Students worry InLecture could erode live question-asking culture, and have real privacy concerns about verbal questions being captured and surfaced in the app | One student raised a concern that InLecture could make the classroom "turn virtual even while in person." Another raised the question of whether verbal student questions would be captured in the transcript, noting tension between learning from others' questions and not wanting your own uncertainty on record. | (1) InLecture should be designed to complement live question-asking rather than replace it — instructor-facing features like confusion signals and concept checks may actually increase live participation, and that framing should be part of how the product is positioned. (2) Transcript design needs a clear, explicit policy on whether student verbal questions are captured — and students should have control over this. Many large lectures are already recorded via Panopto, but InLecture making that content searchable and surfaceable raises the stakes meaningfully. Worth naming as both a design decision and a trust/adoption risk. A potential workaround could be to ask instructors to pause recordings when students begin to ask questions, but maybe that's asking too much. When lectures are recorded via Panopto instructors do ask students if they want to be excluded from recordings, maybe there is some similar format we can follow. |
| Students feel the absence of peer-to-peer interaction and report learning significantly from peers who explain concepts differently than the professor | Students mentioned explicitly valuing peer explanation because everyone understands things differently. One student shared they learned more in 30-min interactive tutorials than standard lectures. Another found think-pair-share rewarding. One instructor also shared this sentiment, noting it was unfortunate that students come to lecture and barely interact with peers despite the value of social connection for belonging and engagement. | Current design optimizes for private, individual help-seeking — but students have an unmet need for collaborative sense-making the feature set doesn't yet address. Could point toward a future peer-facing layer (e.g. seeing anonymized questions others are asking, collaborative note synthesis). | One student asked how this MVP version of InLecture was substantially different to existing AI chat tools and why they should switch away from a trusted platform. Students have learnt the strengths of different AI tools (e.g. Claude for writing, ChatGPT for math) and a new chatbot would require them to rebuild trust. One feature could be to switch models depending on the topics being discussed by the instructor. |
| Live transcription is a resonant feature | Independently called out by students as valuable for capturing the exact moment confusion arises. | Transcript isn't just infrastructure — it's a user-facing feature. Should be visible to students, not just used for RAG. This visibility could also enhance lecture focus in the same way captions on a Netflix episode or YouTube video enhance comprehension. |
| Citations, source grounding, and accuracy are non-negotiable for trust | One student said "If it just makes something up about math, I'm done." Other students shared similar sentiments. Another raised a concern about transcript accuracy. | Add citation requirement as a hard non-functional requirement in Feature 1, not a future enhancement. Prioritize accuracy of transcription to maintain student trust. |
| Cross-lecture context is a high-value use case | "As the professor goes on to the lecture, it can highlight, this is where the previous learning from last lecture is useful for today's material" | InLecture's understanding of the class not only during the current lecture but from the beginning up until the current lecture is valuable and should be a high-priority feature. A sub-priority feature could entail surfacing necessary content from past lectures exactly when needed; however, this must be balanced carefully to avoid distracting students. |