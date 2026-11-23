# jimmy-neutron-book-gum

Claude Code plugin with one skill: `learn-technology`.

## Project structure

```
.claude-plugin/
  marketplace.json   # marketplace catalog — users add this repo as a source
  plugin.json        # plugin metadata (name, version, description)
skills/
  learn-technology/
    SKILL.md          # track choice + technology track (6 phases: research → scaffold → demos → docs → verify → wrap-up)
    references/
      scaffold-template.md    # reusable Docker Compose / Makefile / .env patterns (both tracks)
      quality-standards.md    # checklist enforced during generation (both tracks)
      language-track.md       # language track: workflow, repo layout, checked output, verify
      language-curriculum.md  # language track: the 14 parts, runtimes, projects, errors, exercises, docs
```

## How it works

- `marketplace.json` points to the repo root (`"source": "./"`) as the plugin location.
- `plugin.json` declares the plugin; Claude Code discovers `skills/` from the plugin root.
- The skill is invoked as `/learn-technology:learn-technology <topic>`.

## Conventions

- Skill workflow lives in `SKILL.md` — keep it self-contained and imperative.
- Reference docs in `references/` are injected into the skill context; keep them concise.
- The language track's *what* lives in `language-curriculum.md`, its *how* in `language-track.md`; keep the split.
- `marketplace.json` name must be kebab-case and match the repo name.
- Plugin name in `plugin.json` must match the skill directory name.

## Testing locally

```bash
claude --plugin-dir .
```

Then invoke `/learn-technology:learn-technology Redis` (technology track) or `/learn-technology:learn-technology OCaml` (language track) to test end-to-end.
