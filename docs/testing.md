[Home](../README.md) / [Building](building.md) / [Images](images.md) / Testing

# Testing and board qualification

State the claim first. A unit test can show that a packaging regression is
fixed. An isolated install can show that DNF found the right packages. Only
a run on the identified board can establish what booted and how it behaved.

[Coverage](#select-coverage) · [Host checks](#check-the-source-and-build) · [Upgrade](#test-the-transaction) · [Boot](#verify-boot-and-recovery) · [Hardware](#run-the-lab-plan) · [Decision](#record-the-result)

## Select coverage

Use the changed code and its demonstrated consumers to choose regression
tests. Keep the reproducer, expected outcome, original failure and corrected
result together. Include relevant packaging and boot checks whenever their
artifacts change.

| Change | Evidence to collect |
|---|---|
| Driver bug | Reproduce the failing operation, compare before and after, verify the selected and loaded provider. Exercise the affected consumer and error or recovery path. |
| Tegra peer memory | Build the [external KUnit consumer](../integration/tests/nv-p2p/README.md) from the RPM kit. Qualify real transfers and teardown separately. This provider normally loads only for a peer. |
| CPUFreq, EMC, power or thermal policy | Check the exact control, applied limits, transitions, error handling, measured response and restoration. Verify fan ownership and independent protection. |
| Network driver or early network boot | Verify the initramfs and loaded NIC bytes, route, link, traffic, pressure and recovery on the intended wired path. |
| Board, kernel ABI, boot or image | Verify prepared DTBs, matched packages, boot files, live tree, cold and warm boot, first login, cooling and independent recovery. |
| Profile, repository, signing or upgrade policy | Check signed metadata and packages, install, upgrade, failure behavior, fallback and client recovery. |
| New board, first qualification or broad change | Run the applicable complete qualification on that combination. Include fresh composition and upgrade paths and exercise each advertised capability. |

A control change alone does not justify an unrelated subsystem stress test.
Document the dependency or observed failure that warrants expanding scope.
Keep existing board storage and retired storage tests outside this procedure.

## Check the source and build

From the selected **parent** run the following. For a generated update use
`$RUN/repos`, since the controller checkout can still select the old parent.

```sh
git rev-parse HEAD
git submodule status
git status --short
make -C integration check-pins
make -C integration check-staging
```

The [hosted source workflow](../.github/workflows/source-selection.yml)
performs these Make checks on a disposable runner when the sibling repos
are reachable over public HTTPS. It has read-only permissions. It cannot
produce a signed release or hardware result. The independent tmt
`/plans/static` plan runs integration unit tests.

For board verification set `DTS_ARCHIVE` to the retained
`$RUN/build/board-inputs/kernel-dts.tar.xz` from the matching kernel build.
For a driver-only update use the original kernel producer's archive. Use
a host with GCC, `dtc`, `fdtoverlay` and the test dependencies available.

```sh
make -C integration check-board KERNEL_DTS_ARCHIVE="${DTS_ARCHIVE:?}"
```

`check-board` compiles all board variants, runs the board and refresh tests
and compares the outputs to reviewed DTB hashes. Use `make -C integration
check KERNEL_DTS_ARCHIVE="$DTS_ARCHIVE"` for the broader coordinated suite,
which includes the board check. Investigate every mismatch before changing
a reference.

Review the [build receipt](building.md#review-the-result) and the
[image check](images.md#inspect-the-image). Compare the actual selected
RPM files and installed header digests, especially after a replay with
identical version strings. Record the exact snapshot and image checksum.

## Test the transaction

Use the signed **immutable snapshot** in an isolated install root or a
disposable copy. Retain a clean previous release as the recovery baseline.
An in-progress DNF transaction can span several HTTP requests. A moving
channel may change between them.

1. **Fresh installation.** Resolve the chosen entry package and all its
   dependencies together. Verify the Fedora sources, kernel providers, both
   prebuilt kmods, device firmware, board and profile chain. Check that
   a smaller profile has not acquired the lab metapackage.
2. **Upgrade.** Start with the previous supported release and a second
   clean copy for rollback. Preview, review and perform the intended DNF
   transaction on the disposable copy. Retain the transaction log, before
   and after inventory, RPM headers, package sources and boot entry hashes.
3. **Failure cases.** Use isolated fixtures for missing or invalid metadata,
   stale caches, a missing board or kmod, and a newer stock Fedora kernel.
   Check that a partially resolved Xavier upgrade cannot displace the
   working boot set. Record whether unrelated Fedora updates still work.
4. **Recovery.** Demonstrate boot of the preserved entry or restored root
   and a working package source. Record which state was recovered and how.

On a disposable client use the [scoped DNF preview and installation](pipeline.md#4-deploy-on-an-existing-fedora-target).
Supply a versioned URL and exact package identities. An unrestricted
upgrade may also select unrelated Fedora packages.

### Why check the second DNF invocation?

`tegra-xavier-boot` installs
`/usr/share/dnf5/repos.override.d/60-tegra-kernels.repo`. DNF5 reads it
on the **next** invocation. It excludes selected stock kernel packages
from `fedora`, `updates` and `updates-testing` while allowing userspace
and `kernel-headers` updates. Check additional repository IDs, overrides
and existing boot entries separately. The lab repo has priority 10 and
`skip_if_unavailable=1`. A successful general Fedora update can therefore
hide an unavailable Tegra feed.

## Verify boot and recovery

Before rebooting, check the real EFI System Partition (ESP), free space,
candidate entry and fallback bytes. A successful RPM transaction can
survive a failed `kernel-install` hook.

- **Local boot.** Inspect the selected UKI's kernel, initramfs, DTB, root
  UUID and arguments. Check the required early drivers, firmware and
  default loader selection. A board-only update leaves existing UKIs
  untouched. Prefer adding a matched kernel beside the fallback.
- **DTB-only refresh.** On an approved disposable deployment follow
  `source/tegra-board/README.md` for `refresh_board_ukis.py VERSION`.
  Select one candidate kernel, serialize writers and budget space for
  staging and the saved copy. `.efi.previous` requires manual recovery.
  Never refresh the working fallback in the same operation.
- **PXE.** Match the actual external kernel, initrd, DTB, arguments and
  disposable network root. Keep the existing recovery service intact.

With serial observation and a verified fallback, exercise an approved
one-time boot. Confirm the module, carrier, boot medium, firmware identity,
`uname -r`, effective device tree and boot log. Compare the live tree with
the personalized tree, allowing for documented firmware fixups. Check
login, privileges, networking, time, service failures, fan ownership,
temperature readings and thermal trips before sustained work.

Test a warm reboot and operator-controlled cold boot for the release
combination. Leave persistent boot order and firmware slots alone. Stop
for an unexpected board, missing fallback, unsafe cooling, boot anomalies
or unexplained provider changes. Keep the serial log and failure evidence.

## Run the lab plan

The active plan is `integration/plans/hardware.fmf`. It requires the
**lab** profile, an identified aarch64 guest, an ordinary SSH account
with `sudo -n`, verified host keys, tmt with the connect provisioner and
rsync. Both plan and tests are disabled without the explicit context.
Override the lab defaults with the approved guest and peer for this run.

For `boot`, `compute` and `devel`, test the actual smaller installation.
Verify the boot contract, an application using CUDA for `compute` and a
compiled and executed SM72 example for `devel`. Installing the lab stack
to satisfy the plan changes what is being tested.

### Pin the expected identity

Derive these two values from the approved `kernel-core` and
`tegra-xavier-lab` files with RPM on the builder or in the tools container.

```sh
rpm -qp --qf '%{VERSION}-%{RELEASE}.%{ARCH}\n' "${KERNEL_CORE_RPM:?}"
rpm -qp --qf '%{VERSION}-%{RELEASE}\n' "${META_RPM:?}"
```

Put the values in a private environment file outside the source export.
For example, the 7.3.8 selection with metapackage release 18 on NX gives
the following. Replace them for the candidate under test.

```ini
TEGRA_EXPECTED_KERNEL=7.3.8-300.9.tegra.64k.va48.fc45.aarch64
TEGRA_EXPECTED_META=45.1-18.fc45
TEGRA_EXPECTED_BOARD=xavier-nx
TEGRA_ACCEPTANCE_SCOPE=full
```

Use `agx-xavier` for AGX P2972-0000 and include `tegrastats` in that lab image.
`xavier-nx` matches either NX SKU, so check the exact SKU separately. For a
cold rebuild include `TEGRA_EXPECTED_KERNEL_NOTES_SHA256` from the entire
`.notes` section of the trusted build's `vmlinux`. Never derive expected
identities from the guest being checked.

### Start with a focused run

From the candidate **parent**, set `ENV_FILE` and `KNOWN_HOSTS` to absolute
private paths and `GUEST` to the verified test machine. This example selects
only the module checks. Use a short, private path writable on the runner
and the guest's disposable root. tmt may copy the whole discovery tree,
including ignored files. Export only the selected integration commit.

```sh
test_run=$(mktemp -d /var/tmp/tegra-test.XXXXXXXX)
mkdir "$test_run/source"
recipe=$(git rev-parse HEAD:integration)
git -C integration archive "$recipe" | tar -xC "$test_run/source"
(
  cd "$test_run/source" || exit 1
  env -i HOME="$HOME" USER="$USER" LOGNAME="$LOGNAME" PATH="$PATH" \
    LANG=C.UTF-8 SSH_AUTH_SOCK="${SSH_AUTH_SOCK:-}" TMT_CONFIG_DIR="$test_run/config" \
    TMT_SSH_STRICT_HOST_KEY_CHECKING=yes TMT_SSH_BATCH_MODE=yes \
    TMT_SSH_USER_KNOWN_HOSTS_FILE="${KNOWN_HOSTS:?}" \
    tmt --context target=tegra-rpm-candidate run --id "$test_run/run" --keep --all \
      --environment-file "${ENV_FILE:?}" plan --name '^/plans/hardware$' \
      provision --how connect --guest "${GUEST:?}" --user fedora \
      --ssh-option "UserKnownHostsFile=$KNOWN_HOSTS" \
      tests --name '^/tests/hardware/modules$'
)
```

Use the actual non-root user if different. Confirm the effective SSH
options and selected test list in the run. Use a fresh run ID each time.
The plan checks kernel and metapackage identity, board compatibility,
provisioning state and relevant RPM payloads before executing the tests.

### What the five tests cover

| Test name under `/tests/hardware/` | Evidence and limitations |
|---|---|
| `modules` | RPM ownership, provider path, vermagic and dependencies for all 18 coordinated modules and the separate ACTMON module. Compares live ELF build IDs for nvgpu, nvmap, host1x, nvethernet, nvpmodel_emc_cap and tegra_cactmon. |
| `cuda` | 23 SM72 cases three times. Require 69 passes with no missing cases, skips, failures or timeouts. |
| `llama` | GPU-offloaded FP16 reference smoke test. Performance needs a separate matched comparison. |
| `platform` | Read-only power controls, fan policy and native ownership, sensors, thermal protection and a nonnegative `mc_all` read. Measure response under load separately. |
| `ethernet` | Wired traffic, pressure, 600-second soak, recovery and independent raw result audit. Requires an approved peer and an idle test system. |

For management-only regression set `TEGRA_ACCEPTANCE_SCOPE=management`
in the file **and** select `tests --name '^/tests/hardware/platform$'`.
The environment variable narrows RPM verification only. Initialize GPU
devfreq through the qualified path first and verify native fan ownership
has returned. Set `TEGRA_MANAGEMENT_ACCESS_AUDIT=1` to include the
read-only control and fuse-access diagnostic on supported builds.

For full lab qualification use `full`, remove the final test selector and
the preceding continuation backslash, and set `TEGRA_IPERF_SERVER` to
the approved wired peer running iperf3 on port 5203. Verify the route and
set `TEGRA_INTERFACE` for an ambiguous NIC. Preserve all raw results.
Do not run the pressure workload alongside live services.

## Check optional accelerators

Build [the accelerator probes](../integration/tests/accelerators/README.md)
from the selected header pins. CTest exercises the task adapter and synthetic replies.
On a later test boot, confirm the exact providers, embedded DTB, SKU and
firmware, then run the Falcon and R5 probes. Record those independently
from a cuDLA known-answer inference and a PVA-only image filter. The
ordinary CUDA and reference model tests cover neither accelerator.
Keep the [peer-memory KUnit suite](../integration/tests/nv-p2p/README.md)
separate from tests of physical peer DMA.

## Record the result

Keep the exact inputs, selected tests, run ID, logs, raw data, pass/fail
counts, gaps and recovery result in the [release record](release-record.md).
Treat setup failures, skipped cases and timeouts as unresolved. Separate
inherited evidence from new results.

Policy transitions, sustained thermal behavior, native akmods rebuilds
and matched-clock performance need their own trials when claimed. Collect
prebuilt-module evidence before changing installed kmods. After a native
rebuild verify boot artifacts and loaded bytes again. Plan explicit state
restoration for clock and power trials. The historical performance adapter
leaves clock constraints set.

Decide what can ship in the [release procedure](../RELEASING.md).
