<!-- owner: Automata | zone: technical | purpose: actions usage: permissions for the PR-operation actions and commit signing -->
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

## Signing

`checkout` is the only action that configures commit signing: `sign-commits`
plus `gpg-private-key`, `gpg-passphrase`, `email`, `fullname`, `username`
import a GPG key so the commits it produces are signed. The other
PR-operation actions (`rebase`, `land`, `close`, `backport`) carry no signing
inputs.

Per-action inputs and the stack methods are documented canonically in
[`docs/composite-actions.md`](https://github.com/shikanime-labs/actions/blob/main/docs/composite-actions.md).
