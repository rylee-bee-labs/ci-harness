# Honest claims: what the gate wants, and how to re-run it

A strong claim (a count, a pass or fail result) needs the command that
produced it and its observed output, in the PR body or commit message. The
policy is `policy/claims.rego`. `scripts/verify-claim.sh` is the same rule for
the commit-msg hook, and `tests/test_claim_policy_drift.py` keeps the two in
agreement.

## Dependabot's PRs are not judged

A Dependabot PR's body is GitHub's own text: the upstream release notes and changelogs it copies in. Nobody here
wrote or claims it, so the gate says so in a notice and passes it without judging (project-home#883 failed on
httpx's "at most 1024 bytes of path"). The author is read from the event payload and must be GitHub's
Dependabot app exactly (login `dependabot[bot]`, type `Bot`). Every other author is judged as before,
including our agents' bot account.

## What counts as evidence

```
30 tests pass

$ pytest tests/ -q
30 passed in 4.10s
```

- A command is a line that starts with `$ `, or `Verify by running:` (the
  command on the same line or the next).
- The observed output is the first line after the command. It starts flush
  left. A placeholder (`<output>`), a comment (`#`), another command (`$`), a
  fence, a blank line or an indented line is not output.
- A command line that ends in a backslash continues onto the next line, and
  so on while each line ends in one. The output is the first line after the
  last of them:

  ```
  $ pytest \
      --timeout=30 tests/
  30 passed in 4.10s
  ```

  The backslash swallows the line after it, so `$ pytest \` followed straight
  away by `30 passed` has a command and no output.

## A merge commit is judged again on push

On a push to `main` the gate reads the commit message, not the PR body. Our
repos squash-merge with the default message: the PR title, then every commit
message in the PR. So a count or a pass or fail result in any one of those
commits is judged with no PR body beside it.

The PR's own run can be green and `main` red a minute later. On 2026-12-08
studio's ee84780 and ci-harness's 78ed1b0 both went red this way, each on a
sentence in a commit message whose evidence sat only in the PR body.

Put the evidence in the PR body, and keep commit messages to what changed and
why. A commit message that does state a count or a result carries its own `$ `
command and output. A red `main` from a message cannot be re-run green, as the
message is fixed once merged; the next merge to `main` judges its own message
and clears it.

## After you edit a PR body: re-run the gate

When the job's token may read pull requests (the calling job grants
`pull-requests: read`, see below), the gate reads the PR body from the GitHub
API each time it runs (ci-harness#61). A caller that grants only
`contents: read` is judged on the body its event captured, with a warning in
the log. For a caller that grants the read:

1. Edit the body to add the command and its output.
2. Open the failed **honest-claims policy** job and choose **Re-run failed
   jobs** (or `gh run rerun <run-id> --failed`). No new commit is needed.

Editing a body does not start a run by itself. The callers listen to
`pull_request` with the default types (opened, synchronize, reopened), and a
caller that also wants `edited` should put the claims job in its own small
workflow so a body edit does not re-run the heavy jobs. That is the caller's
choice; the template does not require it.

### If the re-run still judges the old text

The template falls back to the body the event captured when the API read
fails, and prints a `::warning::` saying so. The usual cause is a caller that
grants its jobs less than `pull-requests: read`. A called workflow cannot give
itself more than its caller grants, so the fix is in the caller:

```yaml
jobs:
  claims:
    permissions:
      contents: read
      pull-requests: read
    uses: rylee-bee-labs/ci-harness/.github/workflows/reusable-claims-policy.yml@<sha>
    with:
      policy-revision: <the same sha>
```

Until then, pushing a commit re-judges the body, as before. The template
declares no `permissions:` of its own, so keep the caller's default token
narrow: set `permissions: contents: read` on the workflow and add
`pull-requests: read` only on the claims job.

## `policy-revision` must equal the `uses:` SHA

The template fetches the policy at the revision in `policy-revision`. No
context property exposes the template's own ref, so the caller writes the SHA
twice. A re-pin changes both lines in one commit.

Before it fetches anything, the job parses the caller's workflow files as YAML
(any spelling of the job's `uses:` key counts, flow mappings and quoted values
included). It fails if either is true (ci-harness#51):

- a call handing it this `policy-revision` pins the template at a different SHA
- no job pins the template at the `policy-revision` SHA
