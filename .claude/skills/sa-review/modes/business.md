# business: requirement alignment

Does the branch deliver what the work item asks for?

## 1. Find the work item

Use the first of these that gives an ID:

1. The argument: a plain ID (`1234`, `#1234`) or a link. In a link the ID is the number after `_workitems/edit/`, or the `workitem=` value.
2. The commit messages: every `#<number>` in `git log --format=%B BASE..HEAD`. If `.githooks/config/review-config.json` exists, use its `azure_devops.ticket_pattern` instead of `#<number>`.
3. Neither: ask the developer for the ID and end your turn.

Several IDs: review each one.

## 2. Fetch it

Call the `azure-devops` MCP server's `get_work_item` with `workItemId` as a number. Every work-item type works the same way.

| Field | Holds |
|---|---|
| `System.WorkItemType`, `System.Title`, `System.State` | Type, title, state |
| `System.Description` | Description |
| `Microsoft.VSTS.Common.AcceptanceCriteria` | Acceptance criteria |
| `Microsoft.VSTS.TCM.ReproSteps` | Repro steps (bugs) |

The values are HTML. If a field you need is missing, call again with `fields` listing it by name.

If the server is not connected or the call fails, say so, ask the developer to check the ID, connect the server or paste the title and criteria, and end your turn. In `mr` mode, or when another ID was found, carry on instead and name the missing item under `Not reviewed`. Do not work out the requirements from the commits or the code: that only checks the branch against itself.

## 3. Judge it

| Type | Judged against |
|---|---|
| User Story, Feature | Each acceptance criterion |
| Bug | The root cause is fixed, not only the symptom, and it is guarded against coming back |
| Task, other | The described work is done |

- **ALIGNED**: the code does it, and you followed the path from the user's action to the data and back. If the other side is in another repository, follow it as far as the API call or endpoint, and list the rest under `Not reviewed`.
- **PARTIAL**: some of it works, or it works on one side only. Say what is missing.
- **NOT ADDRESSED**: nothing in the branch does it.

For a bug, walk the repro steps through the code as it is now. If any of them still leads to the defect, it is PARTIAL at best. A disabled button does not fix something the server allows.

If the item has no acceptance criteria, judge it against the description and say so.

## 4. Write it

```markdown
## Requirement Alignment
- #1234 [User Story] "Title": PARTIAL — 1 of 3 criteria met
  - "Criterion in short": ALIGNED — path/to/file:line does it
  - "Criterion in short": PARTIAL — path/to/file:line does X, but Y is missing
  - "Criterion in short": NOT ADDRESSED — no code writes the audit log
```

- The item's own status is ALIGNED only when every criterion is, and NOT ADDRESSED only when every criterion is. Anything between is PARTIAL.
- Every ALIGNED and PARTIAL line has the file and line that proves it.
- In `business` mode, Technical Findings holds only defects that make a criterion fail in practice. Leave general code quality to `tech`.
- If part of the branch matches no criterion, say so in one line of the summary.
