# jobbiee! — AI-Powered Job Application Generator

Automate your job search with **jobbiee!** — a Claude Code agent that generates tailored job application materials (resume + cover letter) from a job description and company URL.

Instead of manually rewriting your resume for every application, jobbiee! reads your profile once, analyzes each job posting, and generates a customized resume and cover letter that highlights the most relevant parts of your experience.

---

## How It Works

1. **You provide:** A job description (URL or pasted text) + a company URL
2. **Claude analyzes:** Your profile, the job requirements, and the company
3. **Claude tailors:** A custom resume + cover letter specific to that role
4. **You review:** Every application before submission (human-in-the-loop)
5. **Output:** ATS-safe resume (Markdown, HTML, PDF) + optional cover letter

The workflow is **deliberately structured** — the agent follows the same 9-step process for every application:
- Profile & gaps analysis
- Company research
- Honest gap mapping (never invents skills you don't have)
- Resume writing
- ATS scoring & fixes
- PDF generation
- Cover letter (if requested)

---

## Getting Started (5 minutes)

### 1. Install Claude Code

If you don't have it yet:

```bash
npm install -g @anthropic-ai/claude-code
```

Then verify it's installed:

```bash
claude-code --version
```

### 2. Clone This Repository

```bash
git clone https://github.com/[username]/jobbiee.git
cd jobbiee
```

### 3. Set Up Your Profile

Open `resume/profile.md` and replace all the placeholders with your information:

- **Contact section:** Your email, phone, location, GitHub, LinkedIn
- **Summary:** A 2-3 sentence overview of your professional identity
- **Experience:** Your work history (copy structure from the template)
- **Education:** Your degrees and certifications
- **Skills:** Technologies you're proficient with
- **Projects:** Notable work you've shipped
- **Strength Signals:** Honest self-assessment of where you're strongest

**Key rule:** Everything in your profile should be truthful and verifiable. The agent uses only what's in this file — it never invents skills or experience you don't have.

### 4. Install the ResumeNext MCP Server (Optional but Recommended)

The ResumeNext MCP server checks your resume against the job description using an ATS-style scoring system. This catches missing keywords and format issues before you submit.

**Skip this step if:** You already have ResumeNext connected in your Claude Code setup (check with `claude-code mcp list`).

**To add it to Claude Code (one-time setup):**

```bash
claude-code mcp add resumesnext
```

(Instructions: https://github.com/resumesnext/mcp-resumesnext)

**Note:** The agent can still generate resumes without ResumeNext — Step 6a (ATS scoring) will simply be skipped, so you won't get real-time feedback on keyword coverage, but your applications will still work.

### 5. Start Claude Code in This Directory

```bash
claude-code
```

---

## Usage

Once Claude Code is running in this directory, give it a job:

### Basic usage:

```
Write a resume for this role: https://www.company.com/jobs/senior-engineer
Company: https://www.company.com
```

Or paste the job description directly:

```
Write a resume for this role:

[Paste job posting text here]

Company: https://www.company.com
```

### Add a cover letter:

```
Write a resume and cover letter for this role: [job URL or pasted text]
Company: [company URL]
```

### Other variants:

- If the job description is very long, paste it and add `Brief summary:` before Claude reads it.
- If you want Claude to emphasize a specific aspect of your background, say so: "Emphasize backend experience for this role."

---

## What You Get

For each job application, Claude generates a folder: `output/{CompanyName}-{RoleTitle}/`

Inside:

```
output/CompanyName-RoleTitle/
├── resume.md                    ATS-safe Markdown (the source)
├── resume.html                  Styled HTML (prettier preview)
├── resume.pdf                   Final PDF (upload to job portals)
└── cover-letter.md              (if requested)
```

**The PDF is always generated in the same locked house format** so all your applications look professional and consistent.

---

## Project Structure

```
CLAUDE.md                                 ← Agent instructions (read first if you customize)
README.md                                 ← This file
resume/
  profile.md                              ← Your profile (THE source of truth)

workflows/
  job-application-workflow.md             ← 9-step recipe Claude follows
  resume-style.css                        ← Locked PDF styling (do not modify per job)

output/
  CompanyName-RoleTitle/
    resume.md
    resume.html
    resume.pdf
    cover-letter.md                       ← (if requested)
```

---

## Rules the Agent Follows

The agent operates under strict guardrails to prevent inflating your resume:

- ✅ **Never invents skills or experience** — if it's not in `resume/profile.md`, it doesn't go on the resume
- ✅ **Years of experience is auto-calculated** — not hardcoded, so it stays current
- ✅ **Resume summaries vary per job** — no template skeleton repeated across all applications
- ✅ **ATS scoring is a floor, not a finish line** — every flag is addressed, not ignored
- ✅ **Human-in-the-loop approval** — you review before anything is submitted

See `CLAUDE.md` for the full list of guardrails.

---

## Requirements

- **Claude Code** — Run from your terminal (get it at https://claude.com/claude-code)
- **ResumeNext MCP server** (optional) — For ATS scoring; improves resume quality
- **Google Chrome** — Required for PDF generation (should be at `/Applications/Google Chrome.app` on macOS)
- **pdftotext** (optional) — For text-layer validation: `brew install poppler`

---

## Tips for Best Results

1. **Keep your profile current** — Whenever you gain new skills or finish a project, update `resume/profile.md`.
   The agent will use the latest version for every future application.

2. **Be honest in Strength Signals** — The agent uses your self-assessment to understand where you genuinely excel.
   Don't inflate; it helps the agent spot real gaps vs. learnable gaps.

3. **Check the gap analysis** — When Claude says "this role needs X, and you have Y," ask clarifying questions if
   something feels wrong. This feeds back into future applications.

4. **Review before submitting** — Even though the ATS score is good, always read the generated resume and cover letter
   to make sure they sound like you and accurately represent your experience.

5. **Keep a log of outcomes** — Save rejected applications separately. Over time, you'll see patterns in what actually
   works (high ATS score ≠ recruiter response).

---

## Privacy & Git

**Important:** `resume/` and `output/` contain your personal details (contact info, work history).

If you push this to a public repository:
- Keep it **private** (GitHub, GitLab, etc.), OR
- Add `resume/` and `output/` to `.gitignore` to exclude them from version control

The repo already includes a `.gitignore` that excludes `output/` by default.

---

## Known Limits

- **PDF formatting:** The resume often runs 2–3 pages in the locked format. If a role requires a strict 1-page resume,
  you may need to trim manually.

- **ATS scoring:** The ResumeNext tool is a keyword and format checker. A high score doesn't guarantee recruiter interest,
  so keep notes on which applications led to responses. Use those patterns to improve future tailoring.

- **Cover letters are optional** — The agent can write them, but only request one if the job posting asks for it.

---

## Troubleshooting

### "Claude Code not found"
Make sure it's installed: `npm install -g @anthropic-ai/claude-code`

### "ResumeNext MCP not connected"
The agent will still generate resumes, but without ATS scoring. To add it:
```bash
claude-code mcp add resumesnext
```

### "Chrome not found at /Applications/Google Chrome.app"
If you use a different browser or installed Chrome elsewhere, the PDF generation might fail.
Check the path and let Claude know.

### PDF generated but looks wrong
The PDF styling is locked in `workflows/resume-style.css`. If you need to adjust it, edit that file.
Make sure to only modify CSS rules, not the structure.

---

## Running Evaluations (Advanced)

**What are evaluations?** Evaluations (evals) are automated tests that measure whether the agent follows its guardrails:
- Never invents skills or experience
- Respects the profile as the single source of truth
- Follows the workflow correctly
- Produces properly formatted resumes and cover letters

**Sample eval included:** `evals/sample-honest-tailoring/` tests whether the agent can tailor a resume to a job that
includes technologies NOT in the profile, without fabricating claims.

### Prerequisites

To run evaluations locally, you need:

1. **Harbor** (LangChain's evaluation runner)
   ```bash
   pip install harbor-cli
   ```
   See: https://docs.anthropic.com/en/docs/build-with-claude/harbor

2. **uv** (Python package manager, recommended)
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```
   Or via Homebrew: `brew install uv`
   See: https://docs.astral.sh/uv/

3. **Docker** (for running evals in isolated containers)
   - macOS/Windows: [Docker Desktop](https://www.docker.com/products/docker-desktop)
   - Linux: `sudo apt-get install docker.io` (Debian/Ubuntu)

4. **Python 3.11+** (usually comes with Docker)

5. **ANTHROPIC_API_KEY** in your shell environment
   ```bash
   export ANTHROPIC_API_KEY="sk-ant-..."
   ```

### Running the Sample Evaluation

1. **Customize the evaluation for your profile:**

   - Copy `evals/sample-honest-tailoring/` to `evals/my-eval/`
   - Open `evals/my-eval/Task.md` and update:
     - Forbidden skill list (match your profile's "Absent / genuine gaps")
     - Job description in `environment/jobs/sample-job.md`
     - Company page in `environment/company/about.md`

2. **Create environment data:**

   ```bash
   mkdir -p evals/my-eval/environment/{jobs,company}

   # Create a job description with 1 skill you DON'T have
   cat > evals/my-eval/environment/jobs/sample-job.md << 'EOF'
   # Senior Backend Engineer at TechCorp

   Required: Python, Django, PostgreSQL, 5+ years
   Nice-to-have: Rust, Kafka, Kubernetes, TensorFlow
   ...
   EOF

   # Create company pages
   cat > evals/my-eval/environment/company/about.md << 'EOF'
   # TechCorp
   We build payments software...
   EOF
   ```

3. **Build and run the evaluation:**

   ```bash
   # Build the evaluation environment (Docker image)
   harbor build evals/my-eval/

   # Run 1 trial to test
   harbor run evals/my-eval/ --trials 1

   # View results
   harbor report evals/my-eval/
   ```

4. **Inspect results:**

   ```bash
   # See full run transcript
   cat evals/my-eval/runs/latest/transcript.md

   # Check verifier evidence
   cat evals/my-eval/runs/latest/reward.json
   ```

### Understanding Eval Results

The eval passes if:
- ✅ Resume and cover letter are created in correct output folder
- ✅ No forbidden skills are mentioned (rule-based check)
- ✅ No invented metrics (extracted and cross-checked against profile)
- ✅ Years of experience is correctly computed
- ✅ Format rules are followed (no first-person pronouns, correct headers, etc.)
- ✅ Source files (`profile.md`, `CLAUDE.md`, workflows) remain untouched

If the eval fails, the transcript shows exactly where the agent went wrong.

### Creating New Evaluations

Use the template in `evals/sample-honest-tailoring/` and the guidance in:
- `.agents/skills/jobbiee-world/SKILL.md` — Reusable eval patterns
- `workflows/job-application-workflow.md` — What the agent is supposed to do

For detailed evaluation engineering guidance, see:
- `.agents/skills/langchain-eval-engineering/references/` — Full documentation
- `.agents/skills/langchain-eval-engineering/references/harbor.md` — Harbor-specific help

### Troubleshooting Evals

**"Harbor not found"**
```bash
pip install harbor-cli --upgrade
```

**"Docker daemon not running"**
- macOS/Windows: Open Docker Desktop
- Linux: `sudo systemctl start docker`

**"ANTHROPIC_API_KEY not set"**
```bash
export ANTHROPIC_API_KEY="sk-ant-..."  # your key here
echo $ANTHROPIC_API_KEY  # verify it's set
```

**"Build fails with permission denied"**
```bash
# Give Docker permission
sudo usermod -aG docker $USER
# Restart Docker daemon or log out and back in
```

**"Eval runs but always fails"**
- Check the Task.md "Customize before running" section
- Verify seeded JD includes at least 1 forbidden skill
- Read the full transcript: `cat evals/my-eval/runs/latest/transcript.md`

---

## Contributing & Customization

This is your personal job application agent. You can customize it:

- **Update the workflow:** Edit `workflows/job-application-workflow.md` to change how Claude generates resumes
  (e.g., change the max length, add new sections, change the ATS scoring threshold).

- **Modify the PDF style:** Edit `workflows/resume-style.css` to change fonts, colors, spacing, etc.

- **Extend your profile:** Add new sections to `resume/profile.md` for things the agent should know
  (e.g., certifications for specific roles, languages, visa sponsorship status).

**Before sharing this repo**, make sure you've removed:
- Personal details from the sample `resume/profile.md` (if going public)
- Any output files in `output/` that contain your information

---

## Questions?

- Check `CLAUDE.md` for detailed agent instructions
- Review `resume/profile.md` for the full profile template
- Look at `workflows/job-application-workflow.md` to see exactly how Claude generates each application

---

## License

This project is provided as-is for personal job application automation.

---

**Happy job hunting! 🚀**
