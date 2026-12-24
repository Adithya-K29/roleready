# LinkedIn & Job-Seeker Optimizer

An evidence-led AI skill that helps candidates improve LinkedIn positioning, resumes and job-search readiness without manufacturing experience or achievements.

## What it does

- Accepts one current master CV regardless of its uploaded filename, plus 5–8 candidate-selected pasted job descriptions for a full target-role optimisation.
- Explains privacy risks and encourages data minimisation before uploading personal information.
- Treats LinkedIn URLs and Save to PDF exports as potentially incomplete sources.
- Analyses career progression only when evidence supports a coherent arc.
- Audits role credibility and flags missing core capabilities, not just missing keywords.
- Uses XYZ and STAR to develop defensible achievements.
- Suggests role-specific metrics and calculation methods.
- Recommends and creates separate role-family resumes where justified.
- Produces candidate-facing documents as PDF only.
- Names every generated resume PDF `<Full Name> - <YOE> - <Role>.pdf` with no version suffixes.
- Requires candidate review before publication.

## Repository contents

```text
.
├── SKILL.md
├── README.md
├── LICENSE
├── CHANGELOG.md
├── references/
│   ├── role-metrics-library.md
│   ├── role-credibility-matrix.md
│   ├── platform-and-source-notes.md
│   └── privacy-and-data-handling.md
└── examples/
    └── candidate-intake.md
```

## How to use

Use with an AI assistant or agent that supports custom skills / Markdown instructions. Upload the complete folder if the host supports supporting references. Otherwise provide `SKILL.md` and attach the relevant reference files when requested.

For a full audit, provide:
1. One current master CV. Its uploaded filename does not need to follow a naming convention.
2. Five to eight job descriptions copied as text.
3. LinkedIn PDF and missing profile sections, if available.

The AI may not be able to access the full LinkedIn profile from its URL. All generated candidate-facing documents must be PDFs. Every generated resume PDF must use `<Full Name> - <YOE> - <Role>.pdf`. Review and verify every claim before publishing.

## Important limitations

- No guarantee of recruiter visibility, interviews or employment.
- Metrics are prompts, not facts; candidates must verify them.
- This project is independent and is not affiliated with LinkedIn, Google, OpenAI or Anthropic.

## Contributing

Corrections, role-specific metric suggestions, better examples and documentation improvements are welcome. Avoid unsupported recruiter statistics and unverified claims about platform algorithms.

## Licence

Documentation and skill content are licensed under CC BY 4.0.
