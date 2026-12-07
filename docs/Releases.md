# Releases

devkit releases a project by the version in its `version_file`, tagged `vX.Y.Z`:

- `releases = python`: a Python package, `__version__ = "X.Y.Z"` in `src/NAME/__init__.py`, installed with
  mise from GitHub
- `releases = shell`: any other, scripts or a plugin; its version in `VERSION`, or in its manifest as
  `version = "X.Y.Z"`: `-d version_file=plugin.toml`

```sh
mise run patch         # or minor, major: runs mise run check, bumps, commits "vX.Y.Z" and tags it
mise run release       # pushes the branch and the tag at once; CI creates the GitHub release
mise run up            # python: installs the release with mise and checks the command's --version
```

The version is the first line of `version_file` that is `X.Y.Z` alone, `version = "X.Y.Z"` or
`__version__ = "X.Y.Z"`; bump changes that line only, so a dependency's `version` further down stays.

Each task is a line of `devkit.toml` running a shell script in `.config/mise/tasks/devkit/`, which takes
`version_file`, `branch`, and with python `package` and `command`, from `devkit.toml` `[env]`.

- **patch**, **minor**, **major** run `devkit:bump`: it refuses a dirty tree, then runs `mise run check`:
  lint and the tests, which `mise.toml` defines; devkit's `test` fails until it does. Nothing is bumped or
  tagged when it fails.
- **release** refuses a HEAD not tagged with the version, then runs `git push --atomic origin BRANCH vX.Y.Z`:
  the branch and the tag land together or not at all.
- **up** runs `mise install PACKAGE@vX.Y.Z` and `mise prune` of older ones, then checks that the command a shell
  outside the project gets says `COMMAND X.Y.Z`. A just pushed tag installs at once, no wait for GitHub's
  release list.
- **clean**, with python, removes `dist`, `build` and `__pycache__`; `mise run devkit:version` prints the
  version.

With `ci = github`, `.github/workflows/release.yml` runs on a pushed `v*` tag: `mise run check` with the tools
mise pins, then `gh release create` with generated notes. A tag made by hand, without `patch`, is checked
there: a failure leaves the tag without a release, and mise installs no version without one. A project keeps its own test matrix, as uwiki's
`test.yml` over Python 3.11 to 3.14.
