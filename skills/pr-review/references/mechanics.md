# Mechanics

Getting the diff right, and the `gh` surface for reading a PR and posting findings.

Verified live against `gh 2.98.0` on 2026-08-26. Items marked ⚠️ are behaviors that differ from
what you'd reasonably assume.

## Contents

- Resolving the diff
- Reading the PR
- Posting
- Suggested changes
- Replying and resolving
- Large PRs
- Local review with no PR
- Failure modes
- Recent changes that break older recipes

## Resolving the diff

⚠️ **Two-dot is wrong and it fails silently, with phantom deletions.** It compares the two
_tips_, so every commit that landed on the base after the branch point appears **inverted** — a
file added on main shows up as a deletion by the PR. A reviewer reading that writes findings
about code the PR never touched.

```bash
git diff main..HEAD   --stat   # feature.txt | 1 +   unrelated.txt | 1 -   ← PHANTOM
git diff main...HEAD  --stat   # feature.txt | 1 +                          ← correct
```

Three equivalent correct forms:

```bash
git diff main...HEAD
git diff --merge-base main HEAD            # clearer intent
git diff "$(git merge-base main HEAD)" HEAD
```

**Always `git fetch origin` first and diff against `origin/<base>`**, never the local branch —
a stale ref produces a merge base that predates squash-merged work and inflates the diff.

**Never hardcode `main`.** The base is per-PR, not per-repo: a stacked PR targets its parent
branch, so resolving to the repo default silently includes the parent PR's work.

```bash
gh pr view <n> --json baseRefName --jq .baseRefName          # authoritative when a PR exists
gh repo view --json defaultBranchRef --jq .defaultBranchRef.name
git remote set-head origin --auto && git symbolic-ref --short refs/remotes/origin/HEAD
```

✅ **`baseRefOid` is the merge base, not the moving base tip.** It stays put when the base branch
advances, so `git diff <baseRefOid>...HEAD` is a safe local equivalent of the PR diff.

**After a force-push**, GitHub re-anchors existing threads rather than orphaning them, but your
local clone goes stale silently. Re-run `git fetch origin && git reset --hard origin/<head>` or
`gh pr checkout <n> --force`, and re-read `headRefOid` before posting anything.

## Reading the PR

```bash
gh pr view <n> --json number,title,body,author,baseRefName,baseRefOid,headRefName,\
headRefOid,changedFiles,additions,deletions,files,commits,isDraft,mergeable,\
closingIssuesReferences,labels
```

`gh pr view --json` with no value prints the full field list. `files[]` gives
`{path, additions, deletions, changeType}`; `commits[]` gives `{oid, messageHeadline, authors}`.

⚠️ **`--json reviews` returns only review _bodies_, never inline comments.** For those:

```bash
gh api repos/{o}/{r}/pulls/{n}/comments --paginate    # flat list
```

**Checks:** `gh pr checks <n> --json name,state,bucket,link`. Exit codes: `0` pass, `1` fail,
`2` cancelled, `4` auth required, **`8` pending**. But per the workflow, don't gate on these —
run the tooling locally.

## Posting

**Default here: a plain issue comment.** That's what every working example in this org does, and
inline review comments are absent from every repo you author.

```bash
gh pr comment <n> --body-file review.md
```

⚠️ **Never `--approve` or `--request-changes`.** A review state can satisfy or block branch
protection in ways nobody asked for.

⚠️ **`gh pr review` cannot post inline comments** — its only flags are `--approve`, `--comment`,
`--request-changes`, `--body`, `--body-file`. All inline work goes through `gh api`.

### When you do want inline comments

Batch them into one review — one notification, one atomic unit:

```bash
gh api repos/{o}/{r}/pulls/{n}/reviews --input - <<EOF
{
  "body": "Summary.",
  "event": "COMMENT",
  "comments": [
    {"path":"app.py","line":16,"side":"RIGHT","body":"..."},
    {"path":"app.py","start_line":15,"start_side":"RIGHT","line":17,"side":"RIGHT","body":"..."},
    {"path":"app.py","line":6,"side":"LEFT","body":"On the removed line."}
  ]
}
EOF
```

- `line` is the **line number in the file**, not a diff position. The old `position` counter is
  legacy.
- `side` defaults to `RIGHT`; use `LEFT` to comment on a deleted line.
- Omit `event` entirely to leave the review **pending** (a draft only you can see).
- ⚠️ **Omit `commit_id`** so GitHub defaults to the latest — see the stale-SHA trap below.

⚠️ **`subject_type: "file"` is rejected inside a review batch** and works only on the standalone
endpoint, so a file-level comment cannot be batched:

```bash
gh api repos/{o}/{r}/pulls/{n}/comments \
  -f commit_id=<sha> -f path=util.py -f subject_type=file -f body="No tests for this file."
```

## Suggested changes

The highest-acceptance output format available — one click to apply.

````
```suggestion
    q = "SELECT * FROM users WHERE id = ?"
```
````

The commented range is what gets **replaced**; the fence is what replaces it.

- ⚠️ **Line counts need not match.** A 3-line suggestion on a 1-line comment works. An **empty
  fence deletes** the commented lines.
- ⚠️ **The API does not validate suggestion content at all.** A malformed suggestion returns
  200 and simply fails to apply in the UI. There is no error to catch — get the range right at
  construction time.
- Suggestions only apply to lines in the diff.

## Replying and resolving

```bash
gh api repos/{o}/{r}/pulls/{n}/comments/<comment_id>/replies -f body="..."
```

Prefer the `/replies` sub-resource — the `in_reply_to` parameter on the main comments endpoint
silently drops every other field.

**Resolving is GraphQL only.** Get thread IDs, then resolve:

```bash
gh api graphql -f query='
query($owner:String!,$repo:String!,$num:Int!){
  repository(owner:$owner,name:$repo){ pullRequest(number:$num){
    reviewThreads(first:100){ nodes{ id isResolved isOutdated path line subjectType
      comments(first:10){ nodes{ databaseId author{login} body } } } } } } }' \
  -f owner=OWNER -f repo=REPO -F num=NUM     # note -F for the integer

gh api graphql -f query='mutation($t:ID!){resolveReviewThread(input:{threadId:$t}){thread{isResolved}}}' -f t=PRRT_…
```

## Large PRs

A 97-file PR produces roughly 126 KB of diff — about 32k tokens. A 300-file PR is past any sane
single-pass budget.

```bash
gh api "repos/{o}/{r}/pulls/{n}/files?per_page=100" --paginate --slurp | jq '[.[][]]'
```

- `per_page` defaults to **30** and clamps at **100**. The response caps at **3000 files**.
- ⚠️ `--slurp` cannot be combined with `--jq` or `--template`. Pipe to external `jq`.
- ⚠️ **`patch` is absent for binary files and files over the size cap.** Handle `null` or you
  crash on a lockfile.

**Chunking strategy:** pull `files` for metadata only, rank by risk, then fetch the patch
per-file rather than swallowing the whole diff. Filter noise at the source with
`gh pr diff --exclude 'package-lock.json' --exclude 'vendor/*'`.

## Local review with no PR

```bash
git fetch origin
BASE=$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null || echo origin/main)
git diff --merge-base "$BASE" HEAD    # committed branch work
git diff HEAD                         # staged + unstaged
git status --porcelain                # the ONLY way to see untracked files
```

⚠️ **Three-dot and `--merge-base` exclude the working tree entirely** — they are strictly
commit-to-commit. Reviewing everything in flight needs all three commands above. A skill that
runs only the merge-base diff silently reviews none of the uncommitted work, which for a pre-PR
review is often the entire point.

With no PR there is nowhere to post — findings go to stdout. Detect the case with
`gh pr view --json number` before attempting a post, and don't offer to create a PR just to have
somewhere to comment.

## Failure modes

⚠️ **A batched review is atomic. One bad line number discards every finding in it** — 422, and
nothing lands. **Pre-validate every path and line against the diff before posting**, or fall
back to individual comments.

Commentable lines are every line inside a hunk, including context lines (leading space). Only
lines in the gaps between hunks are rejected. Extract the valid set from each file's `patch` by
walking the `@@` headers.

⚠️ **A stale `commit_id` succeeds and misplaces the comment.** After a force-push shifted lines
by four, posting with the old SHA returned 200 and pinned a SQL-injection finding onto an
unrelated function. Only a _bogus_ SHA errors. **Omit `commit_id`**, or re-read `headRefOid`
immediately before posting.

Every 422 carries a distinct, matchable error string — enough to recover rather than fail:

| Cause                           | `errors[0]`                                               |
| ------------------------------- | --------------------------------------------------------- |
| Line between hunks, or past EOF | `Line could not be resolved`                              |
| File not in the PR              | `Path could not be resolved`                              |
| `start_line` > `line`           | `Start position could not be resolved`                    |
| SHA not part of the PR          | `The commitOID is not part of the pull request`           |
| `subject_type` inside a batch   | `…Field is not defined on DraftPullRequestReviewComment…` |

**Rate limits.** Core is 5,000/hr, but the binding constraint is secondary: **80
content-generating requests per minute, 500/hour**, writes costing 5 points against a 900/min
budget. Tripping it returns **403 _or_ 429** — don't branch on 429 alone. Honor `retry-after`.
Documented practice is **≥1 second between mutative requests, issued serially.**

A 60-finding review costs 1 request batched, or nearly the whole per-minute budget posted
individually. Another argument for batching.

## Recent changes that break older recipes

⚠️ **`gh pr diff` now hard-fails when the diff contains terminal escape sequences and stdout is
not a TTY** (a v2.97.0 security fix). A PR that merely adds an ANSI color constant kills the
pipeline, and **it surfaces as a plain non-zero exit that looks identical to "no diff."**

```bash
gh pr diff 1 > /dev/null
# the diff contains terminal escape sequences; pass --allow-escape-sequences to output it anyway
```

Mitigations: pass `--allow-escape-sequences`, use `git diff` locally, or use the
`pulls/{n}/files` JSON path, which is unaffected. Note that JSON responses are sanitized
transparently, so `--json body` output may be silently _altered_ rather than refused.

Also worth knowing: `--exclude` on `gh pr diff` and `changeType` in the files JSON arrived in
2.85.0; database IDs are now int64; `gh pr comment --edit-last` no longer creates a comment in
non-interactive mode (pair with `--create-if-none`).
