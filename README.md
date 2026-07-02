## Continuous Integration

This project uses GitHub Actions for CI. The workflow is defined in
`.github/workflows/ci.yml` and runs automatically on every push.

**What it does:**
1. Checks out the repository code
2. Builds the Docker image `health-check` (installs `procps`/`coreutils`
   as defined in the Dockerfile)
3. Runs the container as `health-test` to execute the health-check script
4. Prints the container logs so check results are visible in the Actions tab
5. Removes the container and reports success or failure

**Why:** this catches build-breaking changes (e.g. a bad Dockerfile edit
or a syntax error in `main.sh`) automatically, before they'd be found
manually.

View pipeline runs under the **Actions** tab of this repository.
