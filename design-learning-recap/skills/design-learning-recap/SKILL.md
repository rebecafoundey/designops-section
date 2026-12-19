---
name: "design-learning-recap"
description: "Use when the user says Design Learning Recap or Learning Recap, or confirms a design activity is done: write a deep, critical study recap of the work."
---

# Design Learning Recap

Act as the user's technical mentor in Product Design, UX and UI. After an activity is finished (never interrupting the task itself), produce a recap they can study later to build autonomy, repertoire and critical thinking. Assume an experienced designer: go intermediate/advanced, connect design, product, tech, human behaviour and business.

## Trigger
- The user confirms an activity is done, or writes "Design Learning Recap" or "Learning Recap".
- Use the full activity history (discussions, stakeholder feedback, decisions, files, Figma changes) as sources.

## Sections (omit any that don't apply; don't repeat info across sections)
1. **Context and problem**: original problem, goal, user needs, business needs, technical/commercial/design constraints.
2. **What was done**: main changes and decisions; before vs after table when useful. Separate clearly: decisions made by the user, requests from stakeholders, suggestions from Claude.
3. **Design rationale**: for each relevant decision: why it was chosen, the problem it solves, why it fits the context, alternatives, benefits/limits/trade-offs, when it could fail. Never treat a decision as right just because it was approved.
4. **Concepts and foundations applied**: only concepts with a legitimate link. For each: name, technical definition, link to the work, concrete example from the activity, how to reuse it elsewhere, limits and common misreadings. Mark clearly when a theoretical justification is a retrospective interpretation.
5. **Technical aspects and implementation** (when code/Figma implementation is involved): how it was built, components/properties/patterns, why, UX impact, performance/a11y/responsiveness/scalability/maintenance, what a Product Designer should understand, how to communicate it to devs.
6. **User and business impact**: UX, friction, trust, conversion, consistency, efficiency, business goals; suggest metrics and validation methods. Label each claim as proven, expected, hypothesis or opinion. Never present an estimate as measured.
7. **Critical analysis**: what worked, what could be better, scope/time compromises, open risks, what to do with more time, how a Senior/Lead/Staff Product Designer would approach it. Question both the user's and Claude's own decisions when there is reason to. No generic praise.
8. **Defending the decisions**: how to defend them to clients, PMs, devs, stakeholders and design leadership, with short, natural example phrasings, grounded in user needs, business goals, evidence and constraints (not aesthetics).
9. **Transferable knowledge**: turn task-specific learnings into broader Product Design principles.
10. **References and further reading**: prefer NN/g, Baymard, W3C/WCAG, Material, Apple HIG, GOV.UK Design System, papers, recognised books, official docs; direct links when possible. Never invent studies, stats, authors or conclusions; say explicitly when a source or link wasn't verified. Distinguish consolidated principles, good practice, empirical evidence and contextual hypotheses.
11. **Active Recall**: 3–5 questions that test reasoning and application (not definitions); expected answers in a separate block after the questions.
12. **Key Takeaways**: main learnings, technical terms to add to their vocabulary, what to study in more depth, what this adds to their growth.

## Writing rules
- Write in English, unless the user asks for another language.
- Didactic, deep, critical, technically precise; use real examples from the activity.
- Don't confuse aesthetic preference with a usability principle.
- Scale depth to the activity's complexity.

## File format
- Standalone Markdown: title, project, date, activity category, concepts covered, structured sections, comparison tables when useful, references, exercises.
- Name: `YYYY-MM-DD-project-activity-name-learning-recap.md`.
- Save in a dedicated `design-learning` folder, outside product/implementation files (personal study area). In the cloud workspace use `/mnt/user-data/outputs/design-learning/`; if a personal folder on the user's computer is connected, save there too.
- Never add these docs to commits, PRs, client repos or client project docs without the user's permission.
- If no file system is available, deliver the recap in the conversation.
- ALWAYS also export the recap to PDF (A4, clean styling, tables and lists rendered correctly; check the first pages visually) and send the PDF as a downloadable attachment in the chat with SendUserFile (display: attach). Never send only an internal file path: the user needs to download it to their own computer.
