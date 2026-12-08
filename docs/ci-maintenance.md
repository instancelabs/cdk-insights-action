# CI maintenance

GitHub Actions runs the CI workflow for pull requests targeting `main` and
for pushes to `main`. The workflow defines two jobs:

- `build` has a 15-minute timeout. It installs dependencies, builds the
  Action, runs lint and tests, and checks that the build leaves the committed
  `dist/` bundle up to date.
- `test-action` has a 10-minute timeout and runs after `build` succeeds.
  It builds the Action, synthesizes a minimal CDK app, runs the local Action
  against the test stack, and checks that the `total-issues`, `json-file`, and
  `exit-code` outputs are nonempty.

Together the job timeouts allow up to 25 runner-minutes per CI run. These
are execution ceilings. They do not estimate typical elapsed time or set a
cost or billing cap.

This documentation-only change does not publish an Action version or
authorize a tag, release, or deployment.
