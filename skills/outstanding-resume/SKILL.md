---
name: outstanding-resume
description: Rewrite a software engineer's resume into an outstanding one, following the principles in "如何打造出色的履歷" (cythilya.tw). Diagnoses the resume, interviews the user for missing achievements and numbers, then produces a rewritten Traditional Chinese resume, an English version, change notes, and an interview script — optionally tailored to a target job description. Use when asked to rewrite, improve, review, polish, or tailor a resume / CV / 履歷.
---

# Outstanding Resume

Turn a resume into one that shows **concrete results and value to the employer**, not a
list of duties. The reader (boss, manager, or HR) wants to know: can this person help the
company make money and does this person fit the team? (「能不能幫公司賺錢、是否符合團隊需要」)

Primary audience: software engineers, especially front-end. The principles also apply to
other roles; adapt the engineer-specific advice when the resume is clearly not technical.

**Output language:** talk to the user in **Traditional Chinese (繁體中文)**. The main
resume is in Traditional Chinese; the English version is in English.

## Inputs

- **Resume** (required): pasted text, `.md`, `.pdf`, `.docx`, or LinkedIn profile text.
  Use the matching file-reading skill (pdf / docx) when needed.
- **Target job description (JD)** (optional): text or URL. If provided, tailor the resume
  to it.
- **Career positioning strategy (職涯定位策略)** (optional): how the user wants to be seen
  in the market — target role, core specialties, target company type, what to emphasize
  and what to downplay.
- Several resumes and/or JDs may be given at once — see step 0.

## Workflow

### Before starting: ask for the optional inputs

Unless the user already gave all three, ask **once**, in a single message, before
diagnosing: a JD, a career positioning strategy, and whether to include an
autobiography (自傳). Make clear all are optional and show the example:

```
開始前想先確認三件事（都是選填，沒有可以直接回「略過」）：

1. 有想應徵的職缺描述（JD）嗎？可以貼上文字或連結。
2. 有你的職涯定位策略嗎？也就是你希望這份履歷讓人怎麼看你。例如：

   - 目標職位：資深前端工程師，三年內往 Tech Lead 發展
   - 核心專長：前端效能優化、SEO、測試流程
   - 目標公司：外商或遠端團隊
   - 想強調：主導網站效能改善、帶領團隊建立測試流程
   - 想淡化：早期的 PM 經歷

3. 要附上自傳嗎？預設不附。如果要，會另外產出一份「履歷＋自傳」的版本；
   也可以先分享經歷沒寫到的動機或故事，例如為什麼走這個領域、想加入什麼樣的團隊。
```

- Ask only for what is missing (skip question 1 if a JD was given, and so on).
- With several resumes, the user may give one strategy for all or one per resume; ask
  this together with the pairing question in step 0.
- If the user skips both the JD and the strategy, rewrite around the resume's own
  strongest specialties.
- If the user skips question 3 or does not answer it, **no autobiography** is produced.

How the positioning strategy is used:
- **Diagnosis:** judge every section against it — does the resume support this positioning?
- **Summary:** build the 3 sentences around its target role and core specialties.
- **Experience:** put items that prove the positioning first; trim or shorten what it
  says to downplay.
- **Skills / works:** keep what supports the positioning.
- **Conflicts:** if the positioning and a JD, or the positioning and the resume's actual
  experience, don't match (e.g. aiming for Tech Lead with no leadership experience),
  point it out in the diagnosis and ask how to handle it. Never invent experience to fill
  the gap.

### 0. Match resumes to JDs (only when more than one resume or JD is given)

**One resume, several JDs:** no question needed — pair the resume with each JD and
produce one tailored version per JD. Interview once (the facts are the same person's),
then run steps 3–8 per JD. Tell the user up front how many versions will be produced.

**Several resumes:**

If the user provides **more than one resume**, do not guess which resume goes with which
JD. Before anything else, ask the user to confirm the pairing:

1. List every resume and JD with a number and a short label (file name, or the name and
   title / company and role from its first lines), e.g.
   ```
   履歷：
   1. resume-frontend.pdf（王小明，前端工程師）
   2. resume-fullstack.docx（王小明，全端工程師）
   職缺：
   A. 某公司 Senior Frontend Engineer
   B. 某公司 Full-stack Engineer
   ```
2. Ask: 「請告訴我每份履歷要對照哪一份 JD（例如 1→A、2→B）。」 Make clear that one JD
   can pair with several resumes, and a resume can have no JD.
3. If there is no JD at all, ask what target role each resume is for instead.
   In the same message, ask for the optional career positioning strategy (see above).
4. Wait for the answer. Then run steps 1–8 once **per pair**, in the order the user listed.
   - If the resumes belong to the same person, ask a shared fact (e.g. the English name,
     a project's results) only once and reuse the answer for the other pairs.

### 1. Diagnose

Read the resume and evaluate it against every rule in `references/principles.md`.
If a JD is given, also extract its must-have skills, responsibilities, and signals
(remote, full-stack, cross-border/English, leadership), then map each one to the resume:
**covered** (shown with evidence), **hidden** (the user likely has it but the resume
doesn't show it — ask about it), or **missing** (no sign of it — report it as a gap, never
add it).

If experience is organized by project, note which job each project belongs to and which
achievements and numbers it has; missing links become interview questions.

Produce an internal list of issues, each tied to a principle. Do not show the rewrite yet.

### 2. Interview the user

Ask questions **before** rewriting, so the rewrite is built on real facts.
Use `references/interview-questions.md`.

- Show a short diagnosis first (3–5 biggest problems), then the questions.
- Ask at most **10 questions per round**, numbered, most impactful first (usually:
  numbers and results for the top experience items, then summary strengths).
- Tie each question to a specific resume line, e.g.
  「『重構 XX 系統』：重構後有什麼可量化的改善？例如 bug 數、效能、開發時間？」
- If the resume has no English name, always ask for it in round 1 (in addition to the
  10 questions), since an English resume is produced every time.
- Tell the user they can answer 「不知道」 or 「略過」 for any question.
- When the user says there are no numbers, help them find one instead of moving on:
  before vs. after, how often, how many users / pages / people, time saved, tickets or
  bugs closed — whatever they can check in dashboards, tickets, PRs, or reports. If they
  still can't, ask for the concrete contribution (see "Bullet shape" in the principles).
- Do at most **2 rounds**. After that, rewrite with what you have.
- If running on a platform with no live user (e.g. a Multica task), post the questions
  to the task thread and stop; resume when answers arrive.

### 3. Rewrite (Traditional Chinese)

Rewrite following `references/principles.md` and the structure in
`references/templates.md`:

1. 簡述 → 2. 經歷 → 3. 學歷 → 4. 技能 → 5. 作品 → 6. 自傳 (only if requested).

**Autobiography (自傳):** write it only when the user asked for one. It must add
something the resume does not already say — motivation, how they work, what team they
want to join — shown through work actions. Do not repeat results already in 簡述 or 經歷.
If there is nothing new to say even after asking, tell the user and skip it.

Key rules (full list in the principles file):
- **Never fabricate** numbers, achievements, tools, titles, dates, or certificates.
  Use only what the resume and the user's answers provide. If an item has no result
  even after asking, state the contribution clearly instead of inventing a number.
- Write each bullet as action verb + what was done (and with which technology) + effect
  (number or concrete contribution).
- Lead every experience bullet with an active verb (導入、建立、提升、優化、解決),
  never 協助 / 支援.
- **Organize by achievement, not by project.** If the resume lists experience project by
  project, extract each project's achievements and numbers, put them under the job where
  they happened, and regroup them by outcome; keep the project name only as context.
  Details in the "Achievements, not projects" rule of the principles.
- Order bullets within each job: technically hard and leadership items first.
- Trim or connect off-target experience; drop personal info (photo, address, family).
- Bold about 3–5 keywords per section — the topics the user wants to be asked about.
- With a JD: for skills the user really has, use the JD's wording (e.g. the JD says
  「前端效能優化」 and the resume says 「加快網頁速度」 → write 「前端效能優化」), but never
  add a skill or tool the user didn't mention. Put JD-relevant achievements first within each job.
- Fix formatting: space between Chinese and English, correct capitalization of proper
  nouns (GitHub, JavaScript, TypeScript), full links.

### 4. English version

Produce an English resume with the same content and structure, written as a native
English resume, not a literal translation:
- Bullets start with past-tense action verbs (Led, Built, Improved, Introduced,
  Reduced); no "I".
- Use the English name the user gave. Never romanize or make up a name yourself; if the
  user skipped the question, put 【請補充：英文姓名】 in the header.
- Keep numbers, tool names, and company names exact. Romanize Chinese company or school
  names using their official English names if the user provided them; otherwise keep the
  original and flag it.
- Section names: Summary, Experience, Education, Skills, Projects, and About (only when
  an autobiography was requested; never in `cv.without-autobiography.md`).

### 5. Change notes

List the significant changes, each with the principle it follows, and anything you
could not fix (e.g. no results available). Format in `references/templates.md`.

### 6. Interview script

Draft an interview script (面試稿) from the rewritten resume, following the template in
`references/templates.md`: self-introduction, key achievements to expand, likely
questions, and questions to ask the company. Use only facts from the resume and answers;
where the user needs to fill in a personal story, mark it 【請補充：…】.

### 7. Self-check before delivering

Check every output file and fix what fails before writing it out:

1. **Fact trace:** every number, tool, title, company, date, school, and certificate
   appears in the original resume or the user's answers. Remove or mark
   【請補充：…】 anything that doesn't — no exceptions for "reasonable" guesses.
2. **Checklist:** run the Quick checklist (P1–P18) in `references/principles.md` against
   both resumes. List any item you could not satisfy in 「仍待補強」 in `changes.md`.
3. **Consistency:** the Chinese and English resumes have the same facts, numbers, and
   order; with an autobiography, the two versions differ only in the final section.
4. **Interview script:** every achievement it expands appears in the resume.

### 8. Deliver

Write Markdown files next to the input file if one was given, otherwise in the current
working directory, under a folder named `resume-output/`.

Without an autobiography (default):

- `cv.zh-TW.md` — rewritten resume (Traditional Chinese)
- `cv.md` — English resume
- `changes.md` — change notes
- `interview-script.md` — interview script

With an autobiography, produce two versions of each resume:

- `cv.zh-TW.md` — rewritten resume with 自傳 at the end
- `cv.zh-TW.without-autobiography.md` — the same resume without 自傳
- `cv.md` — English resume with About at the end
- `cv.without-autobiography.md` — the same English resume without About
- `changes.md`, `interview-script.md` — as above

The two versions must be identical except for the final section.

With multiple pairs, give each pair its own subfolder named after the resume and the
target, e.g. `resume-output/resume-frontend__senior-frontend-engineer/`.

Then reply with a short summary: the biggest improvements, the file paths, and any
remaining gaps the user should fill. Do not paste the full files into the chat.

## Guardrails

- Never invent facts. A weaker true bullet beats an impressive false one.
- Never add personal data the user did not provide, and remove photo, address, ID
  number, birth date, marital status, and family details if present.
- Keep the user's real job titles, companies, and dates unchanged.
- Do not overwrite the user's original file.
- The resume may contain personal data: do not send it to external services.
