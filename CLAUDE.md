# gralance.github.io — personal portfolio

Single-page portfolio (`index.html` + `assets/`), served by GitHub Pages from `master`.
This repo is public and is the live site: everything committed here is public.

## Privacy
- Never commit private or sensitive personal data (job-search strategy, application records, private notes, real company names from applications).
- If private material must live in this folder, put it under `private/` (git-ignored). Nothing in `private/` may be referenced by the site.
- Screenshots must use demo data: no real names of others, applied companies, or personal records.
- Links to private repos must not appear on the page.

## Design
- Palette: navy accent `#1F3A5F` on warm off-white `#fbfaf7`, ink `#1a1a1a`, muted `#5b5b5b`, lines `#e4e2dc`. Keep the navy accent.
- Fonts: Source Serif 4 for content (name, headings, body, tables with `lining-nums tabular-nums`); Inter only for UI (buttons, tags, status pill).
- Academic touches: numbered sections, "Figure n." / "Table n." captions, booktabs-style tables, an Abstract.
- Mobile-first, single column (max-width 720px). Wide tables go in `overflow-x:auto` wrappers with `white-space:nowrap`. Check at 390px width with no horizontal overflow.

## Writing
- Every fact and number must trace to a source: the master résumé or the project's own results/README. Never invent or inflate (e.g. no "six years of ML" claims).
- Label targets as targets, pilots as pilots; state when a difference is not significant. Don't mix evaluation sets in one table.
- Team projects say so (DQN is a 4-person CS 5100 project).
- Say each fact once on the first screen; Education repeats it formally lower down, that is fine.
- Positioning: ML & AI engineering. Avoid framing that reads as full-stack only or as "AI auto-apply". CareerSaver is presented as a grounding/evaluation study.
- Order: hero, Abstract, Experience, Selected Projects (DQN, CareerSaver), AI-Assisted Learning, Education, Skills.

## Workflow
- Show the user changes locally before committing; push only after they approve.
- When showing local paths to the user, write them as `file:///...` URLs.
