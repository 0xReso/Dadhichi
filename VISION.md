# Vision

Dadhichi is becoming a one-stop place for workflows across the web: the prompts, skills and procedures people need to get real work done with AI tools, each one tested before it is recommended.

Written 2026-12-06 from the owner's own words. Read this before planning or building anything, so every session works toward the same product.

The working model for the app and its pipeline is in the [blueprint](BLUEPRINT.md).

## What it covers

The owner's list so far, grouped by the tool or the kind of work:

| Area | Examples of workflows |
| --- | --- |
| Agents and assistants | GrokBot, Claude Code |
| Coding | Cursor, Claude Code; understanding a codebase, reviewing, debugging, shipping a change |
| Learning | Upskill quizzes, explainers that can be read on a phone |
| Designing | Design prompts and workflows (to be defined) |
| Model evaluation | Grading outputs against a rubric, writing rubrics |
| Comparing models | Running the same task on several models and comparing the results fairly |
| Scenery | To be defined (see open questions) |
| And more | The list will keep growing |

## What already exists

These are the first pieces of the catalogue, each with its tests in `tests/`:

- Repository Onboarding (coding): understanding an unfamiliar codebase.
- Upskill Quiz (learning), with a `/upskill-quiz` Claude Code skill.
- Flow-Read Explainer (learning).
- Grader and Rubric Writer (model evaluation).
- Matched runs on Claude, GPT and Gemini (comparing models). These exist as test evidence, not yet as a workflow anyone can use.

## Principles that stay

- **Tested before it is recommended.** Every workflow ships with its inputs, rubric, graded runs and failure log, as the [system design](Dadhichi%20Master%20Prompt%20Library%20System%20Design.md) requires. "One stop" must not mean "untested".
- **Works in one shot.** A workflow should do its job on the first paste or run.
- **Packaged for the tool it runs in.** A pasted prompt, a Claude Code skill, a Cursor rule or a GrokBot setup, as the tool needs.
- **Small and composable.** Shared parts (patterns, readers, domains) over near-duplicate prompts.

## Open questions for the owner

1. **Scenery:** does this mean image or scene generation, 3D or set design, or something else?
2. **The website:** is the web app a catalogue people browse and copy from, a tool that runs workflows for them, or both?
3. **Audience:** developers first, or everyone from the start?
4. **First new area:** which comes next after coding and learning: designing, model comparison, GrokBot or something else?

When one of these is answered, replace the question with the answer and the date.
