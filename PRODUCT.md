# TermRadar — product context

## What it is
A single-page, client-only web app that turns course syllabi (PDF or pasted text) into one semester-wide workload heatmap. It extracts exams, projects, papers and quizzes, weights them by grading breakdown, flags collision weeks (major work in 2+ courses), gives "start by" dates, and exports an `.ics` calendar. An optional on-device LLM (WebLLM, Qwen2.5-1.5B) proposes extra deadlines, which are kept only if their date appears in the syllabus text, and powers a per-week study coach.

## Who uses it
College students juggling 4–6 courses, usually at the start of a term, on a laptop. They come back mid-term to check the week ahead. The first visit is often from a hackathon judge or a classmate trying the sample semester.

## Jobs
1. Get syllabi in with zero setup (drop PDFs, paste text, or try the sample).
2. See which weeks are crunch weeks across all courses at a glance.
3. Drill into a week: what's due, how much it's worth, when to start.
4. Fix extraction mistakes and check grade math ("what do I need on the rest?").
5. Export to a calendar.

## Truths that must stay true
- Everything runs in the browser; nothing is uploaded; no sign-up or API key.
- AI is optional; the rule engine works without WebGPU.
- The hallucination guard: AI-proposed dates must appear in the source text.
- Built for "Build Your First AI App 2026" (Devpost); MIT licensed.

## Brand commitments
- Name: TermRadar. Mark: the radar circle glyph with one hot blip.
- Visual direction chosen by the owner (Dec 2026): clean modern app, neutral surfaces, crisp sans, flat panels, color reserved for workload intensity. Linear/Notion-level restraint is the craft bar.
