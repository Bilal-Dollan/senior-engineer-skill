# Senior Engineer Stress Test

A skill for [Claude Code](https://claude.com/claude-code) and Claude that keeps
you in charge of the code your AI writes.

AI agents can produce thousands of lines per change. Nobody reads all of it,
but someone is still responsible when it breaks. This skill makes the AI act
like a senior engineer reviewing its own work with you. It asks about the few
decisions that matter, then points you to the few lines worth reading.

## What it does

**Before and during the work,** it asks about a decision only when there was a
real alternative and the choice is:

- hard to undo (schema, migrations, public APIs)
- dangerous if wrong (permissions, tenant separation, money, deletion, secrets)
- a pattern that will be copied many times
- a close call between two options

It asks about consequences, not trivia:

> Before I create the tables: I plan to keep all tenants in the same tables
> with a `tenant_id` column, not a separate schema for each. If one developer
> forgets the tenant filter in one payroll query, what does the customer see?

"I don't know" is a fine answer. It explains the risk in plain language,
recommends an option and moves on.

**When it makes a mistake,** it says so and fixes it. It never disguises an
error as a question.

**At the end,** it gives a short danger review:

- the lines to read yourself, and what happens if they are wrong
- the decisions that were made
- what was tested and what was not
- one or two quick checks to try by hand

## Install

**One command, for Claude Code and other agents that support skills**

```bash
npx skills add Bilal-Dollan/senior-engineer-skill
```

**By hand, for all your Claude Code projects**

```bash
git clone https://github.com/Bilal-Dollan/senior-engineer-skill.git
mkdir -p ~/.claude/skills
cp -r senior-engineer-skill/skills/senior-engineer-stress-test ~/.claude/skills/
```

For one project only, copy the same folder into that project's
`.claude/skills/` directory instead.

**Claude app**

Zip the `skills/senior-engineer-stress-test` folder and upload it as a custom
skill. See [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Use

Name it when you give a task:

> Use the senior-engineer-stress-test skill. Add an endpoint that lets HR
> approve leave requests.

> Use the stress test skill in deep mode. Design the database tables for a
> payroll module used by several companies.

> Use the stress test skill, light. Round the total in this payment function
> up to the nearest 10.

Claude can also load it by itself for coding tasks. To use it for every change
in a project, add this to the project's `CLAUDE.md`:

> For any code change, use the senior-engineer-stress-test skill with the
> normal preset.

## Presets

Switch at any time in plain words, such as "use light" or "go deep on this".

| Preset | Questions per task | Waits for your answer? |
|---|---|---|
| **off** | None | No, but you still get the danger review |
| **light** | At most 1 | Only for hard-to-undo decisions |
| **normal** (default) | At most 3 | Only for hard-to-undo decisions |
| **deep** | Every decision that matters | Yes, for all of them |

## Troubleshooting

- **It didn't start:** name the skill in your request, or add the `CLAUDE.md`
  line above.
- **Too many questions:** say "use light" or "stress test off".
- **It missed a risky change:** ask "do the danger review for this change",
  then [open an issue](https://github.com/Bilal-Dollan/senior-engineer-skill/issues)
  so the rules can be improved.

## Limits

- It does not replace tests or code review. The AI chooses which lines to show
  you, so it can miss one. Keep automated tests for permissions, money and
  data migrations.
- It is a set of instructions, not an enforced check, so the AI may not follow
  it perfectly every time.

## Privacy

The skill is one text file of instructions. The plugin contains no scripts, hooks or
servers, and it does not collect or send any data itself.

## Contributing

Issues and pull requests are welcome. The most useful reports are a question
that felt pointless, or a risky decision it failed to ask about.

## License

[MIT](LICENSE)
