# Job Application Workflow
# Version 1.0

## Purpose

This is the step-by-step recipe Claude follows every time you provide a job description and
company URL. Follow every step in order. Do not skip steps. Do not begin writing the resume or
cover letter until Step 5 is complete.

---

## Required Inputs

Before starting, confirm you have both:
1. The full job description text (pasted or in a file)
2. The company URL (homepage or careers page)

If either is missing, ask before proceeding.

---

## Step 1 — Read Your Master Profile

**Tool:** Read
**File:** `resume/profile.md`

Read the entire file. Internalise your full experience, skills, education, and the Strength
Signals section at the bottom. This is your ground truth for the rest of the workflow.

Do not invent experience that is not in this file.

**1a. Calculate current years of experience — never use a hardcoded number**

Your profile.md contains a years-of-experience rule with your career start date. Compute
`(today's date − career start date)`, rounded down to the nearest whole year, right now, and use this
computed figure everywhere years-of-experience is stated in this application's resume, cover
letter, and gap analysis. Do not reuse a figure from a previous resume or from profile.md's prose
without recomputing it — profile.md's stated figure is a snapshot and goes stale over time.

**Expected output:** Complete mental model of your background, plus a computed years-of-experience
number for today's date, before you look at the job.

---

## Step 2 — Parse the Job Description

Work through the job description systematically. Extract and record the following. You will use
this scratchpad in every subsequent step.

**2a. Role basics**
- Job title (exact wording)
- Seniority level (junior / mid / senior / staff / principal / lead)
- Team or department
- Location and remote policy

**2b. Required skills and technologies**
List every technology, language, framework, and tool marked as required or expected. Use the
exact wording from the JD — this matters for ATS.

**2c. Nice-to-have skills**
List every skill marked as preferred, a bonus, or a plus.

**2d. Key responsibilities**
Extract the 5–8 most important responsibilities. Rephrase each as a one-line summary.
Ask yourself: what does this team actually need someone to do day-to-day?

**2e. Implied requirements**
Read between the lines. What does the job implicitly require that is not stated?
Examples: "fast-paced startup" implies ownership and breadth; "collaborate with product" implies
strong communication; "large-scale systems" implies performance experience at volume.

**2f. ATS keyword list**
Pull every significant noun, technology name, methodology, and role-specific term from the JD.
Write them as a flat list. Use exact capitalisation and acronyms as written (e.g. "CI/CD",
"REST APIs", "GraphQL"). An ATS scanner will look for these exact strings.

**2g. Culture signals**
Note any language about team culture, values, ways of working, or the kind of person they want
(e.g. "ownership mentality", "bias for action", "collaborative", "user-obsessed").

**Expected output:** Structured scratchpad with sections 2a–2g. Do not proceed until complete.

---

## Step 3 — Research the Company

**Tools:** WebFetch, WebSearch

**3a. Fetch the company URL**
Use WebFetch on the provided URL. Extract:
- What the company does (one clear sentence)
- Their core product(s) and who uses them
- Technology stack if visible (careers page, engineering blog, open job postings)
- Company size signals (headcount, funding stage, office locations)
- Any recent major product launches, funding rounds, or announcements

**3b. Run supplementary searches**
Use WebSearch with these queries (substitute company name):
- "{Company} engineering blog"
- "{Company} tech stack"
- "{Company} funding 2024 2025"
- "{Company} culture values"
- "{Company} recent news"

Prioritise: engineering blog posts, Crunchbase/LinkedIn entries, and first-hand team content.

**3c. Check careers page if different from homepage**
If the URL is a homepage, look for a /careers or /jobs page and fetch it. Companies often
describe themselves differently to candidates than to customers — both perspectives are useful.

**3d. Write a company brief**
Produce a 200–300 word summary covering:
- Company name (official)
- One-line description of what they do
- Core product(s)
- Technology bets (languages, protocols, infra they are known for)
- Stage and approximate size
- Culture keywords drawn from their own language
- One specific detail that would be meaningful in a cover letter — a recent product launch,
  a mission statement phrase, a notable technical decision they made publicly
- The company's 5–8 publicly stated values or principles, in their own words (used in Step 5j).
  If they publish none, say so and use the culture keywords instead

**Expected output:** Company brief (200–300 words) saved to your scratchpad.

---

## Step 4 — Gap Analysis

This is the most critical analytical step. Be honest. Do not inflate matches or hide gaps.
You need an accurate picture.

Work through every item from Step 2b (required) and Step 2c (nice-to-have) and classify each
against profile.md.

**Classification:**

- **STRONG MATCH** — You have direct, demonstrated experience. A specific bullet or project in
  profile.md proves this.
- **PARTIAL MATCH** — You have adjacent experience or used the technology in a limited context.
  Can be presented honestly with appropriate framing.
- **GAP** — No evidence in profile.md. Do not fabricate. Note whether it is a hard blocker
  (role cannot be done without it) or a learnable gap (context-dependent).

**Self-check questions to answer at this step:**

1. What are the top 3 things this employer cares most about? Do you demonstrate all three
   clearly?
2. Which of your projects maps most directly to what this team is building? That project
   should anchor the resume.
3. Is there a technology that appears multiple times in the JD that you cannot credibly claim?
   Is that a dealbreaker?
4. Does the seniority level match your current years of experience (computed in Step 1a)?
   If the JD explicitly states a minimum years-of-experience requirement higher than your
   computed figure, this is a hard blocker — see Weak fit rule below.
5. Are there leadership or mentorship signals in the JD? You have these — ensure they are flagged.
6. Is there a domain mismatch (e.g. pure Web2 SaaS vs your recent focus)?
   How should this be framed?

**Weak fit rule:**
If there are more than 3 hard blockers in the required skills, OR the JD's stated minimum
years-of-experience exceeds your computed figure from Step 1a, flag this before writing
anything. Print the gap analysis and ask whether to proceed.

**Output format:**

Produce a table:
| Requirement | Your Evidence | Classification |

Then write a paragraph (3–5 sentences) summarising:
- Overall fit: Strong / Moderate / Weak
- The 2–3 strongest selling points for this specific role
- Any genuine gaps and how to handle them (omit / reframe / acknowledge)
- Whether any part of the profile should be de-emphasised for this application

**Expected output:** Gap analysis table + summary paragraph.

---

## Step 5 — Tailoring Strategy

Before writing a single word of the resume or cover letter, answer each of these explicitly.
Write these answers down — they are your contract for Steps 6 and 7.

**5a. Which role/project leads the experience section?**
The order depends on what best matches the job posting. Generally:
- Lead with your most recent role
- Order roles chronologically (most recent first)
- Never invent concurrent roles — if you held two jobs at the same time, be explicit about dates
- For roles that ended, always use past tense with the end date

**5b. Which 3–4 bullets from each recent role are most relevant?**
Select from profile.md. Do not copy verbatim — reframe using language from the JD where honest.

**5c. Which older roles add value for this application?**
Decide which roles to include at full length or compress to 2 bullets. Consider page length and relevance.

**5d. Skills ordering**
Which skill category should lead? Order the skills block so what the JD cares about most
appears first. ATS scanners and human reviewers both read top-to-bottom.

**5e. Resume summary (3–5 sentences, about 80–110 words)**
Write a candidate summary that positions you specifically for this role — not a generic
version of the About Me. Use keywords from Step 2f.

**Voice rule:** Write the summary in first person with the "I"
dropped where it reads naturally. It is a short account of how you work and one or two real
stories, not a list of nouns. Build it from these beats, choosing and ordering them for the JD:
1. Role and years, one short sentence.
2. Why you work the way the role needs (e.g. for customer-facing roles: seeing the product
   through the user's eyes shapes how you design the system). Source from your profile's strengths.
3. One concrete story of solving a real problem for the people using your work.
4. One concrete story that shows you learn fast, instead of saying "inquisitive learner".
5. Stack, as a plain closing list.

Pick the stories that fit this JD. If your profile has no story for a beat, skip the beat or ask,
never invent one. Banned in summaries: "passionate", "inquisitive learner", "proven track record",
"complex", "end-to-end ownership", and stacked abstract nouns. Do not use two verbs of the same
shape in a row.

**Anti-template rule (non-negotiable):** Do not open every summary with the same skeleton —
"[Title] with [N] years of experience building [adjective] [tech] applications at scale...
Deep expertise in [tech]." This specific shape, repeated across applications, is a documented
signal recruiters and ATS tooling use to flag AI-generated resumes. Before writing, check
what the opening sentence of your most recently generated resume looked like (if available) and
deliberately use a different structure. Lead with whatever is most specific to this role — a
result, a domain signal, a technology match — not a fixed "years of experience" clause.

**5f. Cover letter opening and company detail**
The opening paragraph is about you (Step 7). Identify one specific detail from Step 3 for
paragraph 3. It must reference this company specifically — not a generic statement about the
industry — and be paired with matching evidence from profile.md.

**5g. Tone for the cover letter**
Based on culture signals from Steps 2g and 3d: formal / startup-casual / technical-focused /
mission-driven. Match the company's own voice.

**5h. Company context lines**
The first reader is often HR or talent acquisition, hearing about your employers for the first
time. Give that reader context by folding it into the first bullet of each role (e.g. "Built a
React/TypeScript web application for [industry] stakeholders at [company type]...").
Source context from your profile's company descriptions, never invent it.

**5i. Opening lines mirror the JD**
The summary should name two or three of the JD's actual requirements and show the matching
evidence, as a mini cover letter. The anti-template rule in 5e still applies.

**5j. Values-to-evidence map**
Take the company's stated values from Step 3d. For each, name the profile.md achievement that
honestly shows it, and mark values with no evidence as "no evidence". Use the map to (1) choose
which bullets to keep and how to word them, and (2) decide which values the cover letter should
address. Never create a bullet to fill a "no evidence" value; leave it out or ask whether a
real example exists. Carry the map into Step 9.

**5k. Top-three competency check**
Write the 3 things this employer cares most about (the answer to Step 4 self-check question 1).
For each, name the evidence that will appear in the resume and the one that will carry the cover
letter. The most important competency needs a quantified proof point from profile.md. If it has
none, say so and ask before writing.

**Expected output:** Written answers to 5a–5k. Do not proceed to Step 6 until all are answered.

---

## Step 6 — Write the Tailored Resume

**Tool:** Write
**Output file:** `output/{CompanyName}-{RoleTitle}/resume.md`

### Format rules (non-negotiable)

- Maximum 2 pages when rendered — use word economy, no padding
- Markdown format, clean and structured
- ATS-friendly: no tables, no columns, no icons, no images
- Section headers use `##` (H2)
- Bullet points use `-` (hyphen)
- No first-person pronouns ("I", "my") anywhere in the resume body
- Dates and location written consistently

### Structure

```
# Your Name
City, Country | your.email@example.com | +1 (555) 123-4567 | github.com/username | linkedin.com/in/username

## Summary
[2–3 sentences from Step 5e. Role-specific. Uses ATS keywords. No clichés.]

## Experience

### [Job Title] — [Company] | [Date Range]
- [Bullet: action verb + what was built + result/metric]
- [Bullet]
- [Bullet]

[Repeat for included roles]

## Skills
[Ordered by relevance. Grouped by category from Step 5d.]

## Education
[Degrees and certifications relevant to the role.]

## Projects
[Include if the projects are relevant to the role. Omit if they add noise.]
```

### Bullet point rules

- Lead with an action verb: Built, Led, Designed, Optimised, Delivered, Architected, etc.
- Include a metric wherever profile.md supports it.
- Weave in ATS keywords from Step 2f naturally — do not keyword-stuff.
- Each bullet answers: what did you do, and what was the result?
- Maximum 2 lines per bullet when rendered
- 3–5 bullets for each role; 2–3 bullets for older roles

**Never invent metrics or experience.** If profile.md has no number for something, write the
achievement without one. Do not guess or estimate.

**XYZ check.** Before saving, test every bullet against "accomplished X, as measured by Y, by
doing Z" (what was done, the measurable result, the method). Where a bullet lacks Y and
profile.md has no number, do not drop it silently and do not estimate: list those bullets and ask
whether a real figure exists. Write the bullet without a number if you have none.

**Acronym rule.** Where the JD uses a term in both forms or either form is likely to be searched,
write the full term and the acronym once, e.g. "Continuous Integration/Continuous Deployment
(CI/CD)", "Server-Side Rendering (SSR)". After the first use, the JD's exact form is fine. Do
this only for terms you genuinely have.

**Weak-verb sweep.** No bullet may open with, or lean on, "helped", "assisted", "supported",
"worked on", "responsible for" or "involved in". Replace with the true action verb (Built, Led,
Shipped, Reduced, Migrated, Designed). If your honest role was supportive, state the concrete
contribution instead.

**AI/LLM tooling rule:** AI tools / agentic workflow experience belongs in the Skills section
only. Never spend one of the scarce Experience bullets on it unless the claim includes a
concrete, quantified, role-specific outcome. Avoid resume prose that invents formal-sounding
methodology names — describe the actual work in plain language.

**Expected output:** Complete resume saved to `output/{CompanyName}-{RoleTitle}/resume.md`

---

## Step 6a — ATS Score & Fix Loop (Hard Gate)

**Tool:** `mcp__claude_ai_ATS_Resume_Checker_Resume_Builder_-_ResumeNext__analyze_resume`
(ResumeNext). It scores the resume text, so this runs on `resume.md` BEFORE the PDF is built —
fix the text first, render the PDF once at the end.

**Skill:** `resume-ats-optimizer` (`.claude/skills/resume-ats-optimizer`). Invoke it with the Skill
tool every time the ATS check runs, in addition to ResumeNext. It is a second, independent read
on the same `resume.md`: formatting/parser problems, keyword match against the JD, and keyword
placement. Run it right after the first `analyze_resume` call (and again on the final `resume.md`
before the hand-off), then merge its findings with ResumeNext's into one flag list. Its findings
follow the same rules as ResumeNext's: every one is fixed or put to you, shown before/after
first, and never at the cost of honesty (from profile.md only).

**Pass condition: zero unresolved flags.** The score is never a reason to stop. 80/100 is only a
floor, not a pass: a resume at 90 with an open flag is NOT done. Every issue and every missing keyword the tool returns,
at any severity (urgent, important, optional), must be either fixed in `resume.md` or put to you
as a specific question. Never dismiss a flag as "minor", "odd" or "good enough".

**Show before fixing (non-negotiable):** Never edit `resume.md` in response to an ATS result
until you have seen the proposed fix. For each flag, print the flag, the exact before/after text
(or the question, if it cannot be fixed honestly), then wait for your go-ahead before editing.
This applies to every round, including re-scores and page-length trims.

**Loop (repeat until the tool returns no fixable flags; no round cap):**

1. **Score.** Call `analyze_resume` with:
   - `resume_text` — the complete contents of `resume.md` (not an excerpt)
   - `job_description` — the full JD text from the start of the workflow
   - `target_company` and `target_role` — from the inputs
2. **Second pass.** Invoke the `resume-ats-optimizer` skill on `resume.md` against the same JD.
   Combine its formatting, keyword-match, and placement findings with the ResumeNext issues.
3. **Report.** Print the score, letter grade, score by area, the issues to fix first, and the
   keyword coverage. Record the first-round score as the "before" score for Step 9.
4. **Classify every issue and keyword gap:**
   - **Auto-fixable** — formatting, headings, date consistency, length, and keywords that
     your profile.md honestly supports (use the JD's exact wording). Show you the proposed
     before/after, get a go-ahead, then edit `resume.md` and re-score.
   - **Needs You** — a missing keyword with no evidence in profile.md, a fix that would
     reframe a claim, or anything that conflicts with the Guardrails or the locked PDF format.
     **Stop and ask** with the specific question and options. Do not guess.
   - **Genuine gap** — not supportable; leave it out and carry it to the Step 9 summary.
5. **Repeat** from 1 after fixes until no issue remains that can be fixed. Re-score after every
   edit, including the page-length trims in Step 6b. Skipping a re-score is not allowed.
   If a flag is vague, treat every bullet that could trigger it as a suspect, rewrite them, and
   re-score until it clears.
6. **Ask, don't guess.** If you do not know how to fix a flag honestly, stop and ask before
   continuing. Lead with the specific flag, why you can't fix it alone, and 2-3 concrete options.
7. **Hand off.** Show you the final score, every flag that was fixed, and every flag still open
   with its status. Get a go-ahead before Step 6b. The application is not complete while any flag
   is unaddressed.

**Hard rules:**
- Never invent skills, metrics, or experience to raise the score. A lower honest score beats a
  higher fabricated one.
- Do not keyword-stuff. Terms must appear in a real bullet or the Skills section where the
  claim is true.
- The summary anti-template rule (Step 5e) and the AI/LLM tooling rule (Step 6) still apply.
- `analyze_resume` stores nothing. **Do NOT call `prepare_resume_editor` unless you explicitly
  ask for it** — it stores the resume text with an external service for 7 days and returns a
  private editor link.
- Do not save the report to a file; it is printed in Step 9 only (output folder stays at four
  files).

**Expected output:** A resume where every ATS flag is fixed or explicitly resolved by you, with
fixes applied to `resume.md` and confirmed genuine gaps noted. The score is reported, not used as
the finish line.

---

## Step 6b — Generate the Styled PDF (Always)

Every application gets a styled PDF in addition to the Markdown source. `resume.md` remains the
ATS-safe source of truth; `resume.pdf` is the human-facing deliverable and must always use the
house visual format below. Do not skip this step and do not improvise a different look.

**House format (locked):**

- Page size A4, 2cm margins
- Name: Liberation Sans (Arial fallback), bold, 18pt
- Section headers (Summary, Experience, Skills, Education, Projects): Liberation Sans, bold, 16pt
- Role/title lines within Experience: Liberation Sans, bold, 14pt
- Body text, bullets, contact line: Liberation Serif (Times New Roman fallback), regular, 12pt
- Skill category labels and other inline emphasis: Liberation Serif, bold, 12pt
- A horizontal rule appears after the contact line and after every major section's content
- Bulleted lists use a plain disc bullet

**Tool:** Write, then Bash

**Steps:**

1. Convert the finished `resume.md` into `output/{CompanyName}-{RoleTitle}/resume.html`, linking
   the shared stylesheet: `<link rel="stylesheet" href="../../workflows/resume-style.css">`.
   Use the semantic classes the stylesheet expects: `<h1 class="name">`, `<p class="contact">`,
   `<h2 class="section">`, `<h3 class="role">`, `<p class="skill-category">` /
   `<p class="skill-list">`, plain `<ul>/<li>` for bullets, `<hr>` between major sections.
   Do not invent new classes or inline styles — the shared CSS at `workflows/resume-style.css`
   is the single source of the visual format and must not be duplicated or forked per application.
2. Render it to PDF with headless Chrome:
   ```
   "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu \
     --no-pdf-header-footer \
     --print-to-pdf="output/{CompanyName}-{RoleTitle}/resume.pdf" \
     "file://$(pwd)/output/{CompanyName}-{RoleTitle}/resume.html"
   ```
3. Keep `resume.html` in the output folder alongside `resume.md` and the PDF — it is the
   PDF's source and makes later edits possible without rebuilding from scratch.
4. Render to `resume.pdf` — this is the file you upload to job portals.

If `workflows/resume-style.css` doesn't exist, stop and tell you rather than inventing a new
format from scratch.

5. **Check the PDF text layer** (the ATS scored `resume.md`, not the PDF). If `pdftotext` is
   available, run `pdftotext output/{CompanyName}-{RoleTitle}/resume.pdf -` and
   confirm that headings, dates, and bullets extract in reading order with no missing or garbled
   text. Report any mismatch; do not change the CSS to fix it.

**Expected output:** `resume.html` and `resume.pdf` saved next to `resume.md`,
visually matching the house format above.

---

## Step 7 — Write the Cover Letter

**Tool:** Write
**Output file:** `output/{CompanyName}-{RoleTitle}/cover-letter.md`

### Length
3–4 paragraphs. Roughly 250–350 words. Never more than one page.

### Structure

**Paragraph 1 — Who You Are (2–3 sentences)**
Open with you: years of experience (computed in Step 1a), the stack that matches the JD, and
where you work now. Then name the role being applied for. Keep it plain and factual. Company
research (Step 3) belongs in paragraph 3, not here.

Do NOT open with:
- "I am writing to express my interest in..."
- "I came across your job posting and..."
- "I am excited to apply for..."
- A line about what drew you to the company, its mission, or its product
- A claim about what you are "proudest of" or what kind of work you "like", unless it is a
  specific fact from profile.md

**Paragraph 2 — The Strongest Match (3–4 sentences)**
Pick the single most relevant project or experience from profile.md.
Describe what was built, what the challenge was, and what the outcome was.
Connect it explicitly to what this team is building or trying to solve.

**Paragraph 3 — Where Your Work Meets Theirs (2–3 sentences)**
Use the company research from Step 3, stated as a fact about them (e.g. how their team works),
followed straight away by what you have actually done that matches it. At least one sentence must
reference something from your research that a copy-paste template letter would not include. State
facts and evidence; do not say what you "like" or "appreciate" about the company or its users.

**Close (1 line)**
End with "Thank you for your time." and your name.

Where the Step 5j values map shows a strong value match, weave one into paragraph 2 or 3 with its
evidence. Do not list values.

### Tone rules

- Match the tone identified in Step 5g
- Write in first person (cover letter, unlike resume)
- Sound like a person writing to another person — not a template
- No hollow phrases: "passionate about", "hard worker", "team player", "results-driven",
  "detail-oriented", "dynamic", "proven track record"
- No filler sentences: "which is how I already work", "I also like that...", "what drew me to...",
  "the work I'm proudest of is the kind where...". Every sentence must carry a fact, a result
  or a named thing you built. If a sentence could be pasted into any other application, cut it.
- Read the letter out loud in your head. If it sounds stiff or robotic, rewrite it.
- The cover letter must not be a prose version of the resume. It should add context,
  personality, and company-specific reasoning that the resume cannot.

**Expected output:** Complete cover letter saved to `output/{CompanyName}-{RoleTitle}/cover-letter.md`

---

## Step 8 — Confirm Outputs Are Saved (Hard Gate)

**Tool:** Bash

This step is a hard gate, not a formality. Do not print the Step 9 summary or tell you the
application is complete until this check has actually been run and has passed. Run something
equivalent to:

```
for f in resume.md resume.html resume.pdf cover-letter.md; do
  path="output/{CompanyName}-{RoleTitle}/$f"
  [ -s "$path" ] || echo "MISSING OR EMPTY: $path"
done
```

Verify all four files exist **and are non-empty** at:
- `output/{CompanyName}-{RoleTitle}/resume.md`
- `output/{CompanyName}-{RoleTitle}/resume.html`
- `output/{CompanyName}-{RoleTitle}/resume.pdf`
- `output/{CompanyName}-{RoleTitle}/cover-letter.md`

Also confirm that Step 6a ran and that the last scoring round on the final `resume.md` left no
unaddressed flag. A score alone is not enough. If no score was recorded, or any flag is still
open, go back and run Step 6a.

If anything is missing or empty, go back and generate it before proceeding — a resume step that
silently produces 3 of 4 files is worse than one that visibly fails.

**Folder naming convention:**
- Format: `{CompanyName}-{RoleTitle}`
- Use Title Case, hyphens as word separator, no special characters or spaces
- Examples: `Microsoft-SeniorFrontendEngineer`, `Stripe-BackendEngineer`,
  `Acme-FullStackEngineer`

---

## Step 9 — Print the Application Summary

Print this to the terminal. This is not saved to a file — it is ephemeral output only.
The output/ folder should contain only the resume and cover letter.

```
========================================
JOB APPLICATION SUMMARY
========================================

ROLE:          [Job title] at [Company]
OUTPUT FOLDER: output/{CompanyName}-{RoleTitle}/

--- COMPANY BRIEF ---
[3–4 sentences from Step 3d]

--- GAP ANALYSIS SUMMARY ---
Overall fit: [Strong / Moderate / Weak]

STRONG MATCHES:
- [Skill or experience]: [Your evidence]

PARTIAL MATCHES:
- [Skill]: [How it was framed]

GENUINE GAPS:
- [Skill]: [Decision — omitted / reframed / acknowledged]

--- TAILORING DECISIONS ---
Lead project:       [Which project anchors the resume]
Resume framing:     [One-line summary of how you are positioned]
Cover letter hook:  [First sentence used]
Skills ordering:    [Which category leads]
Roles included:     [Which roles are shown vs compressed]

--- ATS SCORE (ResumeNext) ---
Score: [before] → [after] / 100 ([grade]), [N] rounds
Fixed:          [issues auto-fixed]
Decided by You:  [issues you answered, and how]
Still open:     [remaining issues / genuine keyword gaps]

--- ATS KEYWORDS EMBEDDED ---
[Flat comma-separated list of keywords woven into the resume]

--- VALUES MAP ---
[Company value] → [profile.md achievement used], or "no evidence"

--- WEAKEST 3 BULLETS: BEFORE / AFTER ---
The 3 bullets that changed most from their profile.md wording.
1. Before: [profile.md wording]
   After:  [resume wording]
2. ...
3. ...

--- OPEN METRIC QUESTIONS ---
[Bullets still without a number, and what you answered or declined]

========================================
Workflow complete. Files saved to output/{CompanyName}-{RoleTitle}/
========================================
```

---

## Guardrails (Always Active)

These rules apply throughout the entire workflow and override any other instruction:

1. **Never invent experience, metrics, or skills** not present in `resume/profile.md`.
2. **The cover letter must not be a prose resume.** It adds voice and company-specific context.
3. **Weak fit rule.** If more than 3 hard blockers exist in required skills, flag this
   and ask whether to proceed before writing any files.
4. **All output goes to output/ only.** Never save to any other directory. Every application
   produces `resume.md`, `resume.html`, `resume.pdf`, and `cover-letter.md` — the PDF step (6b)
   is mandatory, not optional, must always use `workflows/resume-style.css` unchanged, and
   Step 8's file-presence check is a hard gate that blocks declaring the application complete.
5. **Never use hollow phrases** in the cover letter. Hollow = claims without evidence.
6. **Never hardcode a years-of-experience number.** Compute it fresh every time from your
   career start date (see Step 1a and profile.md's years-of-experience rule).
7. **Never repeat the "[Title] with [N] years of experience building... Deep expertise in..."
   summary skeleton** across applications (see Step 5e's anti-template rule).
8. **Every ATS flag gets fixed or asked about, whatever the score.** Never finish on "above 80".
   **ATS fixes never override honesty.** Raising the ResumeNext score must never mean adding a
   skill, metric, or claim that is not in `resume/profile.md` (see Step 6a).
9. **`prepare_resume_editor` is opt-in only.** It stores the resume externally; call it only
   when you explicitly ask.
