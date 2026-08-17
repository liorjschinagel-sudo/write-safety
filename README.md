# Write-Safety

A failure-mode register for automation that writes into collaborative documents, purchased one production incident at a time.

I ran an AI-operated sync between a git knowledge base and a team's live chat canvases through a product launch. The platform's write API destroyed data in ways its documentation never mentioned: section replaces that insert instead of replace, table updates that spawn phantoms no API call can remove, parallel writes that race a stale section map and wipe everything, a dynamic-date object that corrupts its neighbors. Each incident became a numbered rule. This is the register, generalized.

## Quickstart

There is nothing to install and nothing to build. The repo is three documents.

1. [REGISTER.md](REGISTER.md) is the register itself: four worked rules, WS-1 through WS-4, and a blank template for adding the next one.
2. [PLAYBOOK.md](PLAYBOOK.md) is the recovery playbook for the moment a write goes wrong.
3. [docs/citing-rules.md](docs/citing-rules.md) is the pattern that makes the register useful: automation cites rules by number before write calls, and two design rules prevent most incidents from happening at all.

To list every rule in the register:

    grep "^## WS-" REGISTER.md

If you run automation that writes into documents other people edit, read the two design rules in [docs/citing-rules.md](docs/citing-rules.md) first. They would have prevented three of my four incidents.

## How it works

Every rule in the register has the same four parts.

- The anti-pattern: what the automation actually did, stated precisely enough to recognize in a code review.
- The symptom: what the document looked like afterward, because the symptom is what you see first.
- The safe alternative: what to do instead, specific enough to implement.
- Evidence: the production incident that paid for the rule, with a date.

The register grows one way only. An incident happens, the playbook in [PLAYBOOK.md](PLAYBOOK.md) runs, and the final playbook step adds a row. I do not add rules speculatively. A rule that never cost anything is usually wrong about what matters.

The rules earn their keep when other automation cites them. Before a write call, the code names the rule it is defending against (WS-1, WS-3) in a comment or a named guard, so the reason survives refactors and staff turnover. [docs/citing-rules.md](docs/citing-rules.md) shows the pattern with two worked examples, along with the two design rules that sit above the whole register: diff-before-write, so an unchanged document gets zero writes, and stop-and-flag, so a conflict routes to a human instead of resolving itself.

No vendor is named here. The four failure modes came from one write API, but I have seen cousins of each in others, so the register describes the behavior, not the vendor.

## License

MIT. See [LICENSE](LICENSE).
