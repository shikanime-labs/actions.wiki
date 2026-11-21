<!-- owner: Automata | zone: technical | purpose: actions repo inventory: which composite actions exist and how they are organized -->
# Actions — Architecture

The repo ships composite actions only. Each directory is one `action.yaml`
consumed directly by caller workflows — nothing here listens for PR comments.
The full inventory with per-action inputs lives in
[`docs/composite-actions.md`](https://github.com/shikanime-labs/actions/blob/main/docs/composite-actions.md).

## Shape

- PR-operation helpers at the top level: `land`, `rebase`, `close`, `backport`,
  `checkout`, `checks`, `run`, `direnv`, `release`
- Infrastructure helpers under `nix/`: `setup`, `setup-checks-jobs`,
  `setup-packages-jobs`, `integration`
- Build-tool integrations: `pnpm/integration`, `skaffold/integration`,
  `skaffold/setup-profiles-jobs`, `flux/flux-push`

The PR-operation actions share a `method` input selecting the stack toolchain:
`ghstack`, `sapling-pull-request`, or `github-pull-request` (plain `git` + `gh`;
`backport` drives this path through jujutsu).

The repo's own workflows live in `.github/workflows/`: `integration`, `nix`,
and `release`. The flake drives the toolchain.
