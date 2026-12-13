# Raycynix shared workflows

Reusable workflows and composite actions for Raycynix repositories.
Reference them by the major branch: `@v1`. Breaking changes go to a new major branch (`v2`).

| Workflow                | Trigger in caller                                                    | Purpose                                                                               |
|-------------------------|----------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| `pr-policy.yml`         | `pull_request` (`opened, reopened, synchronize, labeled, unlabeled`) | Requires exactly one changelog label or `skip-changelog`                              |
| `node-pr.yml`           | `pull_request`                                                       | Validates `package.json` version, `npm ci`, `npm run build`                           |
| `dotnet-pr.yml`         | `pull_request`                                                       | Validates csproj version, restore, build, test                                        |
| `nuget-pr.yml`          | `pull_request`                                                       | Validates csproj version, restore, build, test, `dotnet pack`                         |
| `node-release.yml`      | `push` to `release`                                                  | Builds, creates/updates the draft release, attaches `<repo>-v<version>-universal.zip` |
| `dotnet-release.yml`    | `push` to `release`                                                  | Same for .NET, attaches `<repo>-v<version>-framework-dependent.zip`                   |
| `nuget-release.yml`     | `push` to `release`                                                  | Builds, packs, creates/updates the draft release, attaches `.nupkg` / `.snupkg`       |
| `nuget-publish.yml`     | `release` (`published`)                                              | Pushes the packages attached to the release to nuget.org or GitHub Packages           |
| `create-draft.yml`      | `push` to `release`                                                  | Draft release only, for repositories without release assets                           |
| `publish-container.yml` | `release` (`published`)                                              | Builds and pushes `ghcr.io/<owner>/<repo>` with SBOM and provenance                   |

## Versioning rules

- Version comes from `package.json` (`version`) or the application csproj (`Version` / `PackageVersion` /
  `AssemblyVersion`, or the nearest `Directory.Build.props`).
- It must be SemVer 2.0.0 without a leading `v`; the tag is `v<version>`.
- PR and release workflows fail when a non-draft release with that tag already exists.
- A version with a pre-release suffix (`1.2.0-rc.1`) produces a pre-release draft.

## Release notes

`release-drafter` reads `.github/release-drafter.yml` from the calling repository and falls back
to the one in this repository, so projects need no copy unless they override it.
The draft is published manually; publishing creates the tag on the `commitish` branch (default `release`).

## Permissions

A called workflow cannot get more permissions than the caller grants. Grant at least:

| Workflow                                                                          | Permissions                                                                                             |
|-----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| `pr-policy.yml`, `node-pr.yml`, `dotnet-pr.yml`                                   | `contents: read`, `pull-requests: read`                                                                 |
| `node-release.yml`, `dotnet-release.yml`, `nuget-release.yml`, `create-draft.yml` | `contents: write`, `pull-requests: read`                                                                |
| `nuget-publish.yml`                                                               | `contents: read`, `id-token: write` (nuget.org trusted publishing), `packages: write` (GitHub Packages) |
| `publish-container.yml`                                                           | `contents: read`, `packages: write`                                                                     |

All jobs run on GitHub-hosted `ubuntu-latest`. In release workflows the build job (`npm ci`, `dotnet restore`,
build scripts) has only `contents: read`; `contents: write` is granted only to the draft and upload jobs.

## Examples

```yaml
# .github/workflows/pr.yml
name: PR
on:
  pull_request:
    types: [ opened, reopened, synchronize, labeled, unlabeled ]
permissions:
  contents: read
  pull-requests: read
jobs:
  policy:
    uses: raycynix/.github/.github/workflows/pr-policy.yml@v1
  build:
    uses: raycynix/.github/.github/workflows/dotnet-pr.yml@v1
    with:
      solution: MyApp.slnx
      project: src/MyApp/MyApp.csproj
```

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    branches: [ release ]
permissions:
  contents: write
  pull-requests: read
jobs:
  release:
    uses: raycynix/.github/.github/workflows/dotnet-release.yml@v1
    with:
      solution: MyApp.slnx
      project: src/MyApp/MyApp.csproj
```

```yaml
# .github/workflows/container.yml
name: Container
on:
  release:
    types: [ published ]
permissions:
  contents: read
  packages: write
jobs:
  container:
    uses: raycynix/.github/.github/workflows/publish-container.yml@v1
```

For Node use `node-pr.yml` / `node-release.yml` (input `node-version`, default `24`).
Do not call `create-draft.yml` together with `node-release.yml` / `dotnet-release.yml` / `nuget-release.yml`.

## NuGet packages

1. `nuget-pr.yml` and `nuget-release.yml` take the same inputs as the .NET workflows (`solution`, `project`,
   `configuration`, `test-runner`, `dotnet-version`).
   `dotnet pack` runs on the whole solution, so only projects with `<IsPackable>true</IsPackable>`
   (or the SDK default for libraries) produce packages. Test and application projects should set
   `<IsPackable>false</IsPackable>`. Every package must have the version read from `project`;
   keep it in `Directory.Build.props` for multi-package solutions.
2. Symbol packages are produced when the projects set `<IncludeSymbols>true</IncludeSymbols>` and
   `<SymbolPackageFormat>snupkg</SymbolPackageFormat>`.
3. Publishing the draft release triggers `nuget-publish.yml`, which downloads the release assets,
   checks that their version matches the tag and pushes them with `--skip-duplicate`.
   Nothing is rebuilt between review and publication.

Feeds:

- `feed: nuget` (default) — nuget.org. Preferred authentication is
  [trusted publishing](https://learn.microsoft.com/nuget/nuget-org/trusted-publishing): pass
  `nuget-user` (nuget.org profile name) and create a policy on nuget.org with the repository owner,
  repository and workflow file name. When the workflow is called as a reusable workflow, register
  the **caller** file (e.g. `nuget.yml`) and confirm on the first publish — the nuget.org documentation
  does not describe reusable workflows. Without `nuget-user` the `NUGET_API_KEY` secret is used.
- `feed: github` — `https://nuget.pkg.github.com/<owner>/index.json` with `GITHUB_TOKEN`.
  Symbol packages are not pushed. Set `<RepositoryUrl>` in the projects so the package is linked to the repository.

```yaml
# .github/workflows/nuget.yml
name: NuGet
on:
  release:
    types: [ published ]
permissions:
  contents: read
  id-token: write
  packages: write
jobs:
  publish:
    uses: raycynix/.github/.github/workflows/nuget-publish.yml@v1
    with:
      nuget-user: <nuget.org profile name>
    # or, without trusted publishing:
    # secrets:
    #   NUGET_API_KEY: ${{ secrets.NUGET_API_KEY }}
```

## Composite actions

Used by the workflows above; callable directly as `raycynix/.github/.github/actions/<name>@v1`.

- `resolve-version` — reads and validates the version, optionally rejects a published one.
- `attach-release-asset` — uploads a directory to an existing draft release, as one ZIP (`archive`) or file by file, and
  deletes assets matching `prune` that are left over from an earlier version of the draft.
- `dotnet-build-test` — restore, build and test with `mtp` or `vstest` syntax.
- `dotnet-pack` — packs a built solution and checks that every package has the expected version.

Composite actions are referenced from the workflows with `@v1`, so changes to them take effect
for callers only after they are pushed to the `v1` branch.
