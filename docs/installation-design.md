[Image guide](images.md) / Installer design

# Installing Fedora on Jetson from one command

**Proposal.** The current [KIWI workflow](images.md) produces a personalized
disk image. It does not write hardware. The commands below describe the
proposed installer interface. No public flash program is available yet.

The [offline installer targets](../integration/installer/README.md) implement media preparation and validation for AGX and NX. Hardware flashing remains a separate qualification step.

## Operator experience

Connect one supported board in USB recovery mode. Attach the intended
storage and provide a public SSH key for initial access. Start with a
Linux x86-64 host. For example, to install Fedora with CUDA runtime on
an AGX Xavier with an NVMe drive, the proposed command is

~~~sh
fedora4tegra flash --target nvme --profile compute \
  --firmware auto --ssh-key ~/.ssh/id_ed25519.pub
~~~

Use `--plan` to stop before persistent writes, `--bundle PATH` for a
previously downloaded signed release and `--firmware keep` to prohibit
firmware writes. Planning may require a volatile recovery boot. A plan
must list that requirement before the user enters recovery. Verify that a
login is possible and show the account and sudo policy before proceeding.

The target names the **root filesystem destination**. Always display the
boot destination separately. Detect the module and carrier, never guess
between disks. Require an explicit drive identifier when ambiguous.
Show model, capacity, current partitions, affected ranges, expected
firmware change, backup status and what will be lost. Ask once for
confirmation tied to the selected board, disk and plan. If a later check
changes the plan, stop and require a fresh review.

## One release, several storage layouts

| Board | Fedora root | Boot storage | Initial support |
|---|---|---|---|
| AGX Xavier P2888-0004 / P2822 | NVMe | Firmware and one 2 GiB ESP on eMMC | First target, based on a manual installation |
| Same AGX | eMMC APP | Same eMMC boot layout | Check profile fits with space for updates |
| Same AGX | SD | Same eMMC boot layout | Verify recovery access and SD drivers before enabling |
| Xavier NX P3668-0000 / P3509 | microSD | QSPI firmware, ESP on SD | Separate qualification |
| Same NX | NVMe | QSPI firmware, ESP on NVMe | Verify firmware boot path first |
| Xavier NX P3668-0001 | eMMC or NVMe | Module-specific firmware and ESP | Block pending firmware and layout qualification |

Reject unsupported combinations. An NX SD development module has no
on-module eMMC target. An AGX NVMe install still depends on internal
eMMC. See [NVIDIA flashing guidance](https://docs.nvidia.com/jetson/archives/r35.6.2/DeveloperGuide/SD/FlashingSupport.html)
and the [project firmware layout](../source/tegra-uefi/XAVIER.md).

Keep the qualified AGX 26 GiB APP geometry even with the root on NVMe.
Boot firmware contains absolute locations. Changing APP size can break
one boot chain while the other still works. The 2 GiB ESP is specific
to this layout. Check capacity for three UKIs, the next staged UKI, a
capsule, boot manager files and filesystem overhead using actual sizes.
A second visible ESP can prevent automatic capsule discovery. Stop on
conflicts rather than modifying unrelated disks.

## Build once and personalize at installation

1. CI selects the Fedora release, immutable signed RPM snapshot, kernel
   ABI, matching driver set and board templates. Keep the existing KIWI
   route as the reference. First split a verified private compose into
   boot and root inputs and rehearse deployment using disk files.
2. For public distribution, produce a reusable ARM64 root with no board
   MAC, SSH credentials, machine ID, host keys or private repository.
   Include only cleared components. Otherwise offer local composition
   with separately obtained vendor inputs. Sign the inventory, hashes,
   storage requirements and supported board/firmware combinations.
3. In a private local copy, assign unique filesystem identifiers and
   generate fstab, command line and deployment configuration from the
   same plan. Apply EEPROM identity to the correct DTB and install the
   chosen user policy. Use the board RPM, dracut and ukify. Do not edit
   a signed UKI in place. Require a supported trust path if Secure Boot
   is enforced. Verify the resulting UKI, DTB, root selection, SELinux
   policy, boot-critical drivers, RPM signatures and fan enablement.
4. Keep the signed release immutable. Record the hashes of personalized
   artifacts separately for readback. Keep machine-specific records local.
   A firmware capsule signature does not authenticate a personalized UKI.

## Fedora ARM64 base image experiment

The [official Fedora 45 ARM64 Cloud directory](https://dl.fedoraproject.org/pub/fedora/linux/releases/45/Cloud/aarch64/images/)
includes `Fedora-Cloud-Base-UEFI-UKI-45-1.4.aarch64.qcow2`. A read-only
libguestfs inspection after Fedora checksum signature and SHA-256 verification
found the following differences. These observations apply to 45-1.4 only.

| Item | Downloaded Fedora Cloud UKI | Current local-disk KIWI profile |
|---|---|---|
| Virtual disk | 5 GiB, about 2.4 GiB available on root | 16 GiB before target growth |
| ESP | 1,000 MiB, shim and GRUB files, Fedora UKI | 1,024 MiB, systemd-boot and a board-specific UKI |
| Btrfs | Default root, home and var subvolumes | Explicit root, boot, home and var subvolumes |
| Kernel | 7.2.11-300.fc45.aarch64 | Coordinated Tegra kernel with matching external modules |

Test the official base before maintaining another image pipeline.
Verify Fedora's signed checksum with the independently trusted Fedora
key. Reject backing files and unexpected formats. Work on an isolated
copy, with a disposable native ARM64 build environment or full-system
emulation. Grow storage before installing the profile. Mount the actual
subvolumes and ESP. Use DNF with the verified snapshot and Fedora
repositories to solve the complete package transaction, checking the
selected kernel and all external modules. The repo override installed
by the boot profile takes effect only on the next DNF invocation.
Resolve incompatible cloud kernel and boot packages in the copy. Keep
the source image untouched.

Normalize the root to the local KIWI contract or implement an explicit,
tested verifier for the alternate layout. The current verifier expects
a separate boot subvolume. Reuse the KIWI board preparation and UKI
policy. Verify the initrd can reach the selected disk before switch-root.
Check cloud-init, login, grow-once behavior and SELinux labels. Explicitly
review the current permissive SELinux boot option before any public release.

Measure download size, build time, upgrade behavior and the number of
special cases against a KIWI compose from the same RPMs. Use the simpler
qualified producer for CI. The flash command consumes the same validated
outputs from either producer. An official Fedora input does not make
the result an official Fedora image.

## Flash sequence

1. Verify release signatures before running any supplied code. Check the
   exact board, carrier, fuse state, power and recovery readiness. Use
   NVIDIA recovery tools and a RAM environment to inspect eMMC and target
   disks on the Jetson. Never select a host device by a Linux disk name.
2. Validate both GPT copies, firmware layout, boot slots and trust.
   `auto` keeps compatible current firmware. Use a matching signed
   capsule when an existing trusted boot path supports it. If factory
   bootstrap or repartitioning is necessary, disclose the full eMMC
   impact and require a qualified USB recovery recipe. Reject unknown
   trust and fused configurations. Never provision fuses automatically.
3. After approval, recheck hardware identity on every reconnect. For
   split AGX installs prepare and read back the external root first.
   For an eMMC bootstrap construct the complete matching layout and
   payloads together. Preserve both firmware chains and any working
   fallback wherever the operation allows. A factory reset requires
   independent recovery and an explicit data-loss warning.
4. Stage the verified boot files last when updating in place. Use
   systemd-boot on the selected ESP and the supported firmware handoff.
   Do not assume writable EFI variables. Do not arm an update capsule
   until its prerequisites and recovery path are verified.
5. Confirm the selected root, ESP, kernel, DTB, drivers, automatic fan,
   network, login, usable capacity and package feed after boot. Exercise
   CUDA for compute profiles. Check capsule status when relevant and
   repeat boot without USB recovery. Report unverified boots as pending.
   On interruption inspect actual state before resuming. Never blindly
   retry a partition write or claim a firmware fallback restores user data.

## CI acceptance

Test layout changes first on sparse disk fixtures, including wrong board,
changed disk identity, undersized storage, a second ESP, wrong firmware
offsets, tampered payload and interrupted writes. Verify both primary and
backup partition tables and compare every untouched region. Gate each
supported combination on real cold boot, upgrade and recovery results.
Publish the signed bundle only for combinations in that release record.
