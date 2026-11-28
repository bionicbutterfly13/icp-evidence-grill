# ICP evidence grill

A skill for your CXL personal OS. It fills the holes in your ICP (`wiki/brand/icp.md`):

1. You give it folders or files (call notes, surveys, testimonials, CRM exports).
2. It checks every (inferred), (vague), hypothesis, proxy and (gate) line against them and proposes fixes. You approve each one.
3. It asks you about whatever is still open, one question at a time. You answer, point it to another file, or skip.

## Before you install

You need these already:

- CXL **personal-os** and **marketing-brain** plugins, with your ICP built (`/marketing-brain:icp-dossier`).
- **Matt Pocock's skills**, which this skill runs on (`grill-me` and `grill-with-docs`). In Claude Code, type:

  ```
  /plugin install mattpocock-skills
  ```

## Install

Open your personal OS folder in Claude Code and paste this to Claude:

```
Run this in my project folder: mkdir -p .claude/skills/icp-evidence-grill && curl -fsSL https://raw.githubusercontent.com/bionicbutterfly13/icp-evidence-grill/main/skills/icp-evidence-grill/SKILL.md -o .claude/skills/icp-evidence-grill/SKILL.md
```

Then quit and reopen Claude Code.

## Use

```
/icp-evidence-grill raw/voc/ path/to/another-file.csv
```

## Credits

Interview engine: Matt Pocock, [mattpocock/skills](https://github.com/mattpocock/skills) (MIT). ICP method and tags: CXL [Marketing Brain](https://github.com/conversionxl/cxl-marketing-brain), adapted from Nick Christensen's `icp-synthesis` (MIT).

## License

MIT
