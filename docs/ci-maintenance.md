# CI maintenance

The CI workflow runs the required `build` and `test-action` checks on pull
requests targeting `main` and on pushes to `main`.

- `build` installs dependencies, builds, lints, runs tests and checks that
  rebuilding leaves the committed `dist/` files up to date. Its job timeout
  is 15 minutes.
- `test-action` runs after `build` succeeds. It builds the Action, synthesizes
  a minimal CDK project, runs the local Action against it and checks that the
  expected outputs are nonempty. Its job timeout is 10 minutes.

The two job timeouts add up to a ceiling of 25 combined runner-minutes per
CI run. Typical elapsed time depends on queueing and how long the jobs
actually run. Billing and spending limits are separate from these timeouts.

This documentation-only change does not publish an Action version or
authorise a tag, release or deployment.
