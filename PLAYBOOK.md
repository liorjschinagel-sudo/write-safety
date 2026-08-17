# Recovery playbook

What I do when automation damages a collaborative document. The steps run in order. The rebuild is last on purpose: rebuilding before the diff destroys the evidence, and rebuilding while writes continue destroys the rebuild.

## 1. Detect

- Note how the damage surfaced: a failed verify pass, a diff alarm, or a human asking what happened to the document.
- Record the document, the time of detection, and the last sync run before it.
- Check whether other documents written by the same automation show the same symptom. One incident is rarely one document.

## 2. Stop writes

- Disable the writer. Kill the process, pause the schedule, revoke the token, whichever is fastest, then do the others.
- Confirm nothing else holds write access to the document: no second instance, no retry queue, no human-triggered manual run.
- Nothing below this line is safe while writes can still happen.

## 3. Snapshot current state

- Read or export the full document exactly as it stands, damage included, and store it with a timestamp.
- The damaged state is evidence. It shows which rule fired, or whether a new one is needed.
- Do not tidy anything by hand yet, and ask others in the document to hold off too.

## 4. Diff against last known good

- Last known good is the source of truth (in my case, the git knowledge base) plus the last verified render.
- Classify every difference into one of three buckets: damage from the automation, a legitimate human edit, or content the automation wrote correctly.
- The human-edit bucket is the one that matters most. The rebuild must preserve it, and finding it later is much harder than finding it now.

## 5. Operator-approved rebuild

- Never auto-rebuild. The automation that damaged the document does not get to decide what the document should say.
- Write a rebuild plan: the exact sections to restore, in order, with the human edits from step 4 folded in.
- A human reviews the plan against the snapshot and the diff, then either executes it by hand or approves each write individually.
- Verify the result by re-reading the full document and diffing against the plan. Only then re-enable the writer.

## 6. Post-incident: add the register row

- Fill in the WS-n template in [REGISTER.md](REGISTER.md): anti-pattern, symptom, safe alternative, evidence line with the date.
- Add the new rule number to the register table.
- Update the writer code to cite the new rule at the call sites it guards (see [docs/citing-rules.md](docs/citing-rules.md)).
- If the incident matched an existing rule instead, the citation was missing or ignored somewhere. Find that call site and fix it. The register only works if the writes go through it.
