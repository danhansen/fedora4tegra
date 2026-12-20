[Home](../README.md) / [Building](building.md) / Snapshots and images

# From signed packages to a bootable image

**Already have an approved snapshot?** Go straight to
[Compose from prebuilt RPMs](#compose-from-prebuilt-rpms). No kernel build,
RPM signing key or running repository server is required.

**Preparing a new snapshot?** First select the package set and stage it
outside the live channel. Use the same directory for image composition and
upgrade tests. [Promotion](../RELEASING.md) is a separate decision.

Run these commands from **`integration/`** of the selected parent.
Use absolute, private paths without spaces. In shell examples set variables
in the invoking shell. Values in `config.local.mk` are visible to Make,
but do not set shell variables in your terminal.

## Stage a private snapshot

### Select the contents

For `repo-stage`, `BASE_REPO` means a **curated directory of binaries**.
The build baseline and `$RUN/build/kernel-repo/` each supply only part
of a typical new selection. Assemble a fresh directory from the reviewed
inventory. Check the files against their original receipts.

- Take the selected kernel family, matching modules, profiles and any
  rebuilt board RPM from the candidate. Add the retained board or monitor
  packages on reuse paths. Include the ACTMON akmod and common files.
- Include the approved device firmware, compute, compiler, toolkit, platform,
  test and inference packages needed by the advertised profiles. Add
  `tegrastats` for AGX lab tests. Keep historical or competing builds out.
- Supply `RPM-GPG-KEY-tegra-build` containing the approved public keys,
  including any upstream RPM signers. Confirm each fingerprint independently.
  Keep source RPMs, matching sources and logs separately.

The stager copies **all top-level binary RPMs** except
`tegra-repos` and its predecessor `tegra-xavier-repos`. It creates and signs a replacement with the
site URL and keys. Existing base RPMs retain their signatures. The optional
`REPO_EXTRA_RPMS` list is for reviewed local additions whose copies should
be signed during staging. Keep already signed upstream packages in the base.

### Set site policy

Use a durable `REPO_WORK` on one filesystem for staging and serving.
Configure `SIGNING_DIR` and `SIGNING_FINGERPRINT` as in the
[builder setup](building.md#set-up-the-builder). The default loopback
address works only on the builder. For LAN deployment replace both loopback addresses and the client CIDR in
`config.local.mk` with your trusted interface, client subnet and reachable URL.

```make
REPO_WORK := /srv/tegra/private
REPO_BIND := 127.0.0.1
REPO_CLIENTS := 127.0.0.1/32
REPO_PORT := 8080
REPO_BASEURL := http://127.0.0.1:8080/tegra/f45/aarch64/
```

The URL goes into the client's repo RPM. Verify it from the client network
and bump `repository/tegra-repos.spec` when replacing a distributed
URL or key set. The repo file uses `%config(noreplace)`, so check local
overrides and `.rpmnew` during upgrades. Both RPM and metadata signature
checks are enabled. HTTP on a private LAN provides no confidentiality.

### Stage and verify

Run `make tools` once if the RPM tool image is missing. Set `CURATED` to
the approved input directory. Stage in one invocation and read the printed
`snapshot.XXXXXXXX` name. The suffix consists of eight letters or digits.

```sh
make repo-stage BASE_REPO="${CURATED:?}"
```

Set `id` to that **name only** and `REPO_WORK` in your shell to the same
absolute path as in Make. Keep the manifest digest for the release record.

```sh
make repo-check REPO_WORK="${REPO_WORK:?}" REPO_SNAPSHOT="${id:?}"
SNAPSHOT="$REPO_WORK/$id"
sha256sum "$SNAPSHOT/SHA256SUMS" "$SNAPSHOT/repodata/repomd.xml"
```

The check uses the designated release fingerprint for `SHA256SUMS.asc` and
`repodata/repomd.xml.asc`. It compares the public bundle, enumerates the
files again, verifies RPM signatures and rejects duplicate RPM identities.
Review the actual list for omissions, extra versions and unintended files.
A signed repository can still lack a dependency or contain an older release.

Staging generates `$REPO_WORK/trust/RPM-GPG-KEY-tegra-build` from the
approved base. Validate that bundle before distributing it. A separate
verification host can use an independently provisioned `REPO_TRUST_DIR`.
Keep the signing key out of that directory.

## Compose from prebuilt RPMs

You need the selected checkout, a complete local signed snapshot, the
matching public bundle and full release fingerprint, a private image output
directory and access to the Fedora repositories. Record the Fedora package
inventory as well. Those repositories can change between composes.

Use the [Linux builder prerequisites](building.md#set-up-the-builder) plus
`ssh-keygen` for basic login. Build any missing tool images once.
`boot-server` supplies `qemu-img` for export even on the local disk path.
Building the container starts no services.

```sh
make check-pins
make tools
podman build --target image-builder -t localhost/tegra-image-builder:f45 containers
podman build --target image-inspector -t localhost/tegra-image-inspector:f45 containers
podman build --target boot-server -t localhost/tegra-boot-server:f45 containers
```

### Choose the deployment

| Input | Choice |
|---|---|
| `SNAPSHOT` | Absolute path to the staged directory, a retained immutable snapshot or a verified local copy. Use an exact path throughout. |
| `REPO_TRUST_DIR` | Directory containing the independently trusted `RPM-GPG-KEY-tegra-build`. Set `SIGNING_FINGERPRINT` to the full expected release fingerprint. |
| `TEGRA_BOARD` | `xavier-nx` (default) or `agx-xavier`. Set the board explicitly in saved build commands. |
| `MODULE_VARIANT` | `0000` or `0001` for NX on P3509. `p2972-0000` for AGX local boot. Check the actual module and carrier. |
| `BOOT_MODE` | `sdcard` for a raw GPT disk with systemd-boot and unified kernel images (UKIs). NX defaults to `pxe` for GRUB and whole-image NBD. AGX requires and defaults to `sdcard`. |
| `TEGRA_PROFILE` | Choose [boot, compute, devel or lab](../README.md#what-you-can-build). Use `IMAGE_PACKAGES` only for extra RPM names. |
| `BOARD_MAC` | Actual nonzero unicast Ethernet MAC for local boot. It personalizes the DTB. |
| `IMAGE_WORK` | Fresh, private, disk-backed absolute path. Budget for the full virtual disk and export. |
| `SSH_PUBLIC_KEY` | Absolute path to one plain OpenSSH public key. Keep the private key on the client. |

### Example for a Xavier NX developer kit

This composes a local `compute` image for P3668-0000. Set the shell
variables above. The example grants the SSH key holder **passwordless root
access through sudo** for a private development board. Select `BASIC_SUDO=none`
for an unprivileged account if you have a separate administration plan.

```sh
make image TEGRA_BOARD=xavier-nx MODULE_VARIANT=0000 \
  BOOT_MODE=sdcard TEGRA_PROFILE=compute \
  IMAGE_REPOSITORY="${SNAPSHOT:?}" IMAGE_WORK="${IMAGE_WORK:?}" \
  REPO_TRUST_DIR="${REPO_TRUST_DIR:?}" SIGNING_FINGERPRINT="${SIGNING_FINGERPRINT:?}" \
  BOARD_MAC="${BOARD_MAC:?}" IMAGE_HOSTNAME=xavier-nx-dev \
  PROVISIONING=basic SSH_PUBLIC_KEY="${SSH_PUBLIC_KEY:?}" BASIC_SUDO=passwordless
```

KIWI creates `fedora` (UID 1000) with key-only SSH and cloud-init disabled.
Set `LOGIN_USER` to change the account name. Choose a unique hostname for
each machine. `lab` defaults to passwordless sudo. The smaller profiles
require an explicit choice.

All profiles from 45.1-17 include automatic cooling. The image verifier
checks the fan service boot link, unit files and NVIDIA controller. It
rejects unexpected power or maximum fan startup links. On the board,
confirm `systemctl is-enabled tegra-fan.service` and
`systemctl is-active tegra-fan.service`. Check fan RPM and temperatures
under sustained load before qualifying a release. A forced maximum speed
during benchmarking does not exercise the automatic profile.

For AGX lab qualification choose `TEGRA_BOARD=agx-xavier`, `MODULE_VARIANT=p2972-0000`,
`BOOT_MODE=sdcard`, `TEGRA_PROFILE=lab` and `IMAGE_PACKAGES=tegrastats`.
Make selects `Cloud-Tegra-SystemdBoot` for a local disk and `Cloud-Tegra`
for PXE. Check the embedded DTB against the chosen hardware. Review the target partition layout separately. Never write
a generic whole-disk image over the existing AGX eMMC layout.

For **cloud-init** set `PROVISIONING=cloud-init`, omit the basic-login key
and sudo arguments and supply a separate deployment policy. Use a NoCloud
directory URL ending in `/` via `NOCLOUD_URL` or an embedded `SEED_DIR` with
`user-data` and `meta-data`. A separate CIDATA image can be built with
`make seed`. A previous embedded seed under separately mounted `/var` failed
early discovery. Verify first login before relying on this path. Without
provisioning data the generic cloud image provides no default login.

Without an explicit `IMAGE_WORK`, Make keeps outputs under
`work/images/BOARD/VARIANT/PROFILE/BOOT_MODE/`. Use a fresh directory for
each change in snapshot, deployment inputs or identity. See the
[migration guide](migration.md) before reusing an earlier builder.

## Inspect the image

`make image` calls `image-baseline`, which verifies the snapshot and stages
the pinned KIWI description with `image-inputs`. It composes a disk with
KIWI, then calls `image-export`. Export first runs `image-check` on the
actual disk using read-only guestfs, then checks and compares the converted
image with QEMU. It never writes physical media.

| File under `$IMAGE_WORK/` | Meaning |
|---|---|
| `description/deployment-inputs.json` | Description and exporter identities, selected RPM/key content, board, boot and account policy |
| `kiwi/result.code` and `kiwi/result.log` | KIWI outcome and diagnostic log. Require success and a nonempty log. |
| `image-check.json` | Offline disk, boot, profile, installed header and deployment checks. Expect `passed` true and `hardware_tested` false. |
| `tegra-sdcard.raw` and `tegra-sdcard.sha256` | Local disk export and checksum |
| `tegra-pxe.qcow2` and `tegra-pxe.sha256` | Network-root export and checksum. Provision matching external boot assets separately. |

```sh
python3 -m json.tool "$IMAGE_WORK/image-check.json"
(cd "$IMAGE_WORK" && sha256sum --check tegra-sdcard.sha256)
```

For local images inspect the ESP, loader, kernel, initramfs, embedded DTB,
root UUID, EFI policy and command line. Check the selected profile and
actual installed package inventory. The local firmware overlay workaround
also needs live DT verification. For PXE confirm the served kernel, initrd,
DTB and arguments correspond to the disk. See `integration/boot/README.md`.

## Iterate without starting over

- Reuse the persistent `KIWI_CACHE` for compatible builds. `KIWI_CACHE=`
  requests a deliberate cold compose. Changed deployment inputs require
  a fresh `IMAGE_WORK`. Preserve failed logs before retrying.
- For a completed KIWI disk, use `make image-check` or `make image-export`
  with the same `IMAGE_WORK`, `BOOT_MODE` and `IMAGE_REPOSITORY`. Verify
  snapshot trust first. These targets do not recompose the disk.
- For package development, keep a verified baseline immutable. Apply a
  recorded DNF transaction to a fresh writable copy or short-lived overlay.
  Use the running guest's package manager or shut it down before offline
  work. Never edit a served or mounted disk offline. Replay the delta from
  the clean baseline before relying on it.

Finish all image operations before promotion moves the staged directory.
Keep personalized images private. Proceed to [Testing and qualification](testing.md).
