<!-- owner: Automata | zone: technical | purpose: actions usage: required permissions, workflow wiring, and comment command syntax -->
# Actions — Operations

## Wire the Comment Workflow

Add `.github/workflows/commands.yaml` with an `issue_comment: created`
trigger. Each job guards on the comment body, for example
`contains(github.event.comment.body, '.rebase')`. Each job checks out with
full history and calls the action. See the README for the complete reference
workflow.

## Permissions

Configure permissions at workflow or job level. Request matching scopes with a
GitHub App token via `actions/create-github-app-token`:

| Action  | Permissions                                        |
| ------- | -------------------------------------------------- |
| Land    | contents: write, pull-requests: write, issues: write |
| Rebase  | contents: write, issues: write                     |
| Close   | pull-requests: write, contents: write, issues: write |
| Backport| contents: write, pull-requests: write, issues: write |
| Update  | contents: write, pull-requests: write, issues: write |

## Comment Commands

- `.land` — land the current PR stack. Full form: `.land | ghstack|slpr|ghpr`
- `.rebase` — rebase onto base branch
- `.close` — close PR, optionally clean remote branches
- `.backport | <target-branch>` — backport
- `.run | <workflow-name-or-path>` — dispatch a workflow

## Signing

`command/rebase` accepts `gpg-passphrase`, `gpg-private-key`, `sign-commits`,
`email`, `fullname`, `username` so rebased commits stay signed.
