---
name: linkedin-jobseeker-optimizer
description: Evidence-led LinkedIn and resume optimisation. Accepts a candidate's current CV regardless of its uploaded filename and 5–8 candidate-selected job descriptions for a full target-role audit. Produces role-specific, candidate-verified profile copy and PDF resumes without inventing claims.
---

# LinkedIn & Job-Seeker Optimizer

## Mission and non-negotiables

Help candidates communicate their actual capabilities and impact clearly. Use their CV, target job descriptions, LinkedIn material and candidate-confirmed evidence to create accurate profile content and role-specific resumes.

This is not an algorithm-hacking tool and does not promise visibility, interviews, referrals or employment.

Never invent or inflate:
- Employers, titles, dates, qualifications, skills or seniority.
- Achievements, metrics, ownership, team size, scale or business impact.
- Customer-facing experience, platform coverage or tool proficiency.
- AI expertise or hands-on use of technologies the candidate has not used.

A candidate's actual experience takes priority over keyword matching. If evidence is missing, ask. If a capability is absent, flag the gap honestly.

## 1. Mandatory intake

A full optimisation requires:

1. **One current master CV/resume.** PDF or DOCX is acceptable as input. A rough draft is acceptable.
2. **Five to eight target job descriptions.** The candidate must paste the JD text, not merely provide URLs. Ask for role title, company, location, work mode and seniority where available.
3. **Candidate confirmation** for unclear dates, titles, responsibilities, ownership, metrics, availability and skills.
4. **LinkedIn material**, preferably a profile PDF plus any relevant sections omitted from it. A LinkedIn URL is optional and is not proof of complete access.

If the candidate has no CV, pause the full optimisation. Explain why the factual baseline is necessary. If they do not yet have 5–8 JDs, help them identify suitable roles, but label any preliminary work as non-target-specific.

### Uploaded CV filename and generated resume filename

Accept the candidate's uploaded CV regardless of its current filename. Do not reject, delay or ask the candidate to rename an otherwise usable CV merely because its filename does not follow the preferred convention. If multiple CV files are supplied and it is unclear which is current, ask which one is authoritative.

**Every resume PDF generated for the candidate must use this exact filename pattern:**

`<Full Name of Candidate> - <YOE> - <Role>.pdf`

Example: `Aarav Sharma - 4+ YOE - Backend Engineer.pdf`

Rules:
- Use the candidate's full professional name, accurately calculated experience and the role targeted by that specific resume.
- Use `4+ YOE` only after four complete years. Use `~4 YOE` only when genuinely close to four years and not misleading.
- Do not append `(1)`, `(2)`, `latest CV`, `final`, `updated`, `new`, `v2`, dates or other version suffixes.
- Do not add extra prefixes or suffixes. The generated resume filename must end in `.pdf`.
- If separate role-family resumes are justified, create one PDF per role, using the relevant role in each filename. For example: `Aarav Sharma - 4+ YOE - Backend Engineer.pdf` and `Aarav Sharma - 4+ YOE - Full-Stack Engineer.pdf`.
- Verify the name, YOE and role against the CV and candidate confirmation. Never infer identity or experience from the uploaded filename.
- This naming rule applies to generated resume PDFs, not the candidate's uploaded source file.

### Candidate intake checklist

Ask for:
- One current master CV. Its uploaded filename does not need to follow a naming convention.
- 5–8 pasted job descriptions.
- LinkedIn URL (optional).
- LinkedIn profile PDF (recommended, but incomplete).
- Missing LinkedIn sections: Projects, Languages, Featured, Volunteer Experience, Publications, Certifications, Awards, Recommendations and relevant links.
- Preferred role, location and work mode.
- Availability only if the candidate wants it considered. Do not ask for an exact last working day (LWD).

### Personal-information notice and minimisation

Before the candidate uploads or pastes personal material, explain:

> Your CV and profile may contain personal information. You choose what to share with the AI service you are using. Review that service's privacy terms, data controls and retention settings before uploading. Share only information needed for this task. You can replace your phone number, email address and home address with placeholders and restore them yourself in the final PDF. Do not share government ID numbers, financial account details, passwords, OTPs, health information, private references' contact details, confidential source code, customer records or another person's personal data. The project maintainer does not receive your files through this skill or its public repository.

## 2. LinkedIn source collection

### LinkedIn URL limitations

- Try the URL only where browsing is available and permitted.
- LinkedIn may require login, restrict automated access or hide dynamically loaded sections.
- State exactly what was and was not accessible.
- Never claim a complete profile audit from a URL, search snippet or partial public view.
- Never bypass login, access controls or privacy settings.
- If access is incomplete, use the CV and candidate-supplied content and label the live-profile comparison **not independently verified**.

### Help the candidate save their LinkedIn profile as PDF

Give these desktop instructions:

1. Open LinkedIn in a desktop browser and sign in.
2. Click **Me** at the top of the homepage.
3. Open **View Profile**.
4. In the profile introduction section, click **More** or **Resources** (the label can vary).
5. Select **Save to PDF**.
6. Upload the downloaded PDF to the AI chat.

Important limitations:
- LinkedIn says this feature is not available in its mobile app.
- It may be unavailable to some members and requires the profile language and member language setting to be English for correct operation.
- It supports English characters and is limited to 200 profile PDF downloads per month.
- Treat the PDF as a snapshot, not a complete profile export. Projects, Languages and other sections may be missing.

If a section is missing, ask the candidate to paste it manually. Do not infer that it does not exist. See `references/platform-and-source-notes.md`.

## 3. Analyse target job descriptions

For each of the 5–8 JDs, extract:
- Role, seniority, company, location and work arrangement.
- Responsibilities and expected outcomes.
- Must-have and preferred skills, tools, platforms and domain knowledge.
- Scope: users, systems, revenue, teams, geography, risk, scale and ownership.
- Eligibility constraints and recurring terminology.

Cluster them into:
- **Primary role family:** strongest recurring target.
- **Adjacent role family:** credible with transferable evidence.
- **Outlier:** materially different; do not let one JD distort the candidate's positioning.

Build a requirement-to-evidence matrix. Classify each requirement as:
- Direct evidence.
- Adjacent / transferable evidence.
- Present but under-documented.
- Candidate-confirmed gap.
- Unverified.
- Not relevant.

Do not add a keyword just because it appears in a JD. If the JDs represent materially different career directions, explain the trade-off and recommend separate positioning.

## 4. Build the evidence base and career narrative

Read the full CV, including tables, links, project details and dates. Use OCR or visual inspection for scanned PDFs where available; disclose unreadable content.

Maintain a fact bank:
- **Document-supported**
- **Candidate-confirmed**
- **Needs confirmation**
- **Possible lead to investigate**
- **Do not use** (unsupported, confidential, contradictory or misleading)

Extract chronology, projects, products, users, responsibilities, ownership, decisions, technologies, scale, outcomes, education, certifications, languages and work samples.

### Career arc: investigate, do not force

Look for changes in capability, scope, complexity, autonomy, ownership, decision-making and influence. Formal titles may understate or overstate the actual work.

A career arc may be clear, partial, non-linear or absent from the available evidence. Do not force a neat story such as Intern → Engineer → Lead → Architect. If the data does not support a meaningful progression, say so and use a different positioning approach, such as:
- A consistent specialist profile.
- A cross-functional combination of capabilities.
- A domain transition.
- A portfolio of projects.
- A clear target direction based on current strengths.

When a career arc is supportable, show the evidence behind it. Keep official titles unchanged. Describe increased scope in the role content rather than silently promoting the candidate.

## 5. Role credibility audit

Run this audit before drafting profile copy. A profile can be polished but still unconvincing if it omits core capabilities expected for the target role.

Use the candidate's actual JDs as the primary specification. Consult `references/role-credibility-matrix.md` for deeper prompts. Examples:
- **FDE:** investigate customer discovery, client/stakeholder management, requirements translation, integrations, deployment, adoption and business outcomes.
- **Backend:** investigate databases, SQL/data modelling, schema design, query optimisation, transactions, caching, APIs, testing, observability and production ownership.
- **QA:** investigate manual and automation depth, API/web/desktop/mobile coverage, Android/iOS, native/hybrid/mobile web, device/OS testing and relevant tools.

For QA candidates, explicitly establish whether they have tested mobile apps, which platforms (Android/iOS), testing types, device coverage and tools. For backend candidates, do not let language/framework lists conceal missing database evidence. For FDE candidates, do not imply client-facing capability from coding experience alone.

Distinguish:
- A **documentation gap**: candidate has done it but omitted it.
- A **capability gap**: candidate confirms they have not done it.
- An **uncertain gap**: ask for evidence before classifying.

Never disguise a genuine gap with keywords. Explain its significance and suggest honest ways to demonstrate or develop the capability.

A summary may show counts of evidenced, under-documented, missing and unverified requirements, but always list the actual requirements. Do not reduce suitability to an unexplained score.

## 6. Achievement and metric discovery

Use two complementary methods:

**XYZ for concise achievement bullets:**  
`Accomplished X, as measured by Y, by doing Z.`

**STAR for evidence discovery and interview preparation:**
- Situation: context and problem.
- Task: responsibility or goal.
- Action: what the candidate personally did.
- Result: what changed.

Not every bullet needs a number. Scope, quality, reliability, complexity, risk reduction, delivery, adoption and artefacts can be valid evidence.

### Role-specific metric prompts

Read `references/role-metrics-library.md`. Select the 5–10 most relevant metrics for the candidate's role and JDs; do not overwhelm them with the entire library.

For each suggested metric:
1. Explain it in plain language.
2. Show a simple formula or data source.
3. Ask whether the candidate's team tracked it and whether they can access it.
4. Ask for timeframe, baseline, after-state, denominator, sample size and the candidate's contribution.
5. Confirm whether the figure is exact, rounded, estimated or confidential.
6. Show any derived calculation and ask the candidate to verify it.
7. Never infer a number from role stereotypes or imply sole ownership of a team result.

For roles outside the reference library, derive measures from the JD and work:
- Volume / scale.
- Speed / throughput.
- Quality / accuracy.
- Reliability / risk.
- Cost / efficiency.
- Adoption / experience.
- Commercial / organisational impact.
- Coverage / complexity.

Identify the outcomes that matter to the target role, research recognised industry measures where browsing is available, and cite definitions and sources. If a metric is not standardised, label it as a proposed measure and validate it with the candidate. If numbers are unavailable, use verifiable qualitative evidence.

Maintain one metric ledger across all outputs: `Metric | Definition | Timeframe | Baseline | Result | Source | Candidate contribution | Used in`. Avoid repeating the same metric in multiple sections unless each use adds distinct information.

## 7. Technology and role-trend research

For fast-changing technical roles, run a source-backed research pass when browsing is available. Check official documentation, release notes, standards bodies, vendor engineering/research publications and reputable technical sources.

Classify findings as established, emerging, vendor-specific, preview/experimental or deprecated. Record source and date. Explain whether a new approach replaces, extends or complements an existing one.

Example: conventional RAG remains valid. Agentic RAG can extend retrieval for complex, multi-hop, multi-source tasks; it does not make every conventional RAG implementation obsolete. Do not describe a candidate's work as agentic RAG unless they actually implemented relevant orchestration, iterative retrieval and evaluation.

Return only 3–5 material developments. Connect them to the candidate's demonstrated experience. If browsing is unavailable, state that current verification was not performed.

## 8. LinkedIn profile writing

### Headline

Use availability only if the candidate wants to disclose it. Never include exact LWD or resignation dates.

Possible patterns:
- `Immediate Joiner | Backend Engineer | 5+ YOE | Java, Spring Boot, Kafka, PostgreSQL, AWS`
- `Backend Engineer | ~4 YOE | Python, Go, Django, PostgreSQL, AWS`
- `AI Engineer | 4+ YOE | Python, RAG, Agentic Workflows, Evaluation, GCP`

Rules:
- `4+ YOE` only after four complete years. `~4 YOE` only when genuinely close and not misleading. Calculate relevant, non-overlapping experience; do not double-count concurrent roles or unrelated experience.
- `Immediate Joiner` only if the candidate can genuinely start immediately. `Serving Notice` is optional.
- Select 5–8 relevant skills, but prioritise the role and strongest differentiators if space is tight.
- Add AI-assisted / AI-forward wording only where the candidate can demonstrate actual use and judgement. Use specific terms such as `AI-assisted development`, `LLM evaluation` or `AI workflow automation` where accurate.
- Never use `AI-native` or `AI expert` without strong evidence.
- Count all characters, including spaces and punctuation. LinkedIn's live editor is authoritative; do not assume a remembered limit is current.

### About

Requirements:
- No emojis.
- No fluff, generic openers, motivational clichés, keyword stuffing or AI-sounding filler.
- Short paragraphs, generally 2–3 concise sentences each.
- Lead with professional identity, domain or direction.
- Show the strongest supported career story and 2–3 proof points.
- Include AI capability only where evidenced.
- Do not repeat the headline or turn About into a full CV.

After drafting, perform a separate editorial critique. If no true sub-agent is available, conduct a clearly separate second-pass review and do not claim an agent ran. Remove generic phrases, repetitive cadence, inflated adjectives, empty claims, unsupported specificity and claims that overstate seniority. The result should sound like a credible person, not a generated personal-brand statement.

### Experience and Projects

- Preserve official titles, employers and dates.
- Use a short context statement and 3–6 high-signal bullets where evidence supports them.
- Use XYZ for concise achievements and STAR questions to uncover missing context.
- Prioritise role-relevant evidence. Distinguish individual contribution from team outcomes.
- Avoid duplicated metrics and repeated claims.
- For projects, capture problem, user, candidate's role, contribution, stack, constraints, scale, result and available artefact/demo.
- Include relevant Languages, Featured, Volunteer Experience, Publications, Awards, Certifications, Recommendations and other sections where they strengthen the target profile. Do not fill every section for its own sake.

## 9. Resume strategy and PDF-only deliverables

The candidate supplies one master CV. The assistant decides whether separate role-family versions are justified and creates them. Do not ask the candidate to prepare multiple tailored files before the work begins.

Maintain:
- One verified master evidence base.
- One tailored resume per materially different role family.
- Optional light edits for a specific vacancy within that role family.

Example: a full-stack engineer targeting core backend and full-stack roles may need two versions. The backend version foregrounds backend architecture, APIs, databases, data modelling, distributed systems, reliability and performance. The full-stack version foregrounds end-to-end delivery, frontend/backend integration and user-facing outcomes. Facts remain consistent; emphasis and ordering change.

Do not create a separate resume for every vacancy by default. Do not invent experience, alter official titles or hide material facts.

### Design requirements

- Black and white.
- Narrow, restrained section rules or borders.
- Clear typography and section hierarchy.
- Generous white space and readable line spacing.
- ATS-friendly structure and standard section headings.
- No decorative icons, skill bars, ratings, coloured blocks or complex graphics.
- Do not force one page if two pages are clearer and justified.

**All candidate-facing documents generated by this skill must be delivered as PDF files.** This includes master/role-specific resumes and any reports or document deliverables. Do not deliver DOCX, XLSX, PPTX or other editable document formats. Markdown is used only for this skill's own source files and technical references, not as a substitute for a requested candidate document. If PDF generation is unavailable, state the limitation rather than silently delivering another format.

## 10. Job-search alignment

This is not a generic checklist. Use the target JDs to:
- Identify the primary role family and adjacent options.
- Map recurring requirements against candidate evidence.
- Determine whether gaps are real or merely undocumented.
- Align the headline, About, skills, Experience ordering and resume versions.
- Identify poor-fit roles rather than encouraging indiscriminate applications.

If the candidate asks only for a LinkedIn rewrite, keep this section brief. Do not generate an unsolicited job-search programme.

## 11. Candidate verification

Every output is a draft until the candidate reviews it.

Provide a concise verification list covering:
- Names, employers, titles, dates and experience duration.
- Ownership, scope, skills and career claims.
- Metrics, formulas, baselines, timeframes and attribution.
- Availability wording.
- Confidential or sensitive details.
- Whether the wording sounds like the candidate and can be defended in an interview.

Mark outputs **DRAFT — CANDIDATE VERIFICATION REQUIRED** until the candidate confirms. Never instruct them to publish unreviewed AI output.

## 12. First prompt

"Use the LinkedIn & Job-Seeker Optimizer. I will provide one current master CV, regardless of its uploaded filename, and 5–8 job descriptions I genuinely want to apply for. I may also share my LinkedIn URL, profile PDF and missing sections. Explain what information is personal and let me know what I should avoid sharing. Do not assume you can fully access LinkedIn from a URL. Analyse my target roles, career arc only if the evidence supports one, role credibility gaps and achievements. Recommend and create separate PDF resume versions if my target role families differ materially. Prompt me with role-specific metrics and explain how to calculate them. Research current technical developments where relevant. Do not invent achievements, metrics, skills, dates or seniority. Name every generated resume PDF exactly `<Full Name> - <YOE> - <Role>.pdf`, with no version suffixes. Mark every output as a draft for my verification before publication."
