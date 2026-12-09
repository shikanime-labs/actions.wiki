<!-- owner: Automata | zone: technical | purpose: wiki index for shikanime-labs/actions, composite GitHub Actions for PR operations -->
# Actions

Composite GitHub Actions invoked directly from caller workflows: PR operations
(land, rebase, close, backport) across the ghstack, Sapling, and plain-GitHub
stack methods, plus Nix setup/matrix helpers and build-tool integrations.

The canonical technical doc is
[`docs/composite-actions.md`](https://github.com/shikanime-labs/actions/blob/main/docs/composite-actions.md)
in the repo.

## Pages

- [Architecture](Architecture) — action inventory and stack methods
- [Operations](Operations) — permissions and commit signing
- [CI evaluation](CI-evaluation) — pull-based CI controller candidates and
  the nixbot recommendation

## Contribution

Pull requests follow the org default template defined in
[shikanime-labs/.github](https://github.com/shikanime-labs/.github/blob/main/.github/PULL_REQUEST_TEMPLATE.md).
The repository carries no local template.

Blank issues are disabled. Open an issue from one of the provided templates;
usage questions belong in
[Discussions](https://github.com/shikanime-labs/manifests/discussions).
