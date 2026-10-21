<!-- owner: Automata | zone: technical | purpose: actions repo inventory: which composite actions exist and how they are organized -->
# Actions — Architecture

The repo ships composite actions only. Each directory is one `action.yaml`
consumed by caller workflows. Comment commands live under `command/`,
infrastructure helpers under `nix/`, build-tool integrations alongside.

## Comment Commands

- `command/rebase` — rebases the current PR on its base branch
- `command/close` — closes the PR and optionally cleans up remote branches
- `command/backport` — backports onto a target branch
- `command/run` — triggers a workflow dispatch

## Landing

- `land` — lands the current PR stack through the ghstack, slpr, or ghpr
  backends

## Utilities

- `checkout`, `checks`, `direnv`, `release`, `rebase`, `close`, `backport`,
  `run` — standalone wrappers reusable outside the comment flow
- `nix/setup` — installs Nix, configures Cachix, and optionally configures
  QEMU
- `nix/setup-checks-jobs` — builds a `{ system, runner }` matrix for checks
- `nix/setup-packages-jobs` — builds a `{ system, runner, name }` matrix for
  builds
- `nix/integration`, `pnpm/integration`, `skaffold/integration`,
  `skaffold/setup-profiles-jobs`, `flux/flux-push` — build/deploy helpers

The repo's own workflows live in `.github/workflows/`: `commands`,
`integration`, `nix`, and `release`. The flake and pnpm-lock drive the
toolchain.
