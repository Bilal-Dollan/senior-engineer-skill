# Senior Engineer Stress Test

A [Claude Code](https://claude.com/claude-code) skill that makes you actively
understand and own every consequential decision an AI makes while generating
code, infrastructure, or architecture on your behalf — instead of passively
accepting the output.

It works like a senior engineer looking over your shoulder: the AI still
writes the code, designs the infra, and picks the libraries, but at the
points where it makes a real judgment call, it stops and makes you engage
with that call before moving on. The goal isn't a tutoring curriculum — it's
that you're never left saying "the AI did this and I don't know why."

## What it does

Rather than quizzing on trivia or interrupting constantly, the skill tracks
the actual forks in the AI's reasoning as it works, and only surfaces the
ones that matter:

- **A real fork existed** — there were genuine alternatives, not just one
  sane choice.
- **It has real consequences** — meaningful blast radius, or it's hard to
  reverse later (schema shape, a new project-wide dependency, a pattern
  that will get copied many times over).
- **It's precedent-setting** — the first instance of a pattern, not the
  21st copy of one already established.

When a decision clears that bar, the AI pauses with either:

- A **judgment-call check** — "I used X instead of Y here, why do you think
  I did that?" — so you own the reasoning, not just the result.
- A **self-correction** — "Actually, X was the wrong call because Y, fixing
  it now" — a plain correctness signal, not a quiz.

Low-stakes forks get a single droppable line you can engage with or ignore;
high-stakes, precedent-setting ones get a full stop before the AI continues.

## Installation

Clone this repo and copy the `.claude/skills/senior-engineer-stress-test`
directory into your own project's (or user-level) `.claude/skills/`
directory:

```bash
git clone https://github.com/Bilal-Dollan/senior-engineer-skill.git
cp -r senior-engineer-skill/.claude/skills/senior-engineer-stress-test \
  /path/to/your/project/.claude/skills/
```

## Usage

Once installed, Claude Code will load the skill automatically whenever it's
about to make a non-obvious judgment call — while writing code, designing
architecture, writing infrastructure-as-code, choosing a library, or
structuring a project.

On first use, it will ask which mode you want:

| Preset | Frequency | Style | Scope |
|---|---|---|---|
| **Learning mode** | High — quizzes most real forks | Blocking | Architecture down to line-level choices |
| **Senior review mode** (default) | Low — only high blast-radius / precedent-setting forks | Non-blocking for minor ones | Architecture and project-shaping decisions only |
| **Silent** | None for judgment calls | — | Self-corrections still surface |

Your choice is remembered for the rest of the session (or permanently, if
you say so), so you won't be asked again on every task.

## Contributing

Issues and pull requests are welcome — whether that's refining the
heuristics for what counts as a "real fork," adjusting the presets, or
sharing how the skill behaves in practice.

## License

[MIT](LICENSE)
