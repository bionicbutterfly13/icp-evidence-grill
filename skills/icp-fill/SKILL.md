---
name: icp-fill
description: Fill the open tags in the Marketing Brain ICP (wiki/brand/icp.md). Reads the folders or files the user names, maps what they prove onto each (inferred), (vague), hypothesis, proxy and (gate) line, then grills the user on what is still open. Use when the user asks to fill gaps in their ICP, confirm inferred ICP lines, or "grill me on my ICP". Not for generic plans or code: those use Matt Pocock's grill-me and grill-with-docs as written.
argument-hint: "[path ...] folders or files to map onto the ICP"
---

# ICP fill

Turns an ICP full of tags into one backed by sources. Two passes: **map** your documents onto the open lines, then **grill** you on what they could not settle. Every answer is either a fact from you or a pointer to another source.

## 0. Check the dependencies

Stop and tell the user what to install if any of these is missing. Never substitute your own version.

| Needs | Check | If missing |
|---|---|---|
| Matt Pocock's `grilling` and `domain-modeling` skills (the engines behind his `grill-me` and `grill-with-docs`) | Both appear in the available skills, as `mattpocock-skills:grilling` and `mattpocock-skills:domain-modeling` | Install `mattpocock-skills` (see this plugin's README) |
| CXL Marketing Brain | `wiki/brand/icp.md` exists and is filled | Template only: run `/marketing-brain:icp-dossier` first |
| CXL rules | `frameworks/quality-rules.md` (else the marketing-brain plugin copy) | Run `/marketing-brain:setup` |

Read `wiki/brand/icp.md`, `frameworks/quality-rules.md` and the `marketing-brain:icp-synthesis` skill in full. Their rules win over anything here. If `.claude/folders.json` exists, use its mapped folder names.

## 1. Build the gap list

List every line in `icp.md` tagged **(inferred)**, **(vague)**, **hypothesis**, **proxy** or **(gate)**, every blank field the template expects, every row in "To validate" and "Open tags", and every place where "Who buys now" and "Who you want next" disagree. Number them G1, G2... with section and current text. This list is the whole scope: say how many there are.

## 2. Map the documents

The arguments are sources: folders, files, web links, or text pasted into the chat. None given is fine.

1. **Offer what is already in their folder.** List every file under `raw/` (its subfolders and loose files at the top) that the ICP's "Sources" section does not cite yet. Skip `raw/voc/example/` and `raw/brand/example/`. Show the count and the list, and ask which to bring in: all, some, or none.
2. **Enumerate** every file under each path they gave, plus the ones they picked, with a shell listing (`find`), not by eye. Show the count and the list. Read every file and link in full; say which you could not read (scans, binaries, blocked pages) and why. Save each link and paste as a dated file in its `raw/` folder, so it can be cited.
3. **Classify** each file by the CXL folders: customer evidence (`raw/voc/`), the brand's own copy (`raw/brand/`), strategy (`raw/strategy/`), performance (`raw/performance/`). Only customer evidence can confirm who buys. Brand copy never counts as their words. Strategy is direction only.
4. **File it.** A file outside `raw/` gets proposed into its matching folder. Copy only after a yes, so every Source line cites a path in the repo. Never move or delete the original.
5. **Map** each gap to what the files show, one row each:

   `G# | ICP line | evidence (verbatim) | source file:line | proposal: confirm / rewrite / cut / still open`

   A quote stays verbatim, grammar and slang intact. A file that contradicts a line gets its own row: show both, do not pick.
6. **Apply** only the rows the user approves. A confirmed line loses its tag and gains its source. Rows marked still open go to step 3.

## 3. Grill on what is left

Load `mattpocock-skills:grilling` and `mattpocock-skills:domain-modeling` with the Skill tool and follow them, with these ICP rules on top (they win where the two disagree):

- **One question per message,** in plain words, short enough to answer by voice. This replaces grilling's numbered rounds.
- **Every question fills a gap.** Name the G# and the ICP line it fills in a few words, give your recommended answer with its source, then ask. Upstream first: who buys and what triggers the purchase, then pains, objections and their words.
- **Three ways to answer:** state the fact, point to a source (a path, URL or paste: read it and map it as in step 2), or skip (the line keeps its tag).
- **Ask for one real case:** one buyer, one trigger, one decision. Describe clients without names ("a founder running a 10-person agency"). Push back on a vague answer: ask for the number, the date, the words actually said.
- **Cross-check against the documents** the way domain-modeling cross-checks code: when an answer contradicts a mapped file, say so and ask which is right.
- **Sharpen terms** the way domain-modeling does ("client" or "buyer"? "agency" or "consultancy"?), but write no `GLOSSARY.md` or ADR files. Resolved terms go in the interview log.
- **Owner answers are direction, not customer evidence.** A line backed only by the interview is tagged `owner, YYYY-MM-DD` and stays in "To validate" until data in `raw/voc/` backs it. Strategy ("who I want next") goes under "Who you want next", never "Who buys now".
- **After each answer:** show the one-line edit it implies (`G# | current | new | source`), apply on a yes, then the next question.
- Every 5 to 7 questions, one line: gaps closed, gaps open.
- Stop when every gap is closed or skipped, or the user says stop.

## 4. Record

- Append each question and answer to `raw/strategy/icp-interview-YYYY-MM-DD.md` (local date from a tool). Confirm the folder is gitignored with `git check-ignore`. Replace any client name with a label before writing.
- Never write an email address outside `raw/voc/`.

## 5. Finish

1. Update "Sources", "To validate" and "Open tags" in `icp.md` to match the file.
2. Run the CXL quality gate (quality-rules rule 8) on the lines you touched.
3. Follow the `marketing-brain:brand-sync` skill to rebuild `projects/marketing-brain/outputs/icp-dossier.html` and check the other brand files.
4. Report: gaps at start, closed from documents, closed from the interview, still open, and the one input that would close each open gap.

## Guardrails

- Never invent a customer, quote, metric or source. Blank beats guessed.
- Never mark the ICP final or a gate passed for the user.
- Never commit, push or publish. The user does that.
- No em dashes in anything written to the repo (personal OS rule).

Credits: the interview engine is Matt Pocock's `grilling` and `domain-modeling` ([mattpocock/skills](https://github.com/mattpocock/skills), MIT). The ICP method and tags are CXL's Marketing Brain, adapted from Nick Christensen's `icp-synthesis`.
