# CI maintenance

The CI workflow runs on pull requests targeting `main` and on pushes to `main`.
It defines two checks.

- `build` installs dependencies, builds the project, runs lint and tests, and
  checks that the committed `dist/` is up to date. The job timeout is 15 minutes.
- `test-action` runs after `build` succeeds. It rebuilds the project, synthesizes
  a minimal CDK app, runs the local Action against the test stack, and checks
  that the `total-issues`, `json-file`, and `exit-code` outputs are nonempty.
  The job timeout is 10 minutes.

Together, the job timeouts give a ceiling of 25 runner-minutes per CI run.
This figure is the sum of the configured job timeouts. Typical elapsed time
and GitHub Actions billing are separate measures. The timeouts impose no
monetary or billing cap.

This documentation-only change does not publish an Action version or authorize
creating a tag, issuing a release, or deploying anything.
