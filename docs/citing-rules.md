# Citing rules from code

A register nobody reads is a diary. The rules in [REGISTER.md](../REGISTER.md) earn their keep when the automation that writes into documents cites them by number, inline, at the call sites they guard. The citation does two jobs: it makes the guard code self-explaining in review, and it makes the register searchable from the code (grep for WS-3 and you find every place that defends against it).

The pattern is simple: before a write call, name the rule you are defending against, either in a comment on the guard or in the name of the guard function itself. If a reviewer sees a raw write call with no citation, that is the finding.

## Worked example 1: replacing a section

This is the write path that WS-1 and WS-3 exist for. Pseudo-code:

    def replace_section(doc, section_key, new_body):
        # WS-1: the platform's replace verb inserts instead of replacing.
        # Never call it. Delete, verify, insert.
        section_map = fetch_section_map(doc)
        old = section_map.find(section_key)
        if old is not None:
            delete_section(doc, old.id)
            # WS-3: never reuse a section map across writes.
            section_map = fetch_section_map(doc)
            if section_map.find(section_key) is not None:
                # WS-1: the delete did not land. Do not insert on top of it.
                return stop_and_flag(doc, rule="WS-1")
        insert_section(doc, position_for(section_key), new_body)

Two things to notice. The replace verb never appears; the comment explains why, and the rule number points at the full incident writeup. And the section map is re-fetched between the delete and the check, because WS-3 taught me that a map is stale the moment any write succeeds.

## Worked example 2: syncing a table

This is the write path that WS-2 exists for, wrapped in the two design rules described below. Pseudo-code:

    def sync_table(doc, table_key, rendered_table):
        current = read_section(doc, table_key)
        if current is not None and current.body == rendered_table:
            # diff-before-write: unchanged content gets zero writes.
            return NO_WRITE
        if has_unmapped_tables(doc):
            # WS-2: a phantom table already exists. No API call removes it,
            # and writing more only multiplies it. Operator rebuild only.
            return stop_and_flag(doc, rule="WS-2")
        if current is not None:
            # WS-2: never update a table in place.
            delete_section(doc, current.id)
            verify_deleted(doc, current.id)
        insert_section(doc, position_for(table_key), rendered_table)

The phantom check runs before any write, not after, because by the time a phantom is observable the safe move is to stop, not to clean up.

## The two design rules

Most incidents never happen if the writer follows these two rules. They sit above the register: the register catches specific platform behaviors, these two remove whole classes of them.

### Diff-before-write

An unchanged document gets zero writes. Render what the document should contain, read what it actually contains, and write only the sections that differ. A sync run over an unchanged source makes no API calls at all.

This buys three things. Sync runs are idempotent, so a crashed run can simply be re-run. Write volume is proportional to change, so a bug in the writer touches few documents instead of all of them. And every register rule fires less often, because the rules can only trigger on writes and most runs make none.

### Stop-and-flag

Conflicts never auto-resolve. If the document differs from last known good in a way the sync did not produce (a human edit, a phantom table, anything unexplained), the sync stops writing that document and flags it to a human. It keeps syncing other documents; it does not guess about this one.

In code this is the stop_and_flag call in both examples above. In practice the flag goes to whoever owns the document, with the diff attached. The human either folds the edit into the source of truth or discards it, and the sync resumes on the next run. The recovery half of this rule lives in [PLAYBOOK.md](../PLAYBOOK.md).
