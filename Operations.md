<!-- owner: Automata | zone: technical | purpose: actions usage: composite actions for PR operations, required permissions, and signing -->
# Actions — Operations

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

## Signing

`rebase` accepts `gpg-passphrase`, `gpg-private-key`, `sign-commits`,
`email`, `fullname`, `username` so rebased commits stay signed.
