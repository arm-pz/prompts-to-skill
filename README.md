# prompts-to-skill

An agent skill that turns a list of your own prompts into a finished, tested skill. You paste the
prompts you keep reusing; it interviews you on intent, checks that no installed skill already covers
them, drafts with [`draft-skill`](https://github.com/arm-pz/draft-skill), writes trigger test cases, then
hardens the draft with `tune-skill` and hands it to `findable` for naming and listing.

It is a fixed pipeline with two confirmation points and two pass/fail gates, so the output is a skill
that actually fires on the phrasings you use, not a plausible-looking file.

Works with Qoder, Claude Code and other agents that load skills. Needs `draft-skill` and `tune-skill`
installed; it stops and says so if either is missing.

**Heads up before you install:** install
[`tune-skill`](https://github.com/arm-pz/tune-skill) too: Step 3 runs its `check_skill.py`, and this repo
does not carry it. Step 1 drafts with
[`draft-skill`](https://github.com/arm-pz/draft-skill), this suite's own authoring skill; until it was
written, that step named an authoring skill nobody could install.

## Install

```
npx skills add arm-pz/prompts-to-skill --skill prompts-to-skill
```

Or copy the `prompts-to-skill/` folder into `~/.qoder/skills/` (Qoder) or `~/.claude/skills/` (Claude
Code), then start a new session.

## Ask it things like

- "Here are twelve prompts I keep pasting. Make a skill out of them."
- "Turn these instructions into a reusable skill."
- "I have a batch of example requests, package them as one skill."

If your prompts are the steps of one bigger job (research, then draft, then publish), it hands them to
`prompts-to-workflow`, which splits the chain into skills you already have and new ones, and sends each new
one back here as a brief.

## Sibling

`arm-pz/prompts-to-skill-release` does the next step: packaging, versioning, README and install
checklist once the skill is drafted and tuned. Drafting and tuning belong to this skill;
edge-case polish of an existing skill belongs to `tune-skill`.

## Layout

```
prompts-to-skill/
├── SKILL.md
├── evals/
│   └── trigger-cases.md    # hand-run trigger cases
└── references/
    ├── pipeline.md     # detail for each of the four steps
    └── gates.md        # pass/fail rules for Gate A and Gate B
```

## Status

Built from the author's own prompt list on 2026-10-19. `SKILL.md` passes `tune-skill`'s validator with
no FAIL. The skill's own trigger test cases have not been run in a live session; running them is
step 1 of the sibling release skill, not something already claimed here.

## License

MIT. See `LICENSE`.
