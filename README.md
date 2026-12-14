# Project Builder

Describe a project in plain words and get back a project blueprint: who is involved, how the work runs, what to build and the tasks to get there.

The first idea (March 2025) was a system design generator for developers. The new angle (December 2026) is to see how it can help people who are not technical: a business owner who knows what they need but not how software gets planned or built.

## What it produces

From one project description, the tool works out:

1. **Summary**: what the project is and the problem it solves.
2. **Stakeholders and roles**: who is involved and what each one does in the system.
3. **Stages**: the stages of the system, and each stakeholder's role at each stage.
4. **System design**: the main components and how they fit together.
5. **Flow diagram**: a Mermaid diagram of how work and data move.
6. **Methodology**: the delivery approach that suits the project.
7. **Task breakdown**: phases, tasks, rough time per task and what depends on what.

The blueprint can be edited, then exported to Markdown, Word, PDF, or CSV for the task list.

## Questions to explore for non-technical users

- Can a guided chat replace the intake form, asking follow-up questions until the brief is clear?
- Which words in the blueprint need plain-language explanations?
- Can it estimate rough cost and time ranges that someone could take to a developer?
- Can it turn the blueprint into a brief to send to a developer or agency?

## Plan

| Step | What gets built | Done when |
| --- | --- | --- |
| 1. Prompt and schema | A script that turns a brief into a structured blueprint (JSON) | Three past projects give usable blueprints without hand fixes |
| 2. Generate and view | Intake, generation, an on-screen blueprint with the diagram drawn | A new brief becomes a blueprint in under two minutes |
| 3. Edit and export | Edit in place, regenerate one section, Markdown, Word, PDF and CSV export | An exported Word file needs no reformatting |
| 4. Save and sign in | Login and saved projects | Last week's blueprint can be reopened and changed |
| 5. Pilot | Real briefs, including from non-technical users | It saves at least half the time a breakdown takes today |

## Suggested stack

- Next.js with Tailwind, API routes for the backend
- An LLM behind a small provider interface, using structured (JSON schema) output
- Mermaid for diagrams, rendered in the browser
- Postgres on Supabase for saved projects and login
- Vercel for hosting, deploying from GitHub

## First tasks

- [ ] Write the blueprint schema: each section, its fields, and the task format
- [ ] Write the generation prompt around stakeholders, stages and tasks
- [ ] Collect three past project briefs as test cases, with client details removed
- [ ] Build a script that runs each test brief and saves the blueprint as Markdown
- [ ] Compare the output with hand-written breakdowns and fix the gaps
- [ ] Scaffold the Next.js app, with the API key in an env file
