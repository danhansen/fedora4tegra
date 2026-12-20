[Home](../README.md) / [Workflow](README.md) / Operator commands

# Configure, build, sign and deploy

Use a trusted checkout. Run builder commands in the **integration**
directory. The commands below keep building, staging, promotion and
installation separate. Start with a signed, qualified baseline. The
repository contains source. You supply Fedora and NVIDIA inputs, trust
keys and any proprietary packages. A fresh clone can run source checks
without those inputs.

## 1. Configure the builder

~~~sh
cd integration
make help
make configure
vi config.local.mk
make show-config
make check-pins
make check-staging
~~~

[The template](../integration/config.example.mk) lists the settings.
The ignored local file is created once with private permissions. It is
trusted Make code. For separate sites pass `SITE_CONFIG=/absolute/site.mk`
to every invocation, including configure. Command-line settings override
the file. Do not paste a private key or passphrase into Make variables.
Keep the GPG home outside the source, baseline and all work directories.

## 2. Choose the smallest build

~~~sh
make tools
make check-config
~~~

Build the RPM tools image once per toolchain change. The replay check
needs the original Fedora SRPM, signed baseline, signer location, free
space and clean source. It never signs a file. Actual builds check the
signer and the RPM installation closure. Prefer an isolated disk-backed
UPDATE_WORK and retain the build receipts.

| Intent | Command |
|---|---|
| Inspect upstream changes | `make update-check` |
| Rebuild committed pins for qualification | `make replay BUILD_JOBS=8 BUILD_MEMORY=12g BUILD_MEMORY_SWAP=14g` |
| Follow Fedora or NVIDIA only | `make update-kernel` or `make update-drivers` |
| Discover and integrate both | `make update` |
| Build just the fan and management RPMs | `make tegra-platform-tools-rpm SUPPORT_WORK=/absolute/new-output` |
| Test the board against prepared sources | `make check-board KERNEL_DTS_ARCHIVE=/absolute/kernel-dts.tar.xz` |

See [build inputs](building.md) for retained dependencies. Replay and
updates sign intermediate packages inside their isolated build. They
never publish to clients. A component build leaves RPMs for staging.
A local OOT change alone does not trigger upstream discovery.

## 3. Stage and verify a signed snapshot

Set CURATED to an absolute directory with the reviewed baseline binaries
and public key bundle. Include each intended package once. Set EXTRA to
a space-separated list of new binary RPM paths to sign, or leave it empty.
Exclude source RPMs, duplicate names and older competing builds. Use a
separate REPO_WORK per trust policy. The server defaults to loopback.

~~~sh
make repo-stage BASE_REPO="${CURATED:?}" REPO_EXTRA_RPMS="${EXTRA:-}"
# Copy the exact snapshot.XXXXXXXX name printed above into id.
make repo-check REPO_SNAPSHOT="${id:?}"
~~~

Only the copies of extra packages and the repository configuration RPM
are signed here. Check package signatures, the signed manifest and
repository metadata. Preserve the [snapshot digest](images.md) with
the release record. Exercise a private copy before promotion.

## 4. Deploy on an existing Fedora target

Use the target's installed `[tegra]` repository and independently
provisioned trust bundle. Copy only [deploy.mk](../integration/deploy.mk)
to the target if it has no checkout. Run as the operator with GNU Make,
Bash, sudo and DNF5. Use a reachable versioned snapshot URL. For an
unpublished snapshot use a local file URL on the target. Substitute the
actual ID and the full RPM identities from that snapshot.

~~~sh
export SNAPSHOT_URL=file:///srv/tegra/snapshot.ABC123xy/
export DEPLOY_PACKAGES='tegra-platform-tools-0.1-12.fc45.noarch tegra-platform-management-0.1-12.fc45.noarch'
make -f deploy.mk deploy-preview
# Review the full transaction and the recovery path before proceeding.
make -f deploy.mk deploy
~~~

Preview uses DNF transaction test mode. It can download packages and
prompt to import signing keys. Verify fingerprints independently. Both
commands restrict resolution to the Tegra repository. Install Fedora
prerequisites separately. The apply step asks for confirmation. It never
selects a boot entry or reboots. Preserve fallback packages and UKIs.
A same-release DTB change requires [explicit UKI staging](../source/tegra-board/README.md).

Fresh Xavier profiles include automatic NVIDIA fan control. Upgrades
respect previous systemd choices. For a previously disabled service use
`sudo systemctl enable tegra-fan.service` to enable it at the next boot.
Check `systemctl status tegra-fan.service` and verify RPM and temperatures
under load. Starting it while the maximum override is active will end
that override. Power-mode initialization remains opt-in.

### Temporary maximum fan speed

For a 15-minute benchmark on a board with automatic cooling enabled,
schedule the return **before** starting maximum speed. Run these together
on the board. Change `15min` to the required duration.

~~~sh
sudo systemd-run --unit=tegra-fan-return --on-active=15min \
  --timer-property=AccuracySec=1s --timer-property=RemainAfterElapse=no \
  /usr/bin/systemctl start tegra-fan.service &&
  sudo systemctl start tegra-fan-max.service
~~~

Check the deadline with `systemctl list-timers tegra-fan-return.timer`.
The system timer survives logout. The fixed name prevents accidentally
stacking deadlines. The services conflict, so starting automatic control
releases the maximum override first. To return early, run
`sudo systemctl start tegra-fan.service`, then cancel the pending timer
with `sudo systemctl stop tegra-fan-return.timer`. Confirm the service
is active and check RPM and temperatures. A reboot drops the transient
timer and starts the enabled automatic service.

Starting `tegra-fan-max.service` directly or using `jetson_clocks --fan`
does not schedule a return. The timer only changes fan ownership. Restore
any separate clock or power changes independently.

## 5. Compose or promote only after review

Use [KIWI](images.md#compose-from-prebuilt-rpms) for a new disk image.
Set IMAGE_REPOSITORY to the **local directory** of the verified snapshot.
Supply the correct MAC, public login key and administrative policy.

~~~sh
make image TEGRA_BOARD=agx-xavier TEGRA_PROFILE=compute BOOT_MODE=sdcard \
  IMAGE_REPOSITORY="${SNAPSHOT:?}" BOARD_MAC="${MAC:?}" \
  SSH_PUBLIC_KEY="${KEY_FILE:?}" BASIC_SUDO=none
~~~

This produces files. Flashing and [firmware](../integration/FIRMWARE.md)
are separate operations. After [qualification](testing.md) and approval,
run `make repo-promote REPO_SNAPSHOT="${id:?}"`. On a new private server
use `make repo-tools` followed by `make repo-start`. Existing servers
see the changed link without a restart. Roll back by promoting a verified
previous snapshot and separately restoring the client packages and boot
artifacts. See [release controls](../RELEASING.md).
