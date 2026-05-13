## How to run tests
1. `git clone <repo-link>`
2. `make build-dev`
3. `make up`
4. To run tests:
    - `make test-in-docker`
    - OR `make shell` and inside the container `make test`

## How to release
A version looks like `1.2.3` (semver).

- ~~change version in `composer.json`~~
- commit
- `git checkout {release-branch/commit}`
- `git tag -a {version} -m "{version}"`
- `git push origin {version}`
