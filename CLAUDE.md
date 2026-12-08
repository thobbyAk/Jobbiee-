## Project Context

**jobbiee!**: A Claude Code agent that produces tailored job application materials (resume + cover letter) from a job description and company URL.

---

## How to Run a Job Application

1. **You provide:** a job description (text or URL) + a company URL
2. **Claude reads:** `workflows/job-application-workflow.md` and follows every step exactly
3. **Output is saved to:** `output/{CompanyName}-{RoleTitle}/`
   - `resume.md` — ATS-safe Markdown source
   - `resume.html` — styled HTML built from `workflows/resume-style.css` (PDF source)
   - `resume.pdf` — styled PDF, always generated, house format locked (see workflow Step 6b)
   - `cover-letter.md` — only if requested

**ATS gate:** After writing `resume.md`, the workflow (Step 6a) scores it against the job description with the ResumeNext `analyze_resume` MCP tool. Every flag it returns (any severity, any score) must be fixed or put to you as a question; 80/100 is a floor, not a pass. Before editing `resume.md` for any flag, Claude should show you the proposed before/after and wait for your go-ahead. Only then is the PDF built. `prepare_resume_editor` is never called unless you ask, because it stores the resume externally.

---

## Master Profile

All of your experience, skills, education, and honest self-assessment is in `resume/profile.md`.

- **Use `resume/profile.md` as the source of truth.** Do not use the PDF.
- Do not invent experience, skills, or metrics that are not in that file.
- The profile includes a Strength Signals section — read it before gap analysis.

---

## Rules

- Ask clarifying questions before starting a complex task
- Show your plan before executing
- Follow `workflows/job-application-workflow.md` step by step — do not skip steps
- Keep the resume and cover letter precise and natural-sounding
- Save all output files to the `output/` folder, one subfolder per application
- Never invent skills or metrics — only use what is in `resume/profile.md`
- Resume: 2-page max, ATS-friendly markdown, plus an always-generated styled PDF in the locked house format (see `workflows/resume-style.css` and workflow Step 6b)
- Cover letter: specific, human-sounding, 250–350 words, never a template

---

## Project Structure

```
resume/
  profile.md                        ← master profile (use this, not the PDF)

workflows/
  job-application-workflow.md       ← 9-step recipe Claude follows
  resume-style.css                  ← locked house visual format for the PDF, do not fork per app

output/
  {CompanyName}-{RoleTitle}/
    resume.md
    resume.html
    resume.pdf
    cover-letter.md
```

---

## Experience Lineup Rules

**How multiple roles appear on a resume depends on the job posting.** The default rule:

- **Lead with the most recent/relevant role**, followed by older roles
- **Never invent concurrent roles** — if you held two jobs at the same time, be explicit about the dates
- **For roles that ended**, always use past tense with the end date
- **Compress or omit older roles** as the page limit and job relevance require

**Before writing the resume, do a gap analysis:**
1. Read the job description carefully
2. Compare against your Strength Signals in `resume/profile.md`
3. Classify each key requirement as: strong match, partial match, or gap
4. If there are too many hard blockers, ask the user whether to continue

---

## Default Output Folder Naming

Each application gets its own folder:

```
output/{CompanyName}-{RoleTitle}/
```

**Examples:**
- `output/Microsoft-SeniorSoftwareEngineer/`
- `output/Stripe-BackendEngineer/`
- `output/Acme-FullStackEngineer/`

---

## Tailoring Strategy

**The goal:** Highlight the parts of the user's experience that best match the job posting, without inventing anything.

**How to do it:**
1. Keep roles in reverse chronological order (most recent first)
2. Lead the summary with the most job-relevant part of the user's background
3. Choose the strongest 4–5 bullets from each role (not all bullets go on every resume)
4. Use the job posting's own language when it's truthful (e.g., if they say "real-time systems," and you built one, say so)
5. If a skill is in your profile but not in the job posting, consider whether it still belongs (usually no)

**What NOT to do:**
- Do not invent skills or experience not in `resume/profile.md`
- Do not describe roles as concurrent if they weren't
- Do not add metrics that aren't on record
- Do not make the summary a template — vary the opening by job

---

## ATS Scoring & Fixes

After writing the resume:

1. Run it through the ResumeNext MCP tool (workflow Step 6a)
2. For every flag (keyword miss, format issue, etc.):
   - Show the user the before/after text
   - Explain why the fix matters
   - Wait for the user's go-ahead before saving
3. Keep iterating until you hit 80/100 (or the user is satisfied)
4. Document the final score in the output summary

---

## PDF Generation

The PDF is always generated from `resume.html` using the locked styling in `workflows/resume-style.css`.

**Rules:**
- Never fork the CSS per application
- Font, color, spacing, and layout must be identical across all job applications
- The PDF name is always: `resume.pdf` (not company-specific)
- Verify the PDF renders correctly before marking the application as complete

---

## Cover Letter (If Requested)

If the user asks for a cover letter:

1. Write it in `cover-letter.md` (Markdown)
2. Keep it **specific to the company and role** — never a template
3. Length: 250–350 words
4. Tone: Human, conversational, not formal
5. Structure:
   - Opening: Why you're interested in this role/company (1–2 sentences)
   - Body: 2–3 concrete examples of how your experience matches the role
   - Closing: A call to action or expression of enthusiasm

---

## Guardrails (Never Skip)

1. **No fabrication.** Lower honest ATS score beats higher fabricated one.
2. **Years of experience is computed from the career start date**, never hardcoded.
3. **Resume summaries must not repeat one fixed template** across applications.
4. **AI/agentic tooling goes in Skills only** — not an Experience bullet unless it's a quantified result.
5. **ATS score is a floor, not a finish line** — every flag is addressed.
6. **`prepare_resume_editor` is never called** unless the user explicitly asks, because it stores the resume with an external service.
7. **All output goes to `output/` only**, one folder per application.
8. **Ask clarifying questions** before starting if the job posting is ambiguous or the user's fit is unclear.
9. **Show your plan before executing** — outline the gap analysis, tailoring strategy, and expected output format.
10. **Wait for user approval** before making ATS fixes or generating the PDF.

---

## Workflow Checklist

For every job application, follow this sequence (from `workflows/job-application-workflow.md`):

- [ ] Step 1: Confirm job description + company URL
- [ ] Step 2: Profile & gaps analysis
- [ ] Step 3: Company research
- [ ] Step 4: Honest gap mapping
- [ ] Step 5: Resume writing (tailored)
- [ ] Step 6a: ATS scoring & fixes (with user approval)
- [ ] Step 6b: PDF generation
- [ ] Step 7: Cover letter (if requested)
- [ ] Step 8: Summary & outcome

---

## Privacy & Personal Data

- `resume/profile.md` contains your personal details (contact info, work history)
- `output/` folders contain generated resumes and cover letters with your PII
- If pushing this repo to a public platform, keep it private or add `resume/` and `output/` to `.gitignore`

---

## Common Tweaks & Customization

If you want to customize the agent's behavior:

**Add new sections to your profile:**
- Add a "Certifications" section if you have role-specific certs
- Add a "Languages" section if relevant
- Add "Availability" or "Visa" info if important for your applications

**Modify the workflow:**
- Edit `workflows/job-application-workflow.md` to change how Claude generates resumes
- Change the ATS scoring threshold (default: 80/100)
- Add or remove steps as needed

**Adjust PDF styling:**
- Edit `workflows/resume-style.css` to change fonts, colors, margins, or line-spacing
- Apply the same changes to all future resumes (no per-job forks)

---

**Last updated:** December 2026
