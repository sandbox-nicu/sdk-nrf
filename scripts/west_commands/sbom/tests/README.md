# Run the `west ncs-sbom` tests locally

Open a terminal with the NCS toolchain for the SDK release you are testing. Use
`python` and `west` from that environment. On Windows, keep the workspace and
toolchain on the same drive.

## Run from an existing workspace

Start in the workspace's `nrf` repository. Run `west update` if you still need
to fetch the projects pinned by the manifest. Then install the test dependencies
and run the base suite.

```sh
python -m pip install -r scripts/west_commands/sbom/tests/requirements.txt
python -m pytest -ra scripts/west_commands/sbom/tests -m "not matter"
```

In a workspace initialized from the Matter add-on, use `-m matter` to run only
the Matter tests, or omit `-m "not matter"` to run the full suite.

## Select tests and keep results

- For a quick base run without compiling firmware, use `-m "not matter and not sdk_build"`.
- To list test IDs, run `python -m pytest --collect-only -q scripts/west_commands/sbom/tests`.
  Copy an ID and run `python -m pytest -ra "<test-id>"` to run just that case.
- To keep builds, command logs and reports after pytest exits, append
  `--sbom-work-dir=../sbom-test-runs`. This directory must be inside the west workspace.
  Each case's `logs/` directory contains the commands and their output.

## Create a fresh release workspace

From your development `nrf` checkout, run
`python scripts/west_commands/sbom/tests/resolve_releases.py` to print the matching
`NCS_RELEASE` and `MATTER_RELEASE` tags.

In an empty directory outside any existing west workspace, choose the manifest
you want and replace the placeholder with the corresponding tag.

**Base SDK**

```sh
west init -m https://github.com/nrfconnect/sdk-nrf --mr "<NCS_RELEASE>" .
```

**SDK with the Matter add-on**

```sh
west init -m https://github.com/nrfconnect/ncs-matter --mr "<MATTER_RELEASE>" .
```

Run `west update`, then `cd nrf`. To test your committed development changes in
this fresh checkout, replace the path below with your development repository.

```sh
git fetch --depth=1 "/path/to/development/nrf" HEAD
git restore --source=FETCH_HEAD --worktree -- scripts/west_commands/sbom scripts/requirements-west-ncs-sbom.txt
```

Activate the toolchain for `NCS_RELEASE` and follow the install and pytest
commands under [Run from an existing workspace](#run-from-an-existing-workspace).
