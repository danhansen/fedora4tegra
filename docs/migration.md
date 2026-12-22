[Home](../README.md) / [Workflow](README.md) / Migration

# Moving from Xavier names to fedora4tegra

**fedora4tegra** is the superproject for Fedora on NVIDIA Tegra. Use
`tegra` for shared tooling and packages and the product name for the
board. The supported build choices are still Jetson AGX Xavier and
Jetson Xavier NX. Each new family needs its own reviewed software
selection, hardware mapping, recovery path and qualification.

**Working on an existing installation?** Keep its original image, boot
entries, signed snapshot and source selection available. Test the transition
on a disposable copy first. Renaming the sources changes neither an installed
system nor the channel that serves it.


Start with a [fresh checkout](../README.md#inspect-a-source-selection). Keep prior worktrees until local changes and private signing inputs are accounted for.

## Update the builder

Start with [builder configuration](building.md#set-up-the-builder).
Review `integration/config.local.mk`, CI settings and private environment
files individually. Use a new output directory. Rebuild tool images under
the `localhost/tegra-…` tags in the [image guide](images.md). Check
explicit Mock roots, volume names, container names, URLs and file paths.
Keep all signing keys and approved fingerprints separate from build roots.

| Earlier interface | Current interface |
|---|---|
| `XAVIER_PROFILE` | `TEGRA_PROFILE=boot\|compute\|devel\|lab`. The earlier variable is accepted for image composition. Conflicting values fail. |
| `MODULE_VARIANT=p2972-0000` | `TEGRA_BOARD=agx-xavier MODULE_VARIANT=p2972-0000 BOOT_MODE=sdcard` |
| `MODULE_VARIANT=0000` or `0001` | `TEGRA_BOARD=xavier-nx` with the matching variant. Choose `BOOT_MODE=pxe` or `sdcard`. |
| `AGX_FAST_BOOT` | `FAST_BOOT=0` or `1`. The old variable supplies the default when `FAST_BOOT` is unset. |
| `Cloud-Xavier-NX` and `Cloud-Xavier-NX-SystemdBoot` | `Cloud-Tegra` and `Cloud-Tegra-SystemdBoot`. Make selects the KIWI profile from the boot mode. |
| `xavier-sdcard.raw` and `xavier-pxe.qcow2` | `tegra-sdcard.raw` and `tegra-pxe.qcow2` with corresponding `.sha256` files |
| `make tegra-xavier-firmware-rpm` and `make tegra-xavier-cdi-rpm` | `make tegra-firmware-rpm` and `make tegra-cdi-rpm` |
| `target=xavier-rpm-candidate` | `target=tegra-rpm-candidate` with the [`TEGRA_*` test environment](testing.md#pin-the-expected-identity) |
| `XAVIER_EXPECTED_BOARD=p2888` or `p3668` | `TEGRA_EXPECTED_BOARD=agx-xavier` or `xavier-nx` respectively |
| `xavier-maintenance@` user units | `tegra-maintenance@` and `tegra-maintenance-alert@` with `~/.config/tegra/maintenance.conf`. Avoid running overlapping timers. |
| `XAVIER_FUSE_STATUS`, `XAVIER_FUSE_SOURCE`, `XAVIER_ESP_FIXTURE` | `TEGRA_FUSE_STATUS`, `TEGRA_FUSE_SOURCE`, `TEGRA_ESP_FIXTURE` for the opt-in diagnostics |

With only the module variant specified, the composer infers AGX for
`p2972-0000` and NX for `0000` or `0001`. With no board or variant it
defaults to NX `0000`. Set the board, variant, boot mode and profile
explicitly in automation. Use [the worked example](images.md#example-for-a-xavier-nx-developer-kit)
for the snapshot, SSH key, sudo, MAC and provisioning inputs.

## Build the first package set

The four installable [profiles](../README.md#what-you-can-build) keep
the `tegra-xavier-` prefix so dependency resolution stays within one board
family. `tegra-profiles` names the source RPM. Select one of its binary
packages. The smaller `boot`, `compute` and `devel` entry names are unchanged.

| Former binary RPM | Replacement | First version-release before the Fedora suffix |
|---|---|---|
| `tegra-xavier-poc` | `tegra-xavier-lab` | `45.1-13` |
| `tegra-xavier-board` | `tegra-board` | `0.1-17` |
| `tegra-xavier-firmware` | `tegra-firmware`, device firmware only | `35.6.2-3` |
| `tegra-xavier-cdi` | `tegra-cdi`, optional | `1-3` |
| `tegra-xavier-repos` | `tegra-repos` | `45-3` |
| `tegra-xavier-fwupd-remote` | `tegra-fwupd-remote`, optional | `1-6` |

The replacement RPMs provide the earlier names and obsolete older releases.
Use the new names in scripts, inventory checks and package queries.
An exact dependency on an earlier version may still require a coordinated
update. A client on the old feed cannot discover a new URL by itself.

1. Keep the original signed Fedora SRPM. The selected layer in
   `packaging/kernel-tegra/tegra-layer.toml` produces
   `7.3.8-300.9.tegra.64k.va48.fc45.aarch64`. Its numeric build ID sorts
   after both `300.8.tegra.va39` and `300.8.tegra.lab64k.va48`. The Fedora `kernel-*` binary names stay
   unchanged. Never relabel the previous kernel or reuse its kmods.
2. Prepare the [support package baseline](building.md) including
   `tegra-firmware` 35.6.2-4, `tegra-platform-tools` and `tegra-platform-management`
   0.1-12, `tegra-cuda-tests` 0.1-6 and the ACTMON 36.0-5 akmod and common
   files. Include optional packages only where wanted. Keep original
   receipts for all unchanged packages.
3. Use `make replay` for a deliberate build of these exact pins. Check
   `tegra-kmod` 36.5-3.14, both module families against the new kernel,
   the board RPM and the four matching profile RPMs. An upstream discovery
   run can return no changes even when the local layer requires rebuilding.
4. [Stage a separate snapshot](images.md#stage-a-private-snapshot) with
   `RPM-GPG-KEY-tegra-build` containing the approved public keys. Check
   fingerprints independently. Never rename files inside an earlier
   signed snapshot. Keep the original verifier and bundle for that snapshot.

## Move a client on a disposable copy

- Bootstrap the reviewed, signed `tegra-repos` RPM through the previous
  trusted channel or a separately authenticated transfer. Verify its
  digest and signer against the release record before trusting any key
  installed by the RPM. Inspect the transaction before accepting it.
- Confirm `/etc/yum.repos.d/tegra.repo` enables `[tegra]` with both package
  and metadata signature checks. The default channel is
  `/tegra/f45/aarch64/`. Inspect `.rpmnew`, `.rpmsave` and local DNF5
  overrides. Migrate any intentional `xavier` overrides and masks for
  `60-xavier-kernels.repo` to the new names, including `60-tegra-kernels.repo`.
  Avoid accidentally enabling both feeds or masking the kernel policy.
- Run the [transaction checks](testing.md) against the frozen snapshot.
  Confirm the proposed replacements, exact kernel, matched kmods and
  preserved fallback before applying the upgrade. Check boot artifacts
  before reboot and confirm the loaded providers afterwards.
- Fresh images use `/etc/tegra/image-deployment.json` and `tegra-local.dtb`.
  On an upgrade leave the record under `/etc/tegra-xavier` and its
  `xavier-local.dtb` selection together. Two records are an error.
  The installed helper path is `/usr/libexec/tegra/`. Preserve the
  `/usr/lib/firmware/tegra-xavier` search path in existing boot arguments.
- Review `tegra-platform-config.service`, `tegra-power.service`,
  `tegra-fan.service` and `tegra-fan-max.service`. Old unit and helper
  aliases preserve existing references. Check administrator overrides,
  masks and enabled state. Keep the existing `/run/xavier-platform` and
  `/run/xavier-fan` state for a single controller. Recheck cooling before
  opting into power-mode initialization. The Xavier CDI file keeps its hardware name.

Record a fresh install, an upgrade and a recovery test for each advertised
combination. [Promote](../RELEASING.md) only the reviewed snapshot. Restoring
the old feed leaves already installed packages unchanged. Keep an independent
OS recovery route and the previous signed inputs.

## Keep UEFI separate

`source/tegra-uefi` contains `tegra.mk` and `tegra-bup.mk`. Always set
`TEGRA_BOARD` explicitly for single-board builds. Standalone firmware
defaults to `agx-xavier` while the image composer defaults to `xavier-nx`.
The firmware recipes still consume the established `nx` and `agx` payloads.
In `integration/` the release targets
are `firmware-tegra-check`, `firmware-tegra-cabinets` and
`firmware-tegra-publish`. Use `TEGRA_RELEASE`, `TEGRA_PLATFORM` and
`TEGRA_TOOLCHAIN`. Check an individual payload with
`firmware-tegra-check-xavier-nx` or `firmware-tegra-check-agx-xavier`.
The resulting cabinet names are `tegra-xavier-nx.cab` and `tegra-agx-xavier.cab`.
The two-board check and cabinet targets use `TEGRA_BOARDS`, independently
of the single-board image selection.

The opt-in fwupd remote ID is `tegra-firmware`. Verify the existing trust
configuration, board selector, layout and recovery plan before considering
any firmware change. Hardware IDs, capsule class, signing roots, slot policy
and vendor payload names remain independent of the project name. Follow
`integration/FIRMWARE.md` and `source/tegra-uefi/XAVIER.md` for that process.
