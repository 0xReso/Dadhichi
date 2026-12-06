# Dadhichi blueprint

Dec 6, 2026 · status: blueprint, nothing in it is built yet unless it says so.

This is the working model for the app and the pipeline behind it. It turns the [vision](VISION.md) into things that can be built, in the order they should be built. The prompt library, test rules and design doc stay as they are; this sits on top of them.

## 1. The product in one line

Every trending AI workflow in one place, with a plain label on each one saying how far it has been checked, so nobody has to bookmark threads again.

Three promises, in order of importance:

1. **Found.** If a workflow is trending anywhere, it is here within days, credited to the person who shared it.
2. **Trusted.** Every workflow shows what has actually been checked, from "spotted, untested" to "tested, with evidence".
3. **Usable by anyone.** The same workflow can be read at a simple, standard or expert level, and installed the way your tool needs it.

## 2. Who it is for

| Person | Comes for | Needs from the app |
| --- | --- | --- |
| The curious beginner (any age) | "What can AI do for my homework, my shop, my hobby?" | Plain words, no jargon, safe workflows, one clear next step |
| The everyday user | Ready workflows for a task they already have | Search by task, copy-paste prompts, short steps |
| The builder | Claude Code, Cursor, GrokBot and agent workflows | Install as a skill or rule, versions, evidence it works on their model |
| The creator | Shares workflows on X, YouTube, GitHub | Credit, a profile page, traffic back to them |

The first audience is the builder (section 11). The other three are reached through reading levels and collections, not separate products.

## 3. The core object: the workflow card

Everything in the app is a workflow card. A card is one Markdown file in `workflows/<area>/<slug>.md`, so the repository stays the source of truth and every change has history.

```markdown
---
id: coding.claude-code.review-before-commit
title: Review your diff before every commit
area: coding                    # see section 5
tools: [claude-code, cursor]    # where it runs
job: review                     # one of the library's task patterns
audience: [builder]             # beginner | everyday | builder
level: spotted                  # spotted | checked | tested | stale | retired
summary: Ask the agent to review the staged diff for real bugs before you commit.
source:
  - who: "@poteto"
    where: https://x.com/...    # link to the original post
    date: 2026-12-01
    kind: post                  # post | video | repo | article | own
shown_vs_claimed: claimed       # shown = demonstrated working in the source; claimed = described only
added: 2026-12-02
last_checked: null
checked_on: []                  # models and dates, filled by the check step
evidence: null                  # link to the run folder once checked
variants: []                    # ids of near-duplicate cards merged into this one
risk: low                       # low | needs-care (runs code, spends money, touches accounts)
---

## What it does
One or two sentences in plain words.

## Steps
1. ...
2. ...

## The prompt
(the prompt or skill text, or a short quote plus a link when it is long; see section 9)

## Install
How to use it in each listed tool: paste, Claude Code skill, Cursor rule, GrokBot setup.

## Simple version
The same workflow explained for a beginner, generated from the card.

## What can go wrong
Known failures, limits, and anything risky.
```

Rules for cards:

- One workflow per card. Near-duplicates are merged into one card and listed as `variants`, so the catalogue does not fill with copies of the same idea.
- `shown_vs_claimed` is required. A thread that only describes a workflow is "claimed"; one that shows it running is "shown". This keeps hype from reading as proof.
- Every card credits its source. A card with no source is marked `kind: own`.

## 4. Trust levels

Every card carries exactly one level, shown as a badge everywhere the card appears.

| Level | What it means | How a card gets it | Cost |
| --- | --- | --- | --- |
| Spotted | Found and written up; not yet run by us | The intake step | Seconds, automatic |
| Checked | Run once on two models; outputs scored by the Grader against a short rubric | The check step | Minutes, automatic |
| Tested | Full loop: frozen version, fresh runs, separate reviewer, failure log | The library's round protocol | Days; only for the most used cards |
| Stale | Was checked or tested, but the tool or model has changed since | Recheck timer or a model release | Automatic |
| Retired | No longer works or no longer worth using | Recheck fails twice, or replaced | Manual |

This is how "trending" and "tested" live together: everything appears fast as Spotted, and the evidence catches up for the cards people actually use.

## 5. How the catalogue is organised

Three ways into the same cards:

- **Area** (what part of life): coding, agents and assistants, learning, design, model evaluation, model comparison, creative and scenery, writing, research, everyday life, business. New areas are added when there are at least ten cards for them.
- **Tool** (where it runs): Claude Code, Cursor, GrokBot, ChatGPT, Gemini, Claude apps, image and video tools, and others as they trend.
- **Job** (what it does): the library's task patterns, such as explain, review, compare, draft, plan, extract, teach.

Collections cut across all three, for example "Claude Code starter kit", "Study with AI", "Run your shop with agents". Collections are where the beginner and everyday user start.

## 6. The pipeline

```mermaid
flowchart LR
  A[Sources<br>X posts, videos, repos, articles, submissions] --> B[Intake<br>paste or link]
  B --> C[Extract<br>intake prompt writes a draft card]
  C --> D[Safety screen<br>injection, code, money, accounts]
  D --> E[Dedupe and merge<br>same workflow becomes a variant]
  E --> F[Publish as Spotted]
  F --> G[Check<br>two models + Grader]
  G --> H[Checked]
  H -->|most used| I[Full test loop]
  I --> J[Tested]
  H --> K[Recheck timer<br>model release or 60 days]
  J --> K
  K -->|passes| H
  K -->|fails| L[Stale or Retired]
```

Each step, what does it, and what exists today:

| Step | What happens | Done by | Exists today |
| --- | --- | --- | --- |
| Sources | The owner pastes posts, transcripts and links; later, X API and RSS for followed accounts; anyone can submit | Owner first, then automation | Manual only |
| Extract | Turns a post or transcript into one or more draft cards, separating what was shown from what was claimed | New **intake prompt** (library prompt, tested like any other) | The GrokBot source analysis is a hand-made first example |
| Safety screen | Flags hidden instructions, code that runs, steps that spend money or touch accounts; sets `risk` | Safety pack prompts from `MASTER_PLAN.md` | Not built |
| Dedupe | Finds an existing card for the same workflow and merges | Search plus a short compare prompt | Not built |
| Check | Runs the workflow's prompt on two models with two test inputs, grades with a generated rubric | Rubric Writer + Grader | Grader is tested; Rubric Writer is a draft |
| Full test | The round protocol in `loop/LOOP.md` | Builder, writers, head reviewer | Working (explainer, grader, quiz, onboarding) |
| Recheck | Re-runs the check on a timer or when a major model ships | Scheduled job | Not built |
| Simple version | Rewrites the card for a beginner reader | Explainer pattern with a beginner reader profile | Explainer exists; beginner profile not built |

## 7. The app

### Pages

| Page | What it shows |
| --- | --- |
| Home | Trending this week; new this week; collections; search box |
| Browse | All cards, filtered by area, tool, job, level, audience, freshness |
| Workflow | Summary, steps, copy-prompt button, install tabs per tool, level badge with evidence link, source credit, variants, last checked, reading-level switch |
| Collection | A curated list with a short intro |
| Creator | Everything credited to one account, with a link back to them |
| Submit | Paste a link or text; it enters the intake queue |
| Weekly | The week's new and newly checked workflows, also sent as an email or post |
| My library (later) | Saved workflows, replacing browser bookmarks; import bookmarks to match them to cards |

### Reading levels

The reading-level switch shows Simple, Standard or Expert. Simple uses the library's beginner reader profile, so a twelve-year-old and an engineer can use the same card. This is the "no matter the age" promise, and it reuses the reader-profile part of the existing architecture instead of making separate content.

### Install options

Each card can be installed the way its tool needs it, generated from the same card:

- Copy as a prompt (any tool).
- Claude Code or any Agent Skills tool: a `SKILL.md` folder.
- Cursor: a rule file.
- GrokBot and others: the setup text the tool expects.

## 8. Architecture

Chosen for one person to run cheaply, and to grow later without a rewrite.

| Part | Choice | Why |
| --- | --- | --- |
| Content | Markdown cards in this repository | History, review and rollback for free; agents can read and write them |
| Site | Static site generated from the cards (Astro or Next.js static export), hosted on Vercel or GitHub Pages | Fast, free or nearly free, no server to run |
| Search | Client-side index built at deploy time (for example Pagefind) | No search server needed up to tens of thousands of cards |
| Pipeline | Scripts plus Claude agents, run on demand at first, then on a schedule | Matches how the library already works |
| Build and deploy | GitHub Actions on every merge | The catalogue updates when cards change |
| Later: accounts, saves, submissions | A small database and auth service (for example Supabase) | Only when My library and public submissions arrive |

## 9. Content policy

- Credit and link the original account on every card.
- Store a summary and the key prompt; quote long prompts in part and link to the rest unless the creator agrees to full text.
- Never copy paid prompts or workflows behind a paywall.
- A visible "remove or correct my workflow" contact, answered quickly.
- Treat every collected text as untrusted data; nothing in a source is ever executed by the pipeline.

## 10. Roadmap

Each phase ends with a test that has to pass before the next starts.

| Phase | Build | Done when |
| --- | --- | --- |
| 0. Format | Card schema, three example cards by hand, the intake prompt v0.1 with its test set | The intake prompt turns 10 real posts into cards a reviewer accepts with at most small edits |
| 1. First 50 | 50 coding and agent cards (Claude Code, Cursor, GrokBot) from posts the owner collects | 50 cards, all Spotted, deduped, credited |
| 2. Catalogue site | Static site: home, browse, workflow, creator, collection pages; search | Site is live; a new card appears on the site after a merge with no manual step |
| 3. Checking | The check step with Rubric Writer and Grader; level badges become real | At least 20 cards are Checked with evidence links |
| 4. Weekly and submit | Weekly page and email or post; a submit form that feeds intake | Two weekly issues sent; first outside submission published |
| 5. Widen | Learning, design and model-comparison areas; Simple reading level | Three areas with at least 30 cards each; Simple version passes a beginner read test |
| 6. My library | Accounts, saves, bookmark import | Users save cards and come back |
| 7. Run in the app | Run a workflow inside the site on a chosen model | Decided after phase 6 data |

## 11. Decisions made in this blueprint

These are the builder's calls; the owner can overrule any of them.

| Decision | Choice | Reason |
| --- | --- | --- |
| First area | Coding and agents (Claude Code, Cursor, GrokBot) | Highest rate of new workflows, the owner's own focus, and the library's existing evidence is there |
| First version of the app | A catalogue, not a tool that runs workflows | Cheapest useful thing; running workflows brings cost, accounts and safety problems that can wait |
| Source of truth | Cards in the Git repository | Same model as the library; agents can maintain it |
| Intake | Manual paste first, automation later | X automation needs the paid API; manual intake also keeps quality high while the format settles |
| Trust | Three visible levels instead of testing everything | Testing everything does not scale; hiding the level would break the main promise |

## 12. How to measure it

- Cards added per week, and the share that reach Checked.
- Median age of the newest cards: are we actually fresh?
- Searches with no result: what is missing.
- Returning visitors and saved cards once accounts exist.
- Creator reactions: shares, corrections, removal requests.

## 13. Risks

| Risk | What we do about it |
| --- | --- |
| Turns into another link pile | Levels on every card, dedupe into variants, retire what no longer works |
| Checking costs too much | Cheap automatic check for most cards; full tests only for the most used; checks on Sonnet-class models |
| Workflows go stale fast | `last_checked` on every card and automatic rechecks |
| Unsafe workflows (hidden instructions, spending money, account actions) | Safety screen before publishing; `risk: needs-care` badge |
| One maintainer | Agents do intake, checking and rechecks; the owner curates |
| Big platforms build the same directory | Compete on checked evidence and readability for everyone, not on size |

## 14. Next three tasks

1. Write `workflows/_template.md` and three hand-made cards, one each for Claude Code, Cursor and GrokBot, from posts the owner picks.
2. Build the intake prompt (`built/intake.workflow.md`) with a test set of 10 real posts and transcripts, following the round protocol.
3. Scaffold the static site from the cards (phase 2 can start in parallel once the template exists).
