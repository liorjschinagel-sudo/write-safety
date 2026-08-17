# The register

Rules for automation that writes into collaborative documents. Each rule was paid for by a production incident. Automation cites rules by number before write calls (see [docs/citing-rules.md](docs/citing-rules.md)), and new rules are added with the template at the bottom, only after an incident, never speculatively.

Dates below are placeholders standing in for the real incident dates.

| Rule | Failure mode | Safe alternative |
|------|--------------|------------------|
| [WS-1](#ws-1-section-replace-inserts-instead-of-replacing) | A section replace inserts instead of replacing | Delete by id, verify, then insert |
| [WS-2](#ws-2-a-table-update-spawns-phantom-duplicates) | A table update spawns phantom duplicates that no API call can remove | Never update a table in place; delete, verify, insert |
| [WS-3](#ws-3-parallel-writes-race-a-stale-section-map) | Parallel writes in one batch race a stale section map and wipe the document | One write per request, fresh section map before each |
| [WS-4](#ws-4-a-dynamic-date-object-corrupts-its-neighbors) | A dynamic date object corrupts neighboring sections | Write dates as plain text |

## WS-1: Section replace inserts instead of replacing

Anti-pattern: the sync targeted a section by id and called the platform's replace operation with the new body, trusting the verb. The call returned success. The platform inserted the new body next to the old one and kept both.

Symptom: the document grows a duplicate of every section the sync touched. The old text sits directly beside the new text, close enough that a skim misses it. Every further sync run stacks another copy, so a document synced hourly has tripled by lunch.

Safe alternative: do not trust the replace verb. Delete the old section by id, re-read the document to confirm the section is gone, then insert the new body. Three calls instead of one, and the document is in a known state after each of them.

Evidence: production incident, 2025-03-04.

## WS-2: A table update spawns phantom duplicates

Anti-pattern: the sync updated a table by re-sending the whole table block through the platform's table update call whenever any cell changed.

Symptom: a second copy of the table appears below the first. The copy has no id in the section map, so no delete call can address it. Every subsequent update adds another. The phantoms are visible to every human in the document and invisible to the API.

Safe alternative: never update a table in place. Treat the table as ordinary content: delete the section that contains it by id, verify the deletion by re-reading, then insert a fresh section with the newly rendered table. If a phantom already exists, stop all writes to that document and go to [PLAYBOOK.md](PLAYBOOK.md); the only removal path I have found is an operator rebuilding the document by hand.

Evidence: production incident, 2025-03-18.

## WS-3: Parallel writes race a stale section map

Anti-pattern: the sync batched several section operations into one request. Every operation in the batch was computed from the same section map, fetched once before the batch. Each operation invalidated the ids the next one relied on.

Symptom: the document is reduced to its title. Everything else is gone. There is no error anywhere; every operation in the batch reported success against a map that no longer described the document.

Safe alternative: one write per request. Re-fetch the section map after every write and recompute the next operation against the fresh map. Put a lock around the whole writer so nothing else interleaves. This is slower, and slow is fine, because the document survives.

Evidence: production incident, 2025-04-02.

## WS-4: A dynamic date object corrupts its neighbors

Anti-pattern: generated content included the platform's dynamic date object inline, the kind that re-renders as the current date whenever the document is viewed.

Symptom: the write succeeds and the section looks correct. Later, on a platform-side re-render, the sections adjacent to the date object lose formatting or content. The corruption appears hours after the write that caused it, which makes it expensive to trace back.

Safe alternative: write dates as plain text and let the sync refresh them on its own schedule. Ban platform dynamic objects from generated content entirely. If a human adds one by hand, the diff step will mark that section as changed; leave the section alone and route it to an operator (stop-and-flag, see [docs/citing-rules.md](docs/citing-rules.md)).

Evidence: production incident, 2025-04-11.

## Rule template (copy for WS-n)

Anti-pattern: what the automation did, stated precisely enough to recognize in a code review.

Symptom: what the document looked like afterward.

Safe alternative: what to do instead, specific enough to implement.

Evidence: production incident, YYYY-MM-DD.
