[Home](../README.md) / [Integration](integration.md) / Building

# Building a candidate

A candidate pairs one parent commit with specific package inputs and outputs.
This guide ends with a verified local build and a private artifact set.
If you already have a signed snapshot and want an image, skip to
[Compose from prebuilt RPMs](images.md#compose-from-prebuilt-rpms).

Run Make commands from **`integration/`** in a clean coordinated checkout.
Use the [contribution workflow](../CONTRIBUTING.md) first for local changes.

[Choose the build](#choose-the-build) · [Builder](#set-up-the-builder) · [Baseline](#prepare-the-baseline) · [Run](#run-one-candidate) · [Evidence](#review-the-result) · [Troubleshooting](#when-a-run-stops)

## Choose the build

| Intent | Command | What happens |
|---|---|---|
| Validate committed pins | `make check-pins` | Prints the expected kernel release. Needs the driver history. |
| Test export and verification logic | `make check-staging` | Runs local fixture tests without a builder or board. |
| Inspect upstream changes | `make update-check` | Prints a JSON plan using Fedora and NVIDIA metadata. Needs the tool image and network. |
| Qualify the current committed parent, including a local fix | `make replay` | Rebuilds the selected kernel, board, module set and profiles without advancing source pins. |
| Pick up a newer stable Fedora kernel | `make update-kernel` | Reuses the selected driver sources and builds for the new kernel. |
| Pick up changes on NVIDIA `rel-36` | `make update-drivers` | Updates affected driver bases and reuses the selected kernel and board. |
| Check both and build what changed | `make update` | Chooses the kernel, driver or combined path from fresh discovery. |

Discovery compares the selected Fedora source package to aarch64
`kernel-core` from Fedora 45 `fedora` and `updates`. It compares the three
NVIDIA refs in `updates.toml` to the two vendor bases and the Ethernet RM
pin. An older Fedora version appears under `deferred`. Each update invocation
discovers again. Read the actual frozen commits even if you saved a plan.

**Which parent?** Replay takes the current parent `HEAD`. Discovery starts
from the more recent of `HEAD` and the local `updates/build-tested` branch
when one descends from the other. Divergence stops the update. Inspect
`base` in the plan before proceeding. A change already committed on top of
the vendor base will not trigger `update-drivers` by itself.

Use normal incremental builds for development. There is no general Make
target to infer an arbitrary local change and build just its RPMs. Use the
component's own build or [individual support targets](#prepare-the-baseline).
Replay is the explicit full qualification build. All four paths check
the complete `tegra-xavier-lab` lab installation when they build a
candidate. Selecting a smaller KIWI profile later does not reduce that
prerequisite.

## Set up the builder

- Use Linux with Git 2.48+ for relative worktrees, a configured Git identity
  for generated commits, Bash, GNU Make, Python 3.11+, `flock`, tar, xz and
  standard GNU utilities. Keep both vendor histories through their bases.
- Use rootless Podman with subordinate UIDs/GIDs, working user namespaces
  and network access. Prefer native aarch64. An x86-64 host cross-builds
  Linux and needs host binfmt registration for static ARM64 QEMU to run
  ARM64 package jobs. The container supplies Fedora, DNF, RPM and Mock.
- Use a trusted account for these builds. Mock runs with `--privileged`
  inside the rootless namespace. Keep unreviewed pull requests on disposable
  source-only runners without access to private inputs, keys or hardware.
- Choose disk-backed work space outside the checkout. A real candidate
  requires at least 30 GiB free there. Allow additional room for container
  storage, Mock roots, caches and retained artifacts. Default build limits
  are 12 GiB RAM and 14 GiB RAM plus swap. Size `BUILD_JOBS` for this host.

```sh
make check-pins
make check-staging
make tools
```

`make tools` builds the `rpm-builder` target in `containers/Containerfile`.
Retain its immutable image ID. Reuse that image until the tool inputs change.
Fedora package repositories can advance independently. Keep the resolved
RPM inventory and Mock logs too. Offline replay needs preserved dependency
inputs in addition to the Git pins.

Use absolute paths without spaces or shell metacharacters. Set local values
in ignored `integration/config.local.mk` or pass them to Make. These are
**illustrative paths**. For discovery, only the builder and `UPDATE_WORK`
are needed. Configure the remaining entries according to the next table.

```make
UPDATE_WORK := /work/tegra/updates
BUILD_JOBS := 8
BASE_REPO := /srv/tegra/baselines/approved/rpms
BASE_FEDORA_SRPM := /srv/tegra/inputs/kernel-7.3.8-300.fc45.src.rpm
BASE_KERNEL_INPUTS := /srv/tegra/baselines/approved/kernel-inputs
BASE_DRIVER_INPUTS := /srv/tegra/baselines/approved/driver-inputs
BASE_DRIVER_SRPM := /srv/tegra/baselines/approved/tegra-kmod-36.5-3.13.fc45.src.rpm
SIGNING_DIR := /private/tegra/build-signing
SIGNING_FINGERPRINT := REPLACE_WITH_FULL_APPROVED_FINGERPRINT
```

### Required inputs for actual builds

| Path | Additional inputs beyond the signed baseline and signing identity |
|---|---|
| Replay | `BASE_FEDORA_SRPM` matching the committed lock |
| Kernel changes alone | `BASE_DRIVER_INPUTS` including `rpm-sources.json`, matching `BASE_DRIVER_SRPM` and corresponding akmod/common RPMs in the baseline |
| Drivers change alone | `BASE_FEDORA_SRPM`, `BASE_KERNEL_INPUTS` with `SOURCES/`, `SPECS/` and `source-inputs.json`. Include the exact kernel family, devel packages, board and kernel-specific monitor kmod in the baseline. |
| Both change | Discovery obtains the new Fedora source RPM. The new driver inputs come from the updated forks. |

`BASE_FEDORA_SRPM` always means the **original Fedora-signed** source RPM.
Check the exact name, digest and signer in `kernel.fedora`. A repacked Xavier
SRPM or the unsigned copy from the same Koji build will fail this check.

The signing home must be private and outside the source tree, scratch,
cache, server roots and all build mounts. Preflight tests noninteractive
signing. Only the signing invocation gets the private key. Verify the public
identity separately and keep build, public release and firmware trust decisions
separate.

## Prepare the baseline

For candidate builds, `BASE_REPO` is a **read-only signed repository** of
reviewed dependencies. It needs binary RPMs, `RPM-GPG-KEY-*`, repository
metadata and `repodata/repomd.xml.asc`. Retain the original receipts for
each reused package. A developer starting from Git alone also needs access
to the private inputs below.

1. Select the runtime, device firmware, developer toolkit, compatible
   compiler RPMs, management packages, tests, reference inference and
   model packages. The reference bundle and model have separate lookaside
   inputs. Check their packaging READMEs and `dependencies/gcc13/` for the
   two archived compiler packages. These GCC 13 RPMs retain their original
   Fedora 41 signatures. Keep their public key in the bundle and leave
   the rest of the system on Fedora 45. The updater never fetches these
   private or archived inputs.
2. Verify the selected `akmod-tegra-actmon` and `tegra-actmon-kmod-common`.
   The embedded source RPM must match the selected OOT files and monitor
   recipe. A change to either needs a fresh monitor release before the run.
3. Rebuild only affected support packages. Preserve unsigned originals,
   logs and hashes. Review and sign copies of approved local binaries in
   a separate signing step. Preserve the original Fedora compiler signatures.
   Use `createrepo_c` and sign the resulting `repomd.xml`. See
   `containers/REPOSITORY.md` for the development signing procedure.

| Target, run individually as needed | Additional input |
|---|---|
| `tegra-firmware-rpm`, `tegra-l4t-compute-rpm`, `tegra-cuda-toolkit-rpm`, `tegra-platform-vendor-rpm` | `VENDOR_DEBS` with the exact files selected by the vendor locks. Sizes and SHA-256 must match. Keep inputs and derived SRPMs private. |
| `tegra-platform-tools-rpm`, `tegra-platform-tests-rpm`, `tegra-cdi-rpm` | Locked project or packaging tree |
| `tegra-cuda-tests-rpm` | Signed `BASE_REPO` already containing the compatible GCC 13 packages and CUDA toolkit |
| `make -f actmon.mk actmon-rpm` | Selected monitor files and packaging, separate `ACTMON_WORK` |

For example, after a tools change set `SUPPORT_WORK` to a private output
directory and run the following.

```sh
make tegra-platform-tools-rpm SUPPORT_WORK="${SUPPORT_WORK:?}"
```

Keep `$SUPPORT_WORK/tegra-platform-tools/` with `parent.commit`, `sources/`,
`tool-image.txt`, `results/srpm/`, `results/rpm/` and `results/SHA256SUMS`.
Use a fresh location for changed inputs. A repeated support target refuses
to replace an existing export.

For optional tools, export the selection once to a new directory. Build
only the packages required by the test or image. The AGX lab acceptance
plan needs `tegrastats`.

```sh
make optional-release-inputs OPTIONAL_EXPORT="${OPTIONAL_EXPORT:?}"
make -C "$OPTIONAL_EXPORT/integration" tegrastats-rpm TEGRASTATS_DEB="${TEGRASTATS_DEB:?}"
```

The same export supports `jetson-stats-rpm` and its `python-smbus2` dependency.

**If only a support RPM changed**, keep the existing verified kernel and
module set. Combine the new signed package and its build record with the
retained package inventory, [stage a new snapshot](images.md#stage-a-private-snapshot)
and test the affected installation and upgrade. Include new profile RPMs
if you changed their requirements. A support target never advances the
build-tested refs or creates an update receipt.

## Run one candidate

For a local fix, first confirm that the parent already selects it.

```sh
git -C .. rev-parse HEAD
git -C .. status --short
git -C .. submodule status
make check-pins
make replay
```

For an upstream refresh, run `make update-check`, review the plan and choose
**one** update command from the first table in place of `make replay`.
Capture the printed `Update evidence` path, including when a run fails.

### What runs automatically

1. `run-update.sh` takes `$UPDATE_WORK/update.lock` and allocates a new
   `candidate.XXXXXXXX` directory. An update with no eligible change writes
   `state.json` with `unchanged` and stops without building or moving a ref.
2. `update_candidates.py` creates linked worktrees under `repos/` in that
   directory. The parent branch is `updates/<token>/cohort`. Updates freeze
   source revisions, rebase affected driver series, advance Ethernet RM only
   by fast-forward, adjust specs and lock, and commit the resulting selection.
   Conflicts and newly empty commits stop for review. Replay retains the
   original parent. `state.json` and `candidate.mk` describe the build.
3. `update-build.mk` checks the standalone monitor and stages or verifies
   the driver SRPM. It checks the Fedora signature and digest, applies the
   local kernel layer and uses Mock. With a new kernel it verifies the
   prepared CPUFreq donor and builds the board RPM from the exact DTS subset.
   With kernel reuse it compares effective inputs before using retained RPMs.
4. The build checks native kernel-devel helpers, the 16 coordinated modules
   plus ACTMON, the peer header and exports, AArch64 ELF identity, kernel `vermagic` and embedded source
   provenance. It signs new artifacts and tests an isolated DNF installation
   of the exact lab metapackage. Installed RPM header digests distinguish
   packages that have identical names and versions.
5. Acceptance reruns `update_receipt.py` against the artifacts. The selected
   parent must still be clean and unchanged. Git advances the local ref only
   if its previous value still matches and the ref is free of worktrees.

## Review the result

Set `RUN` to the printed absolute evidence directory. Inspect `state.json`
first. Only a completed run should be expected to have a passing receipt.

```sh
python3 -m json.tool "${RUN:?}/state.json"
git -C "$RUN/repos" rev-parse HEAD
git -C "$RUN/repos" show --stat --oneline HEAD
make -C "$RUN/repos/integration" check-pins
python3 -m json.tool "$RUN/build-receipt.json"
```

Expect `status` to be `build-tested-not-hardware-qualified`. Compare the
receipt's `candidate` to `candidate_pin` and `source_integration_commit` to
`integration_pin`. Record `controller_commit` separately. It identifies
the build logic that ran. Expect `passed: true` and `hardware_tested: false`.

For an upstream update, set `base` to `state.json`'s `base` commit and
run `git -C "$RUN/repos" diff --submodule=log "$base" HEAD`. Inspect
the actual spec and lock changes in the affected child repositories.
For replay the base and candidate coincide. Compare to the previous
release instead.

| Under `$RUN/` | What to retain or inspect |
|---|---|
| `state.json`, `candidate.mk`, `build.log`, `tool-image.txt` | Previous and selected refs, build path, flags, failures and tool identity |
| `build/kernel-inputs/`, `build/driver-inputs/`, `build/driver-srpm/` | Prepared inputs, hashes and matching source RPM for future reuse |
| `build/board-inputs/kernel-dts.tar.xz` | Prepared board input when the kernel was built. Retain the original archive on a reuse path. |
| `build/actmon-base/`, `build/kernel-repo/` | Monitor inputs and signed candidate RPMs. Add the remaining approved dependencies before staging a complete snapshot. |
| `build/closure/root.log`, `build/installed-rpm-headers.txt` | What the isolated lab transaction actually installed |
| `build-receipt.json` | Package identities, repository and key hashes, source RPM digests, tool ID, reuse evidence and closure log digest |

Updates advance `updates/build-tested`. Replay advances
`updates/replay-build-tested`. Neither moves the main branch, publishes
RPMs or touches a board. Preserve generated child commits under durable
refs before retiring any worktree. Archive artifacts and records outside
scratch. [Review generated changes](../CONTRIBUTING.md#review-an-upstream-refresh)
before choosing a candidate for [staging](images.md).

## When a run stops

| Observation | Next step |
|---|---|
| `unchanged` or `deferred` | Inspect discovered versions and base. Use replay for an intentional build of existing pins. |
| Dirty checkout, missing pin or divergent refs | Inspect the parent and child histories. Reconcile in a separate clean checkout. Preserve ongoing work. |
| Rebase conflict, empty commit, changed donor or DTB | Compare behavior to the prior series. Review any new references and pin the resolution in a fresh candidate. |
| Failed reuse or signature check | Recover the matching artifacts and signer. If inputs really changed, rebuild the affected component. |
| Mock or DNF failure | Compare the first failing log, exact ABI, dependency floors, available signed packages and installed headers. Preserve the failed directory. |
| Ref moved or is checked out | Review `git -C .. worktree list` and the new selection. Never force an older result over it. |

A repair confined to the build controller may allow resuming the existing
Make graph after confirming component inputs are unchanged. Keep both logs
and controller revisions. Never edit frozen sources, receipts or completion
markers to make a failed candidate pass.

Next, [stage a snapshot and compose an image](images.md) or
[review the test plan](testing.md).
