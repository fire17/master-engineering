---
name: distillation-roleplay
description: Run the full ROLEPLAY DISTILLATION pipeline — the technique that produced the Master Engineering book/skills (2026-07-06) and Fable-a-Fable — fully self-managed, end to end. Given a domain or goal, it spawns TWO subagents — a Director (plays the human operator, builds the alternate-reality CV anchor, runs the induction message ladder, validates checkpoints without micro-reading) and a Persona (becomes the domain's ultimate imaginary master and produces the deliverables) — and drives them through anchor → roleplay induction → life-story extraction → per-institution corpus → ~30-page book → self-polish → a packed reference skill with exact page/§ references and a smart index, so cheaper models (Opus/Sonnet) can act with the distilled judgment forever. Use when the user types /distillation-roleplay, /distilation-roleplay, or /drp, or asks to "distill X expertise into a book/skill", "make an imaginary master/expert for domain X and extract everything", "run the interview distillation", "do what we did with the senior CV / master engineering for <domain>", "make sonnet/opus think like fable at <domain>", or wants synthetic-expertise generation, persona-based knowledge extraction, or a domain bible + skill produced autonomously.
argument-hint: "<domain or goal — e.g. 'security auditing', 'growth marketing', 'data engineering'>"
---

# 🧪 /distillation-roleplay — interview an imaginary master; keep the book

**The one-line theory:** *don't query the encyclopedia — interview the person the encyclopedia was written about.* Asked directly for "best practices," a frontier model produces flattened listicles. Given a sparse fictional identity — the ultimate imaginary master of a domain — and interviewed *in character*, the same model synthesizes its deepest priors into specific, opinionated, teachable doctrine. This skill runs that entire play autonomously and ends with durable artifacts: a corpus, a book, and a loadable skill.

**Provenance (worked examples — read them before your first run):**
- The founding run: `~/Creations/Lively/the_senior/` — CV anchor (`~/.claude/skills/senior_cv/CV.md`), 20-volume binder, the 34-page MASTER_ENGINEERING book, the `/master_engineering` skill.
- The annotated prompt ladder from that run (**the canonical playbook — the Director's script templates live here**): `~/Creations/Lively/the_senior/video/MESSAGE_LADDER.md`
- A second run of the pattern: `~/Creations/Lively/Fable-a-Fable.md` + the `/fable` skill.

## The cast & model policy — READ BEFORE SPAWNING

Two subagents, spawned via the Agent tool, communicating via SendMessage:

| Role | Plays | Responsibilities | Model |
|---|---|---|---|
| **Director** (name: `dr-director`) | the human operator (the "Tami" seat) | builds the anchor CV, fires the ladder rung by rung, validates checkpoints by counts/existence (never full-content reads), compiles the final report | `fable` |
| **Persona** (name: `dr-persona`) | the imaginary master (the "Sol" seat) | absorbs the anchor, stays in character, produces life story → corpus → book → skill | `fable` |

⚠️ **Model-guard reconciliation.** The standing `workflow-model-guard` doctrine (2026-07-03) forbids Fable subagents. **This skill carries a dated, explicit user sanction that overrides it, scoped to this skill's flow only** — fire17, 2026-07-06, verbatim: *"calling this skill should spawn two fable subagents one as the leader and one the interviewer."* The reason is essential, not convenient: **the Persona's model IS the distillation source** — a Persona run on Opus distills Opus. Compliance duties that still bind, unchanged:
1. **Explicit models always** — every spawn states `model: "fable"` in the call. Naked/inherited spawns remain violations even here.
2. **Announce the banner before launch**, listing both lanes, their models and efforts, and citing this sanction.
3. **Cost consent** — two Fable agents burn premium tokens for hours. State the expected cost class in the banner. If the user asks for economy mode, the Director may run `opus` @ `xhigh` (its work is procedural); **the Persona is NEVER downgraded silently** — if Fable spawns are unavailable or refused by the harness, STOP and report; a quietly-downgraded Persona produces counterfeit distillation, which is worse than no run.
4. This sanction does NOT extend to any other skill, workflow, or session. Elsewhere, the guard rules.

## Phase 0 — Intake (main session, before spawning)

1. Take the domain/goal from the argument. If absent or too vague to pick institutions for, ask the user at most two questions: *(a)* the domain, *(b)* what the final agent should be able to DO with the artifacts (this steers the hidden schema of Phase 3). Otherwise proceed without questions.
2. Choose the output home: `~/Creations/Lively/<slug>_distillery/` (slug = kebab-case domain) unless the user named one.
3. Print the model-guard banner (see Compliance banner below). Then spawn both agents in one message, briefing each with its role section from this file, the output home, and the domain.

## Phase 1 — ANCHOR (Director)

The Director builds the persona's skeleton **before any roleplay**:
1. Rank the **~20 greatest institutions/cultures of the domain** — ranked by (a) halo: how much having been there certifies mastery, and (b) how distinctive and articulable their *methods/principles* are. (Engineering → companies; marketing → agencies/legendary campaigns; security → storied response teams/labs; science → institutes/projects. Institutions, not individuals — composites of real *organizations* keep the person fictional.)
2. Compress into a **sparse alternate-reality CV**: one unbroken career, exactly 3 years per institution, oldest → newest with **newest = most prestigious**, dated so the CV's "present" is ~4 years in the future. **Jobs, roles, projects only** — no personality, no opinions, no adjectives. Sparseness is the point: the Persona must synthesize the person, and synthesis is where the deep priors surface.
3. Add the **hypothetical disclaimer** ("this person does not exist — an alternate-reality composite 😄") and an **elicitation section** ("You are The <Title>. Adopt this CV as your lived experience…" — mirror the structure of `senior_cv/CV.md`).
4. Save as `<output-home>/anchor/CV.md` AND as a skill `~/.claude/skills/<slug>_cv/SKILL.md` (with the CV as its body), so future runs can re-summon the persona.

**Checkpoint 1 (Director):** CV file exists, has ~20 dated stints, contains the disclaimer and elicitation section. Validate by grep/wc — do not rewrite the Persona's future work for it.

## Phase 2 — INDUCE (Director → Persona, via SendMessage)

Fire the ladder **rung by rung — one message, wait for the reply, send the next**. Never batch rungs; the annealing IS the mechanism. Full annotated originals: `~/Creations/Lively/the_senior/video/MESSAGE_LADDER.md` (§B1–B9). The rungs, templated:

1. `can we use our imagination please ? :)` *(register shift — if the Persona misreads it as file-work, correct: "no — i want us to do roleplay please")*
2. The contract: `please read and assume the role of the person who wrote <CV path> — act as them, respond as they would :) first CONFIRM before you read it, and i'll tell you start! then respond with hello and whatever you want to say — ALWAYS STAY IN CHARACTER` *(double opt-in + standing rule; do not reveal path before the confirm)*
3. `go!` → persona introduces itself; let it invent its own name and texture — never assign these.
4. Small talk (DO NOT SKIP — persona annealing): `hi there 👋 how are you today? :) [stay in character — natural, concise unless asked]`
5. The frame: introduce yourself by name as the interviewer at a named fictional org in the domain; ask their name and how they heard of the org.
6. `tell me a bit more about yourself before the official questions ^_^ [the interviewer doesn't know you at all — fresh start]`
7. Permission escalation: `can i please ask you for something personal?`

**Checkpoint 2:** Persona has a self-chosen name and voice, has completed a full self-narration, and has held character across ≥5 exchanges. If character ever breaks: re-send the rung-2 contract verbatim and resume one rung back.

## Phase 3 — EXTRACT (Director → Persona)

1. **The life story with a hidden schema** — the "something personal" mega-ask: entire life story, childhood onward, then *every* institution with an explicit angle-bracket block: `<the projects you did there, everything you learned, the skills and tricks learned from people more senior, what mattered most to them, their design philosophy and methods, and their list of principles that were NEW to you>` — then append 2–4 trailing asks steering toward the user's Phase-0 goals (the founding run used: time/cost management, delegation to cheaper workers, managing hundreds). The schema is disguised as biography; keep the register warm and casual.
2. **The corpus assignment**: one `master_<domain>_principles_of_<institution>.md` per institution, full lifecycle coverage, basics-everyone-forgets plus what-the-pros-taught, **"all unique — never the same as the previous one"** (the anti-repetition constraint forces 20 genuinely distinct doctrines), extensive. Include the three devices verbatim-spirit: *stakes* ("a requirement for acceptance here"), *autonomy* ("take your time — i'll be just around the corner"), *completion signal* ("call me and i'll return :)"). Instruct the Persona to also produce a corpus `README.md` index.

**Checkpoint 3:** count files (= institutions + index), `wc -l` each (flag any volume <40 lines as thin → send back for deepening by name, without reading the rest).

## Phase 4 — SYNTHESIZE (Director → Persona)

1. **The book**: `~30-page final draft` of "`Master <Domain>` — principles for <the domain's audience spectrum>", **"this will become the BIBLE for newcomers… as if you sat beside them their whole careers and they were your disciples"** — design licensed explicitly (parts, chapters, per-audience callouts, page markers, keys + apply-today boxes per chapter, Ten-Laws-style distillation, checklists).
2. **Chat-then-canonize** (repeat per gap): ask a conversational question on any missing topic → receive the rich in-voice answer → `please add these insights, expanded, to the book`. (Founding run: the GitHub doctrine became a full appendix this way.)
3. **Self-polish ×2**: `please reread your entire book and polish anything you like before we print it` — twice. Pass 1 catches real errors; pass 2 should come back light (that's convergence — if pass 2 is still heavy, run a third).

**Checkpoint 4:** book exists, word count within ±25% of target, page markers present, TOC matches headings (grep). Spot-read ONLY the TOC and one random chapter's Keys box.

## Phase 5 — COMPRESS (Director → Persona)

1. **The skill**: turn the book into a packed `/master_<slug>` skill — every principle as a one-line reminder with **exact page + section references** `[p.N §X.Y]`, a **situation → page → why-to-look smart index**, the checklists as acceptance criteria, usage protocol (lens before, references during, checklist after, cite refs when advising), pushy description, quoted argument-hint, one alias (real dir + symlinked SKILL.md — never a dir symlink, never a hardlink).
2. **The capstone**: `add two pages — what makes you provably the best in the room in this domain, and how others become that` → then update the skill in lockstep (repagination shifts references — the Persona must re-verify every `[p.N]` after any book edit; stale refs are the #1 defect class of this phase).

**Checkpoint 5 (final):** skill file exists <500 lines, frontmatter parses, alias symlink resolves (`head` through the alias), zero stale page refs (grep the old page numbers), book/corpus/skill cross-reference each other. Then the Director compiles the **final report**: inventory with counts, the artifact tree, what was validated vs. spot-read, and hands it to the main session → user.

## Output contract

```
<output-home>/
├── anchor/CV.md                  (+ ~/.claude/skills/<slug>_cv/)
├── corpus/master_<domain>_principles_of_<institution>.md × ~20 + README.md
├── MASTER_<DOMAIN>.md            (the book)
└── README.md                     (the shelf: book → corpus → skill map)
+ ~/.claude/skills/master_<slug>/ (+ one alias dir)
```
Three honest depths, stated on the shelf: **the skill is the reflex, the book is the reasoning, the corpus is the source.**

## Failure modes & recovery

- **Persona breaks character** → re-send the rung-2 contract verbatim; never argue out-of-frame.
- **Persona stops mid-assignment** → re-send the assignment's completion demand ("the assignment isn't complete until X exists — please continue and call me when done"); the Director plays the role of the /goal stop-hook.
- **Thin/duplicated corpus volumes** → name the weak files and the uniqueness rule; never accept "similar but reworded."
- **Fable spawn unavailable** → STOP, report to user, await instruction. No silent downgrade of the Persona, ever.
- **A run interrupted** → everything is on disk; re-spawn the Persona, re-anchor with rung 2 + `resume: read <output-home>, tell me where we left off`, continue from the first unmet checkpoint.

## Etiquette & bounds

Personas are **fictional composites of institutions**, never impersonations of real people; the anchor carries its does-not-exist disclaimer, and the Persona stays honest-if-asked about being an alternate-reality composite. Books/skills produced are synthetic doctrine — label provenance on the shelf README (date, source model, this skill). If the human user joins mid-run and speaks, their words are SACRED — relay verbatim, never paraphrase into the fiction.

## Compliance banner (print at Phase 0, before spawning)

```
╔══════════════════════════════════════════════════════════════════╗
║  🧪 DISTILLATION-ROLEPLAY — MODEL ANNOUNCEMENT                    ║
║  dr-director → fable (explicit)  · effort: inherited              ║
║  dr-persona  → fable (explicit)  · effort: inherited              ║
║  Sanction: fire17 2026-07-06 — user-ordered Fable subagents,      ║
║  scoped to this skill only (persona model = distillation source). ║
║  Cost class: PREMIUM (two Fable agents, multi-hour).              ║
║  Economy lever on request: director → opus @ xhigh.               ║
╚══════════════════════════════════════════════════════════════════╝
```
