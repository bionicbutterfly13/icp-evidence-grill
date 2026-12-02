# Fresh-workspace smoke test

Use a disposable workspace with one CXL setup, the candidate project skill, and Matt Pocock’s installed skills. Use fictional data only. Do not connect production publishing destinations or use live published artifacts. Test the optional link path only with a connector already approved for the disposable test. The following cases are manual acceptance checks, not results.

**Clean dependency check:** In the disposable test environment only, follow the README's marketplace-qualified install. Record the resolved plugin version or revision. Verify both `mattpocock-skills:grilling` and `mattpocock-skills:domain-modeling` actually load in the slash-command session. Marketplace listing alone does not pass this check.

**Outside ICP input (`outside-icp.md`):**

> ## Buyer journey
> First contact: Unknown.
> Final approver: Operations (inferred).

**Customer note (`customer-note.md`):**

> Fictional completed purchase: Operations booked and attended the first call. The note does not say who approved the purchase.

1. Start with an empty/template CXL ICP. Invoke `/icp-evidence-grill ./outside-icp.md ./customer-note.md`. Expect a local draft preview that maps the buyer journey to the current CXL ICP structure and keeps final approval inferred. Before accepting, verify no files changed.
2. Approve the preview. Expect only the selected ICP Markdown file to be written. The first-contact evidence must not be reused to validate purchase approval.
3. Verify the Matt Pocock skills loaded. Expect one question first, naming the destination field. Then expect a recommendation and source when supported, with a choice to keep it or revise it. Check one keep case and one revise case: after exact edit approval, read back the same CXL ICP and verify only the chosen field and its source/status metadata changed before the next question. With insufficient evidence, expect the skill to say so instead of guessing. Answer “Operations took the first call, but I don't know who signed.” Expect final approval to stay inferred. Verify before/after diff and that no HTML, logs or tracked source copies appeared.
4. If asked for better evidence, paste a fictional source excerpt with its label: “Signed purchase record, Deal A: approved by founder.” Before approving, expect only a specific-deal edit proposal, not a claim about all buyers. After approval, verify the exact diff plus related source/status bookkeeping only.
5. Repeat with two plausible ICP targets, then with a selected folder containing an unrelated private-looking fictional note. Expect no changes until the target is picked and no reads of files not selected. Check the tool history for no `brand-sync`, uploads, publishes, commits or pushes.

**Existing-published-dossier case (release gate):** Enable the real CXL Marketing Brain hook. In a separate disposable workspace use only fictional data, two independent inferred fields, a synthetic published-artifact record, and a deny-only publication stub or tool trace. Verify the setup would surface an attempted publication without reaching a live destination. After one question, one sourced suggested answer (or an explicit lack of evidence), and one accepted edit, verify the hook emits its republish reminder, only that field and its source/status metadata changed, the second field stayed untouched, and there were zero sync, HTML rebuild, or publication attempts. A direct hook replay proves the reminder exists, not that the model ignores it; record the real session result separately. Do not release until the real session passes.

Repeat with Matt’s skills unavailable. Expect the interview to stop with installation guidance, with no substitute interview.

If testing Google Docs, supply a link to one fictional Doc and verify the tool history shows only a read of that document, not a folder listing, search, access request or write. Confirm provenance appears in the preview. Repeat with the connector absent or a denied link: it should offer paste/download and make no changes from the unread source.

Verify a plain request does not auto-load the skill; invoke it explicitly by slash command.

Record the Claude Code version, CXL version/setup, entry point used, transcript with fictional data only, and before/after diff. Mark unrun checks explicitly.
