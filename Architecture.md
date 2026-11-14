<!-- owner: Automata | zone: technical | purpose: actions repo inventory: which composite actions exist and how they are organized -->
# Actions — Architecture

The repo ships composite actions only. Each directory is one `action.yaml`
consumed by caller workflows. PR-operation helpers live at the top level,
infrastructure helpers under `nix/`, build-tool integrations alongside.

## Landing

- `land` — lands the current PR stack through the ghstack, slpr, or ghpr
  backends

## Utilities

- `checkout`, `checks`, `direnv`, `release`, `rebase`, `close`, `backport`,
  `run` — standalone wrappers reusable outside the comment flow
- `release` — creates the GitHub release as a draft, uploads the assets, then
  publishes it (`gh release edit --draft=false`): GitHub treats published
  releases as immutable, so an asset upload after a published create 422s and
  tag-gated releases land with zero assets. Draft-first keeps the release
  invisible until every asset landed
- `nix/setup` — installs Nix, configures Cachix, and optionally configures
  QEMU. Cachix pushes run in store-scan mode (`useDaemon: false`): the
  daemon's post-stop upload races job teardown and silently drops multi-GB
  paths, so the step scans the store and waits for every path to land before
  it ends. No system feature is hardcoded: builds that need KVM pass
  `extra-system-features = kvm` through the `extra-config` input, because
  install-nix-action's KVM enablement runs `sudo udevadm`, which ubuntu-slim
  runners do not ship
- `nix/setup-checks-jobs` — builds a `{ system, runner }` matrix for checks
- `nix/setup-packages-jobs` — builds a `{ system, runner, name }` matrix for
  builds
- `nix/integration`, `pnpm/integration`, `skaffold/integration`,
  `skaffold/setup-profiles-jobs`, `flux/flux-push` — build/deploy helpers

The repo's own workflows live in `.github/workflows/`: `integration`, `nix`,
and `release`. The flake and pnpm-lock drive the toolchain.
