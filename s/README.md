# Project scripts

- `s/docs` - serve the docs locally with live reload and open the browser. Use `s/docs --no-open` on a headless machine or `s/docs -a localhost:8080` to choose a port.
- `s/test` - run pytest. Extra arguments are passed to pytest.
- `s/check-vector-contract` - check that a change to the shared contract updates the conformance fixture. CI calls this on pull requests.
- `s/version++ patch|minor|major` - prepare a version-bump pull request. See [Cutting a release](../docs/releasing.md).
