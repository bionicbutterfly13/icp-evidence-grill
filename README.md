# ICP Evidence Grill

A Claude Code project skill that imports avatar research into CXL’s ICP format. CXL’s method generates the draft and tags inferences. The extension uses Matt Pocock’s Grill Me to ask one question at a time, suggest the most likely answer, and update the same ICP with the answer the user accepts or revises. No automatic publishing.

## Install

1. Install [Matt Pocock’s skills](https://github.com/mattpocock/skills#installation-30-second-setup) first. The interview uses the `grilling` and `domain-modeling` skills behind Grill Me and Grill With Docs.

   ```sh
   claude plugin install mattpocock-skills@claude-plugins-official
   ```

   If Claude Code reports that the official marketplace is missing, run `claude plugin marketplace add anthropics/claude-plugins-official` and retry the install. If the plugin is already available in the project, skip this step.
2. Set up [CXL Marketing Brain](https://github.com/conversionxl/cxl-marketing-brain) using its Claude plugin **or** the starter repo, not both. You don't need a completed dossier.
3. Download the source ZIP for a specific reviewed commit or release of this repository. Inspect `skills/icp-evidence-grill/SKILL.md` and copy it to `.claude/skills/icp-evidence-grill/SKILL.md` inside your CXL workspace. If that file already exists, review the differences before replacing it.
4. Open Claude Code in that workspace and invoke the skill. Reopen the session if it doesn't appear.

## Use

```
/icp-evidence-grill ./outside-icp.md ./customer-notes.md
```

You can paste text, specify local files, or give it a local folder and select files from that folder. You can also give it a Google Doc link if Claude Code already has a Google Drive or Docs connector with read access to that document. If it cannot read the link, paste the text or download a local copy. Drive folders and other types of URL are not supported. Start the skill explicitly with `/icp-evidence-grill`; it does not run automatically. An outside ICP is a starting hypothesis, not customer evidence. A preview and approval are required before writing. The skill updates the chosen local Markdown dossier, not its HTML or published version.

See the [fictional smoke test](SMOKE-TEST.md) for the installation and behavior checks. This is a Claude Code project skill; Hermes is not verified.

## Terms

The words the skill uses, and what they mean.

| Term | Meaning |
|---|---|
| Anchor customer | The one customer the ICP models. The user names them; the default suggestion is the payer with the highest customer value. "Who buys now" is built mainly from this customer. |
| Supporting payer | Any other payer. Used to confirm or contradict a trait of the anchor customer, not to define the ICP on its own. |
| Direct value | What a payer paid themselves, across every selected payment source. |
| Referral value | What the payers a customer referred paid. Each referred payer keeps their own direct value; nothing is counted twice. |
| Customer value | Direct value plus referral value. Payers are ranked by it. |
| Referral link | A `referred by <label>` note tying a referred payer to the customer who brought them in. Kept in the private label file. |
| Label | Initials or a short code that stands in for a client's name in chat, tool output and the ICP. The name-to-label key stays in a gitignored file. |
| Coverage | The date range a payment source covers. A total limited by coverage is a floor, not lifetime value. |
| `record` | An answer shown by a selected payment record or document, cited. Only `record` answers can resolve a "Who buys now" field. |
| `owner recall` | An answer from the user's memory, not yet backed by a record. The skill names the record that would back it. |
| `record + recall` | An answer a record backs in part (for example, 16 months of a longer relationship). The skill says which part. |
| Gap (G#) | One open ICP line: tagged (inferred), (vague), hypothesis, proxy or (gate), a blank field, or an open "To validate" row. |

## Credits and license

Inspired by [Matt Pocock's interview techniques](https://github.com/mattpocock/skills). Works with [CXL Marketing Brain](https://github.com/conversionxl/cxl-marketing-brain), whose ICP method credits Nick Christensen. This repository's original material is [MIT licensed](LICENSE); dependencies retain their own terms.
