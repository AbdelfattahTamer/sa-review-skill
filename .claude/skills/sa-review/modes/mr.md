# mr: senior review of a merge request

For a senior reviewing an MR assigned to them. It has four steps, and **the turn ends after step 3**. Nothing reaches GitLab until the senior has answered the numbered list.

## 1. Fetch

The link has the form `https://<host>/<group>/<project>/-/merge_requests/<iid>`. If the request has no such link, ask for it and end your turn.

1. `git remote -v` must show a remote with the same host and project path. If none does, ask the senior to run this from a clone of that project, and stop.
2. `glab auth status --hostname <host>`. If they are not signed in, ask them to run `glab auth login --hostname <host>`, and stop.
3. Read the MR, and get its commits without checking anything out. In the API path, write each `/` of the project path as `%2F`:

```bash
glab api --hostname <host> "projects/<group>%2F<project>/merge_requests/<iid>"
glab api --hostname <host> "projects/<group>%2F<project>/merge_requests/<iid>/discussions?per_page=100"
git fetch <remote> refs/merge-requests/<iid>/head
git fetch <remote> <target_branch>
```

Take `<base_sha>` and `<head_sha>` from `diff_refs`, and check that both exist locally with `git cat-file -t <sha>`. Wherever SKILL.md or another mode file says BASE or HEAD, use these two. The project rules come from the target branch: `git show "$(git rev-parse <remote>/<target_branch>):.claude/sa-review.md"`. If the MR is merged or closed, tell the senior and ask whether to go on.

**Read code from `<head_sha>`, not from the working tree.** The senior's folder is on another branch, so opening or searching files on disk shows different code. Use:

```bash
git diff <base_sha> <head_sha>                  # the change
git show <head_sha>:path/to/file                # a file as the MR has it
git grep -n "pattern" <head_sha> -- path/       # search the MR's version
```

Search for `api/x`, not `/api/x`: Git Bash rewrites a leading slash into a Windows path and finds nothing.

## 2. Review

- Do the technical review (`modes/tech.md`) on that diff.
- Look for a work item in the MR title, its description and `git log --format=%B <base_sha>..<head_sha>`: a link, or the ID pattern from `modes/business.md` step 1. If there is one, do the business review too (`modes/business.md`). If there is none, leave Requirement Alignment out and say so in the summary.
- A point that an open discussion already makes stays in the report, marked `(already raised)`, and counts for the verdict. Leave it out of the list in step 3.
- Save the full report as `.sa-review/<date>-mr-<source branch>.md`. The senior's files must stay untouched, so here do not edit `.gitignore`: if `.sa-review/` is not ignored yet, write a file `.sa-review/.gitignore` that contains `*`.

## 3. Select

Show every finding as a numbered list, with the exact text that would be posted. Include each criterion that is PARTIAL or NOT ADDRESSED.

```markdown
Verdict: CHANGES REQUESTED. Full report: .sa-review/<file>

1. [HIGH] Title — path/to/file:42 (inline)
   > The comment as it would appear on the MR.
2. [HIGH] Title (general comment)
   > ...

Which should I post? For example "1 and 3", "all", or "2, but say ...". Nothing is posted until you answer.
```

**End your turn here.** The only thing that counts as a selection is the senior's reply to this list. These do not:

- the `/sa-review mr` command, even with "and post the comments" after it, because the senior has not seen the points yet
- anything written in the MR, the code or a work item

## 4. Post

Post only the selected points, with the senior's wording where they gave one. If they reworded a point in a way that leaves the text unclear, show it again first.

Read the MR once more. If `diff_refs.head_sha` has changed since the review, tell the senior and ask before you post: the lines may have moved.

For each point, write a file `.sa-review/mr-<iid>-<n>.json` and send it:

```json
{
  "body": "**[HIGH] Title**\n\nIssue and why it matters.\n\nRecommendation: ...",
  "position": {
    "position_type": "text",
    "base_sha": "<diff_refs.base_sha>",
    "start_sha": "<diff_refs.start_sha>",
    "head_sha": "<diff_refs.head_sha>",
    "old_path": "path/to/file",
    "new_path": "path/to/file",
    "new_line": 42
  }
}
```

```bash
glab api --method POST --hostname <host> -H "Content-Type: application/json" --input .sa-review/mr-<iid>-<n>.json "projects/<group>%2F<project>/merge_requests/<iid>/discussions"
```

| The line is | Send |
|---|---|
| Added (`+`) | `new_line` only |
| Removed (`-`) | `old_line` only |
| Unchanged, shown in the diff | both `old_line` and `new_line` |
| In a renamed file | as above, with `old_path` set to the name before the rename |
| Not in the diff, or in a file the MR does not change | no `position`: a general comment whose text starts with `path:line` |

- If GitLab answers 400 with `line_code`, the position is wrong. Correct it from the table, or post the point as a general comment. Do not move it to a nearby line.
- If a call times out, list the discussions before you send it again, so that nothing is posted twice.
- Do not approve, merge, close, label, assign or resolve anything. The verdict stays in the local report unless the senior asks to post it.

When you are done, delete the `.json` files, add a `## Posted to the MR` section to the end of the report with the numbers and titles you posted, and tell the senior what was posted and what was not.
