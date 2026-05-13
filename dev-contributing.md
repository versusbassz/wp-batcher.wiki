## How to run tests
1. `git clone <repo-link>`
2. `make build-dev`
3. `make up`
4. To run tests:
    - `make test-in-docker`
    - OR `make shell` and inside the container `make test`

## How to release
A version looks like `1.2.3` (semver).

- `git checkout main`
- change version in "Installation" section of `README.md`
- commit the change with commit message: `version x.x.x` (semver)
- `git tag -a {version} -m "{version}" {commit_hash}`
- `git push origin {version}`
