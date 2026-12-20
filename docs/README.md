[Home](../README.md) / Workflow

# From a patch to a release

A contributor proposes a **source selection**. A builder produces and
checks a set of **RPMs**. A tester evaluates an exact **snapshot and
deployment**. A maintainer decides which clients can receive it. One
person may do all four jobs. The records below let someone else pick up
where they left off.

## Start at the right step

See the [installer design](installation-design.md) and [offline media commands](../integration/installer/README.md).

| What you have | Where to start | What to pass on |
|---|---|---|
| An earlier Xavier installation or checkout | [Naming and upgrade guide](migration.md) | Verified new inputs, explicit board and a tested upgrade or rollback path |
| A checkout to understand | [Architecture and ownership](integration.md) | Parent ID, component versions and expected kernel release |
| A missing device or kernel API | [Tegra driver coverage](driver-coverage.md) | Provider, gaps, driver dependencies and board checks |
| A local fix | [Contributor workflow](../CONTRIBUTING.md) | Reviewed component commits, lock, matching parent and test plan |
| A possible upstream update | [Discovery and candidate builds](building.md#choose-the-build) | Frozen candidate and reviewed source and packaging diffs |
| An exact source selection | [Build and inspect](building.md#run-one-candidate) | Build receipt, logs, RPMs and original records for reused inputs |
| Approved packages | [Stage and compose](images.md) | Snapshot ID, manifest digest, deployment inputs and image checksum |
| An image or package upgrade | [Qualification](testing.md) | Results for the intended board, profile, boot path and recovery route |
| Evidence ready for review | [Release and rollback](../RELEASING.md) | [Decision record](release-record.md), immutable release references and verified client result |

## Follow one GPU fix through the process

Suppose the board boots normally but a CUDA workload stalls. A contributor
can reproduce the failure and has a small fix in `linux-nvgpu`.

1. **Develop.** Keep the failing workload and logs. Check the driver change
   with incremental Kbuild. Update the driver RPM release and the profile
   requirements. The [worked example](../CONTRIBUTING.md#example-of-a-local-gpu-fix)
   changes four gitlinks. The kernel and NVIDIA base stay pinned.
2. **Build.** Use matching retained inputs for development. For a deliberate
   full build of that parent, run `make replay` in `integration/`. Check
   the receipt's parent ID. `make update-drivers` would look for a newer
   vendor base and could do nothing at all.
3. **Stage.** Combine the new signed packages with the reviewed dependencies
   in a private snapshot. Record the manifest digest. Use that same snapshot
   for a fresh image and an upgrade from the prior release.
4. **Test.** Verify the actual loaded `nvgpu` build ID and rerun the
   failing workload on the intended board. Record the before and after
   results. A CUDA pass on AGX leaves NX untested. Repeat any broader
   qualification required by the proposed release scope.
5. **Decide.** Verify the evidence and previous recovery path. Promote the
   tested snapshot only to compatible clients. Check the feed from a client
   and record the outcome. A failed review leaves the live channel alone.

For an upstream change the start is different. Use `make update-check`
to preview available versions, then choose the appropriate update command.
It generates a candidate in separate worktrees. Review those generated
commits before continuing with the same staging and qualification steps.

## Keep the identities straight

| Identifier | What it answers |
|---|---|
| Parent commit and `HEAD:integration` | Which component commits and integration recipe were selected? |
| `state.json` → `candidate_pin` | Which parent did this run actually select or create? |
| `build-receipt.json` → `controller_commit` | Which integration code ran the build checks? |
| RPM SHA-256 and installed `SHA256HEADER` | Which file was shipped and which package header was installed? |
| Snapshot name and signed `SHA256SUMS` digest | Which complete repository was offered? |
| Image checksum and `deployment-inputs.json` | Which disk, board settings and access policy were tested? |
| Live kernel notes, module build IDs and device tree | What did the board actually run? |
| [Release record](release-record.md) | Who approved which combinations, with what evidence and rollback plan? |

Branch names and the private `aarch64` channel can move. Use full commit
IDs and hashes when handing work to another person.
