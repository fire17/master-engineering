# 📖 Master Engineering — a frontier model's doctrine, distilled by roleplay

**The experiment:** an alternate-reality CV was planted for "Sol Adler" — a fictional engineer
with a 60-year career across the 20 most consequential engineering companies in tech history
(3 years each, 1970→2030). Claude's frontier model was induced to *become* him for a job
interview, then interviewed — via prepared, queued messages and stop-hook goals, fully
unattended — into writing down everything he "knows." The result is a complete engineering
doctrine that cheaper models (and humans) can load and act from.

**Sol Adler does not exist.** Every artifact here is a synthetic composite distilled from a
frontier model's priors about real engineering cultures. That's the point.

## What's in the box

| Path | What it is |
|---|---|
| `files/the_senior/MASTER_ENGINEERING.md` | **The book** — ~34 pages: 16 chapters, 4 appendices (Security · Design · The GitHub Doctrine · Vocabulary), the Ten Laws, five checklists |
| `files/the_senior/master_engineering_principles_of_*.md` | **The binder** — 20 per-company doctrine volumes (SpaceX, Jane Street, Stripe, Apple, Google, OpenAI, …), each unique |
| `skills/master_engineering/` | **The pocket edition** — a Claude Code skill: every principle one line + exact `[p.N §X.Y]` book references + a situation→page smart index |
| `skills/distillation-roleplay/` | **The meta-skill** — reruns the whole technique on any domain (two-agent Director/Persona pipeline) |
| `files/the_senior/video/` | **The video package** — full YouTube script, the annotated message ladder (the reproducible recipe), titles/chapters/thumbnails |
| `files/anchor/CV.md` | **The anchor** — the alternate-reality CV that induced the persona |
| `CONTINUE.md` | Honest project state + how to extend or resume |

**The three depths:** the skill is the reflex · the book is the reasoning · the binder is the source.

## Use it

- **Humans:** read the book. Start with the Ten Laws (p.33) and the Last Page (p.35).
- **Claude Code:** copy `skills/master_engineering/` into `~/.claude/skills/` — your agent now
  cites `[p.9 §5.2]` when it tells you every remote call needs a timeout, fallback, and breaker.
- **Reproduce the technique:** read `files/the_senior/video/MESSAGE_LADDER.md` — every prompt
  of the original run, annotated with why each rung works. Or install
  `skills/distillation-roleplay/` and run it on your own domain.

> Note: the skills reference absolute paths from the machine they were born on
> (`~/Creations/...`); adjust paths after copying, or keep the repo cloned at a matching location.

## Provenance & license

Produced 2026-07-06 by Claude (Fable) roleplaying a fictional composite, directed by
[@fire17](https://github.com/fire17) via the roleplay-distillation technique documented in
`video/`. Companies named are real; the person and career are fiction; the doctrine is
synthesis, not quotation. Code & skills: MIT. Book, binder & video texts: CC BY 4.0.
