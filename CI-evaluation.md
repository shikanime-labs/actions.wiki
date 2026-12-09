<!-- owner: Automata | zone: technical | purpose: summary of the pull-based CI evaluation and its nixbot recommendation -->
# Actions — CI evaluation

The PR orchestration and CI matrix generation of this repo run as composite
GitHub Actions in push-based workflows.
[`docs/gitops-evaluation.md`](https://github.com/shikanime-labs/actions/blob/main/docs/gitops-evaluation.md)
evaluates whether a pull-based CI controller can replace the build slice, and
which candidate fits the fleet.

## Scope

- PR operations (`land`, `rebase`, `close`, `backport`, `run`, `checks`) act
  on GitHub PR objects. No candidate dispatches on PR comments or labels, so
  this slice stays on GitHub Actions.
- Build matrix generation (`nix/setup-checks-jobs`,
  `nix/setup-packages-jobs`, `skaffold/setup-profiles-jobs`) is the
  pull-based target. Skaffold profiles and pnpm stages are not flake
  evaluation, so a migration keeps them outside the controller.

## Criteria

Settled on [#270](https://github.com/shikanime-labs/actions/issues/270):
truly open source, self-hosted, and zero-config, with no per-job pipeline
file.

## Candidates

- nixbot is the only candidate that meets all three criteria. The
  commercial-incentive reading is the one judgement call, and the evaluation
  records it as such.
- Hydra is the viable fallback. It is heavier and only partly zero-config.
- Woodpecker CI and Forgejo Actions fail zero-config.
- Hercules CI, nix-ci.com, Garnix, and Drone are commercial or hosted. They
  fail the open-source and self-hosted criteria.

## Recommendation

Adopt nixbot for the `.#checks` slice, piloted on one repo before any fleet
commit. The `nix/setup-checks-jobs` matrix is the rollback path, and Hydra is
the fallback. The criteria evidence, the caveats, and the next steps are in
the canonical doc.
