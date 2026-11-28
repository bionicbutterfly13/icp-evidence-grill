# ICP grill

A Claude plugin for the CXL AI Native Marketer cohort. It fills the holes in your Marketing Brain ICP (`wiki/brand/icp.md`):

1. **You point it at documents:** folders, files, or both (sales call notes, survey exports, testimonials, CRM pulls).
2. **It maps them onto the ICP:** every `(inferred)`, `(vague)`, hypothesis, proxy and `(gate)` line, and every blank field, gets checked against what the documents actually show. You approve each change.
3. **It grills you on what is left:** one question at a time, each tied to one open line. You answer, point it to another source, or skip.

The interview runs on Matt Pocock's `grilling` and `domain-modeling` skills, the engines behind his `grill-me` and `grill-with-docs`. This plugin adds the ICP rules on top and leaves his skills untouched.

## What it depends on

Install these first. The skill checks for them and stops if one is missing.

| Plugin | Why | Marketplace |
|---|---|---|
| `personal-os` (CXL) | The folder it works in | `conversionxl/cxl-personal-os-plugins` |
| `marketing-brain` (CXL) | The ICP, its tags, quality rules and `brand-sync` | `conversionxl/cxl-marketing-brain` |
| `mattpocock-skills` | The original `grill-me` and `grill-with-docs` | `mattpocock/skills` |

You already have the two CXL plugins if you did the Marketing Brain exercises. You also need a filled ICP: run `/marketing-brain:icp-dossier` first if `wiki/brand/icp.md` is still a template.

## Install

Same route as the CXL plugins. Do it once per account.

**1. Matt Pocock's skills (the originals).** In Claude, open **Settings → Plugins → Add → Add marketplace**, choose GitHub, enter `mattpocock/skills`, then click **Add** next to **mattpocock-skills**.

Terminal or VS Code instead: `/plugin marketplace add mattpocock/skills`, then `/plugin install mattpocock-skills@mattpocock`.

**2. This plugin.** **Settings → Plugins → Add → Add marketplace**, GitHub, enter `bionicbutterfly13/icp-grill`, then click **Add** next to **icp-grill**.

Terminal or VS Code instead: `/plugin marketplace add bionicbutterfly13/icp-grill`, then `/plugin install icp-grill@icp-grill`.

Pick one route per plugin, not both: both gives you every command twice. Fully quit and reopen Claude after installing.

**Check it worked.** In your personal OS folder, type `/icp-grill:grill` and press Tab. Also check `/mattpocock-skills:grill-me` shows up.

## Use

Open your personal OS folder and run:

```
/icp-grill:grill raw/voc/calls/ ~/Downloads/survey-export.csv
```

Give it any mix of folders and files. No paths: it asks for them, or goes straight to the questions.

What happens:

- It lists every open line in your ICP (G1, G2...) and every file it found, with counts.
- It proposes filing outside files into the right `raw/` folder, and copies only on your yes.
- It shows a table: open line, evidence, source, proposed change. You approve row by row.
- Then the questions. Answer by typing or voice, point it at another file, or say skip.
- Your answers go to `raw/strategy/icp-interview-YYYY-MM-DD.md`, which stays out of git.
- At the end it rebuilds your ICP dossier page and tells you what is still open and what would close it.

## Rules it keeps

- Only customer data confirms who buys. Your own answers count as direction and stay flagged until data backs them.
- Customer quotes stay word for word.
- No client names or email addresses in your brand files.
- It never commits, pushes or marks your ICP final. You do that.

## Credits

Interview engine: Matt Pocock, [mattpocock/skills](https://github.com/mattpocock/skills) (MIT). ICP method, tags and quality rules: CXL's [Marketing Brain](https://github.com/conversionxl/cxl-marketing-brain), adapted from Nick Christensen's `icp-synthesis` (MIT).

## License

MIT
