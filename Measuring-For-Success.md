# Measuring for Success

Version 1.0 (May 2026)

The goal this quarter is to test InLecture in at least one real Stanford CS lecture and see whether students find it useful. We're in week 6 of 10 and the app isn't live yet, so this doc captures targets we'll start tracking once we have a working prototype to test.

## Score Key

| Score | Meaning |
|------:|---------|
| 0     | Not Started |
| 0.3   | To Be Determined |
| 0.5   | On Track |
| 0.7   | Delivered |
| 1.0   | Beyond Expectations |

## OKRs

| OKR | Detail | Score | Notes |
|-----|--------|:-----:|-------|
| **O1** | Test InLecture in a real Stanford CS lecture and confirm it helps students. | 0 | Goal is to validate the basic idea works with real students before worrying about scale. |
| KR1 | Run a working prototype in at least 1 live Stanford CS lecture by end of spring quarter (Week 10). | 0 | Realistic plan is one test session in Week 9 or 10, two if the prototype is stable enough. |
| KR2 | 70% of students who use InLecture report they would use it again on a short post-lecture survey. | 0 | "Would use again" is a more concrete question than a satisfaction score. Survey kept to 3 questions to protect response rate. |
| KR3 | Every AI response shown to students during testing cites the transcript or course material it came from. No hallucinated answers. | 0 | PRD treats this as a hard requirement. One ungrounded answer is enough to lose student trust. |

## KPIs

| KPI | Detail | Target | Notes |
|-----|--------|:------:|-------|
| Citation grounding rate | % of AI responses that include a valid citation to a transcript segment or uploaded course material. | 100% | Can be measured during development against synthetic queries. Each response is checked individually. |
| Median Q&A latency | Time from student question submission to first token of grounded response, end to end. | Under 5s | Can be measured during development against test audio. Anything slower stops feeling real-time. |
| Transcript word error rate | WER of the live transcript against a manually corrected ground truth on test recordings from real lecture conditions. | Under 10% | Can be measured during development. If transcription is off, every AI response built on top of it will be off too. |
| Engagement rate per session | % of students who joined a session and took at least one action: asked a question, tapped a quick prompt, bookmarked, or asked for a recap. | 60%+ | Only measurable during the live test. Shows how many students are actively using InLecture vs. just having it open. |
| Avg interactions per active student | Total student-initiated actions per session divided by active students. Counts questions, quick prompts, bookmarks, recaps, and deferred questions. | 5+ | Only measurable during the live test. If a student only takes one or two actions in a whole lecture, they probably tried InLecture once and stopped. |

## Tracking Cadence

The first three KPIs (latency, WER, citation grounding) can be tracked during development against test data. The last two require live students and will only be captured during the test session(s). OKR scores will be updated at the SGM following each test session.

## Open Questions

The 70% target on KR2 is a guess. We don't have a baseline for a tool like this in a live lecture, so this number will probably move once we run the first test. With only one or two test sessions possible this quarter, sample sizes will be small either way.