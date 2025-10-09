Bloch uses a trunk-based workflow centred on the `develop` branch and a GitHub Actions pipeline that enforces formatting, build, test, and release hygiene.

## Branching Strategy

- `develop` — Primary integration branch. All feature and bugfix PRs target it.
- `release-v*` — Created automatically when a Release Please PR is merged. These branches feed release-candidate tagging.
- Feature branches — Follow the `type/issue` convention (e.g., `feat/142`). CI enforces naming and Conventional Commit titles.
- `master` — Latest stable and releaseable code

```mermaid
graph TD
    D[develop] -->|branch| F[feat/123]
    F -->|PR + checks| D
    D -->|release-please| RP[release-please--v1.0.1]
    RP -->|merge| D
    D -->|promote| RV[release-v1.0.1]
    RV -->|tag scripts/tag.sh| RC[v1.0.1-rc.1]
```

## Pull Request Checks (`.github/workflows/pr-checks.yaml`)

1. **Branch Policy** — Validates branch names and PR titles against the enforced `type/issue` + Conventional Commit schema.
2. **Commit Lint** — Runs `commitlint` (skipped for release-please automation).
3. **Build & Test** — Installs `cmake`, `g++`, `clang-format-14`, checks formatting via `scripts/format.sh --check`, builds `bloch`, and executes `ctest`.

## Static Analysis (`static-analysis.yaml`)

CodeQL runs on PRs to `develop`, `master`, and `release-v*`, and on a weekly schedule. The workflow configures a Release build, builds the project, and publishes results to the Security tab.

## Release Automation

- **Release Please (`release-please.yaml`)** watches pushes to `develop` and opens/updates a release PR. The manifest in `release-please-config.json` keeps versions in sync across the repo.
- **Promote Release (`release-branching.yaml`)** runs when a release-please PR is merged. It creates `release-vX.Y.Z` and tags `vX.Y.Z-rc.1` if they do not exist yet.
- **Release Candidate (`release-candidate.yaml`)** builds and uploads artefacts when an RC tag is pushed.
- **Release Publish (`release-publish.yaml`)** performs the final packaging and GitHub Release publication after the stable tag is created.

`scripts/tag.sh` assists with creating RC tags locally; CI handles the rest once the tag reaches GitHub.

## After Merging

- Monitor the workflow runs for regressions (GitHub auto-posts status checks back to the PR).
- Ensure documentation and examples are updated if behaviour changed—you are already looking at the central knowledge base.
- If release automation opened a PR, review the generated changelog and version bump before merging.
