<!-- owner: Automata | zone: technical | purpose: actions repo inventory: which composite actions exist and how they are organized -->

# Actions — Architecture

Composite actions only; each directory is one `action.yaml` consumed by
caller workflows. Comment commands live under `command/`, infrastructure
helpers under `nix/`, build-tool integrations alongside.

## Comment-driven PR commands (`command/`)

- `command/rebase` — rebases the current PR on its base branch
- `command/close` — closes the PR and optionally cleans up remote branches
- `command/backport` — backports onto a target branch
- `command/run` — triggers a workflow dispatch

## Landing

- `land` — lands the current PR stack (ghstack / slpr / ghpr backends)

## Utilities

- `checkout`, `checks`, `direnv`, `release`, `rebase`, `close`, `backport`,
  `run` — standalone wrappers reusable outside the comment flow
- `nix/setup` — installs Nix, configures Cachix (optionally QEMU)
- `nix/setup-checks-jobs` — matrix of `{ system, runner }` for checks
- `nix/setup-packages-jobs` — matrix of `{ system, runner, name }` for builds
- `nix/integration`, `pnpm/integration`, `skaffold/integration`,
  `skaffold/setup-profiles-jobs`, `flux/flux-push` — build/deploy helpers

Repo's own workflows live in `.github/workflows/` (`commands`, `integration`,
`nix`, `release`); the flake and pnpm-lock drive the toolchain.
