[Home](README.md) / [Build](docs/building.md) / [Stage](docs/images.md) / [Test](docs/testing.md) / Release

# Promoting a fedora4tegra release

**Promote the artifacts that passed review.** Identify the parent commit,
signed snapshot digest and image checksum together. Limit the release to
the boards, boot paths and profiles supported by the evidence. A change to
the packages, keys, image or deployment policy needs a new assessment.

The implemented distribution path is a private signed repository.
A maintainer reviews the evidence and selects a snapshot explicitly.
[Public publication](#preparing-a-public-release) is a separate future step.

[Decide](#review-the-evidence) · [Preserve the source](#preserve-the-source) · [Promote](#switch-the-private-channel) · [Roll back](#roll-back) · [Record template](docs/release-record.md)

## What each milestone means

| Milestone | Evidence | Who advances it |
|---|---|---|
| Proposed | Parent gitlinks plus the integration lock. `check-pins` and relevant source checks pass. | Component and integration reviewers |
| Build-tested | `state.json` and matching `build-receipt.json`, verified RPMs and isolated lab installation | Update or replay command advances its **local** Git ref |
| Staged | A complete signed `snapshot.XXXXXXXX` outside the served tree, verified with `repo-check` | Operator selects packages and runs `repo-stage` |
| Qualified for a particular use | Install, upgrade, image, hardware and recovery evidence for a specific combination | Maintainer reviews the [release record](docs/release-record.md) |
| Live on the private feed | The `aarch64` link resolves to the reviewed snapshot. A client sees the expected metadata. | Authorized operator runs `repo-promote` and verifies the result |

These are the milestones for a kernel or driver candidate. For a
[support-only build](docs/building.md#prepare-the-baseline), retain the
individual build record alongside the previous receipts for the unchanged
packages. Record the actual source parent and dependencies for each.

A Git ref, a signature and a test result answer different questions. There
is no automatic promotion from `updates/build-tested` or
`updates/replay-build-tested`. In particular, `repo-promote` verifies
repository integrity. It cannot tell whether a reviewer approved a board.

## Review the evidence

Copy the [release record](docs/release-record.md) into the private evidence
store when selecting a candidate. Attach durable paths or digests instead
of copying sensitive logs into Git. For each proposed release, verify the
following.

1. **Source and change review.** Identify the frozen parent, integration
   commit, active controller and applicable changes since the previous
   release. Inspect generated rebases, source manifests and RPM dependency
   changes. Resolve any history or package identity ambiguity.
2. **Complete package set.** Match the [build receipt](docs/building.md#review-the-result)
   to the exact binary inventory. Include the original producers for
   reused packages, the monitor, device firmware and private dependencies.
   Record new and old signer identities and any key transition.
3. **Repository and installations.** Verify the [staged snapshot](docs/images.md#stage-a-private-snapshot)
   independently. Exercise fresh installation, upgrade from the previous
   supported release, missing or stale inputs and rollback. Confirm that
   the intended boot package set survives a newer Fedora kernel.
4. **Image and board.** Complete inspection and export before moving the
   directory. Match the disk, provisioning, live boot chain and hardware
   evidence. Check cooling, recovery and the advertised workloads. Use the
   [test guide](docs/testing.md) to distinguish new results from retained
   evidence and list untested configurations explicitly.
5. **Decision.** Name the reviewer, decision, scope, known limitations and
   rollback owner. Hold affected combinations with unexplained failures,
   missing artifacts or unverified recovery. An AGX result cannot qualify
   either NX variant. A lab result cannot qualify a smaller image by itself.

The private channel serves **one package selection** to its clients.
If a change is safe only for a subset of them, keep it staged or use a
separate, explicitly restricted test feed. A sentence in release notes
cannot keep an incompatible client from upgrading.

## Preserve the source

Use the actual candidate directory printed by the builder. With `RUN` set
to that directory, review the parent and child identities. For individual
package builds, set `candidate` to the coordinated checkout matching
`parent.commit` instead of using the first line below.

```sh
candidate="${RUN:?}/repos"
git -C "$candidate" rev-parse HEAD
git -C "$candidate" ls-tree -r HEAD | grep '^160000 '
git -C "$candidate" submodule status
make -C "$candidate/integration" check-pins
```

Compare the changes with the last released parent. Set `PREVIOUS_PARENT`
to its full ID for an upgrade.

```sh
git -C "$candidate" diff --submodule=log "${PREVIOUS_PARENT:?}" HEAD
```

- Preserve generated commits in **each owning repository**. Updates can
  create detached commits in packaging and integration worktrees. Check
  `git -C PATH branch --contains COMMIT` and `git -C PATH tag --contains COMMIT`.
  Give otherwise unreferenced revisions durable names before removing a
  worktree. Preserve both vendor bases and the full exportable histories.
- Keep a protected copy of the parent, children, original source inputs,
  approved artifacts, public trust material and previous release. Verify
  recovery in a separate directory. Worktree paths and reflogs are poor
  substitutes for a restorable backup.
- For publication, make approved source and packaging refs reachable
  first, then integration, then the parent. Verify a fresh recursive clone
  with the intended audience's access. Confirm the branch or tag resolves
  to the exact parent in the record. The optional kernel history can be
  checked separately.
- Preserve the tested commit when integrating it into the maintenance
  branch. If histories diverge, reconcile explicitly and re-evaluate the
  resulting selection. A merge or squash can create a different parent.
  Record any unchanged artifact reuse against its original producer.

Use a protected, signed, annotated release tag on the approved parent when
publishing a source release. Include the immutable artifact references and
release notes. Keep approvals and signatures beside the record to avoid
changing the candidate merely to insert its own commit ID. Never move an
issued release tag to a replacement build.

## Switch the private channel

Run these steps from the reviewed **`integration/`** checkout on the
repository host. Use the same `REPO_WORK`, `REPO_TRUST_DIR` and
`SIGNING_FINGERPRINT` used for verification. A checker or promoter needs
the trusted **public** bundle. Keep the signing home off that host when
possible.

### 1. Confirm exactly what will move

Set the shell variables `REPO_WORK`, `id` and `MANIFEST_SHA256` from the
approved record. `id` is the snapshot name alone. The digest is for the
file named `SHA256SUMS`. Inspect and record the prior link for rollback.

```sh
channel="${REPO_WORK:?}/www/tegra/f45"
if test -L "$channel/aarch64"; then
    readlink "$channel/aarch64"
fi
make repo-check REPO_WORK="$REPO_WORK" REPO_SNAPSHOT="${id:?}"
printf '%s  %s\n' "${MANIFEST_SHA256:?}" "$REPO_WORK/$id/SHA256SUMS" | sha256sum --check -
```

Stop on any mismatch. Finish any in-progress compose, inspection or export.
Do not regenerate metadata, re-sign RPMs or rebuild the disk between
testing and promotion. `repo-publish` combines staging and immediate
promotion for private lab use and skips the review interval.

### 2. Promote after approval

```sh
make repo-promote REPO_WORK="${REPO_WORK:?}" REPO_SNAPSHOT="${id:?}"
```

The target takes `publish.lock`, verifies the snapshot again, moves the
directory into `$REPO_WORK/www/tegra/f45/$id` and atomically replaces the
`aarch64` symlink. Previously promoted directories remain available.
Keep the staging area and served tree on the same filesystem.

### 3. Confirm the new channel

```sh
readlink "$channel/aarch64"
test "$(readlink "$channel/aarch64")" = "$id"
make repo-check REPO_WORK="$REPO_WORK" REPO_SNAPSHOT="$id"
printf '%s  %s\n' "$MANIFEST_SHA256" "$channel/$id/SHA256SUMS" | sha256sum --check -
```

If the private server is already active, leave it running. For an approved
first start, verify the bind address, allowed subnet and URL, build with
`make repo-tools` and start with `make repo-start`. The detached nginx
container serves the repository tree read-only. It installs no boot-time
service and starts no network boot services.

On a disposable client, refresh metadata with the `tegra` repo required.
Compare the fetched `repomd.xml` digest to the release record and preview
the transaction using the channel URL. Check the expected versions,
signatures and dependencies. Test a client with cached older metadata too.
The symlink switch is atomic, but a client can issue requests both before
and after it. Retain previous paths through the cache and recovery window.

Record the observed target, client result and time. For a later image check
use the promoted immutable directory as `IMAGE_REPOSITORY`. Select and
archive the next approved build baseline separately.

## Roll back

| Problem | Response |
|---|---|
| Candidate failed before promotion | Keep the previous channel. Preserve the failing run and stage a corrected selection under a new ID. |
| Feed points to the wrong snapshot or clients fail | Stop rollout. Verify and reselect the recorded previous snapshot. Check the server and a client again. |
| Client already upgraded | Boot its preserved working entry or restore the known-good root and matching boot artifacts. Reconcile packages from the known-good snapshot and verify the resulting system. |
| Firmware issue | Use the separately approved firmware recovery procedure. Preserve the known working firmware slot. OS repository operations do not modify UEFI. |

For a **feed** rollback, validate the previous snapshot's trust epoch,
recorded digest and compatibility with existing clients first. Set
`previous` and `PREVIOUS_MANIFEST_SHA256` from the previous record. Use the
appropriate `REPO_TRUST_DIR` and `SIGNING_FINGERPRINT` for that snapshot.

```sh
channel="${REPO_WORK:?}/www/tegra/f45"
make repo-check REPO_WORK="${REPO_WORK:?}" REPO_SNAPSHOT="${previous:?}"
printf '%s  %s\n' "${PREVIOUS_MANIFEST_SHA256:?}" "$channel/$previous/SHA256SUMS" | sha256sum --check -
```

Only after verification and rollback approval, switch and check the link.

```sh
make repo-promote REPO_WORK="${REPO_WORK:?}" REPO_SNAPSHOT="${previous:?}"
test "$(readlink "$channel/aarch64")" = "$previous"
```

An older feed does not automatically downgrade installed clients. Record
affected machines, status, recovery evidence and the reason for withdrawal.
Preserve both release records.

## Preparing a public release

The private staging and nginx targets cover lab operation. Before advertising
downloads or a stable feed, complete these additional steps.

- Review source history for private material. Verify an unauthenticated
  recursive clone from the approved sibling repositories and run the
  [source workflow](.github/workflows/source-selection.yml). Isolate
  trusted builds and publication credentials from pull requests.
- Review each binary, source RPM, model and image for origin, license,
  notices, corresponding source and permitted distribution. Publish only
  explicitly cleared artifacts. Provide local composition with separately
  acquired inputs where appropriate. Keep the private feed restricted.
- Serve cleared content over HTTPS at immutable versioned paths. Publish a
  release RPM with the real URL and verified public keys. Keep testing
  and stable channels separate. Preserve package URLs and signed metadata
  through cache expiry and rollback. Rehearse key rotation and withdrawal.
- Publish signed checksums, package and source inventories, installation
  and recovery instructions, board evidence, known issues and a support
  window. Generic media must be free of device-specific MACs, login keys,
  private seeds, host keys and initialized machine state.

The first documented delivery method is a personalized KIWI compose from
prebuilt packages. Converting a stock Fedora disk needs its own partition,
boot and recovery checks. New board families and any firmware feed require
separate qualification.
