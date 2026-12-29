# tech: technical review

A broad pass over the branch, across every concern in the matching checklists. It needs no work item, so leave out Requirement Alignment and do not look one up.

1. Get the scope (SKILL.md, section 3).
2. Read the matching checklists (section 4).
3. Go through each checklist heading by heading against the changed code. A heading with nothing to report needs no mention.
4. Look for problems between files as well: a renamed field that another file still reads, a method whose callers were not updated, a rule in a configuration file that now covers the new code.
5. Check new logic for tests, unless the project rules say otherwise.
6. Write the report.

If something needs more depth than a broad pass allows, name the mode that covers it (`security`, `perf` or `deps`) in the recommendation.
