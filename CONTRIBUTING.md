[Home](README.md) / Contributing

# Integrating a change

Start with the smallest component that owns the behavior. Commit and review
it there, update the affected packages, record the exact commits in
`integration` and finally commit the matching gitlinks here. That last commit
is the source selection another person can build.

[Choose a path](#choose-a-path) · [Driver example](#example-of-a-local-gpu-fix) · [Rebases](#review-an-upstream-refresh) · [Review checklist](#send-for-review)

## Choose a path

| Change | Work to do | What can usually be reused |
|---|---|---|
| Local fix to OOT, GPU or `tegra-platform` | Follow the example below. Rebuild the coordinated module package for distribution. | Unchanged kernel, board, userspace and independently verified monitor |
| New NVIDIA R36 or stable Fedora revision | [Discover and build an isolated update](docs/building.md#choose-the-build) and review the resulting changes | Inputs unaffected by the new source or kernel ABI |
| Local kernel change | Update the [kernel layer](#kernel-and-board-changes) and the kernel requirement in the profile spec | Unchanged driver and monitor **source** RPMs when compatible. Rebuild their kmods for the new kernel. |
| Board policy or DTS | Update `source/tegra-board` and its RPM. Recheck the DTBs and boot artifacts. | Unchanged kernel, matching prepared DTS archive and drivers |
| Support package or vendor payload | Change the project, spec or vendor lock. Rebuild the [affected support RPMs](docs/building.md#prepare-the-baseline). | Unchanged RPMs with their original receipts |
| KIWI description, provisioning or package selection | Update the image description or deployment inputs. Verify the resulting image or seed. | Unchanged packages and an unaffected base image |
| Acceptance plan or documentation | Review the changed plan, commands and links. Rebuild a test RPM only if its packaged inputs changed. | Existing binaries and images |
| UEFI | Follow `source/tegra-uefi/XAVIER.md` and `integration/FIRMWARE.md` separately | OS packages whose inputs are unchanged |

Compare actual source, recipe, toolchain, configuration and dependency inputs
before reusing an artifact. Keep the producer's revision and hashes. A newer
parent commit does not give an existing binary a new origin.

## Example of a local GPU fix

Suppose a fix in `linux-nvgpu` must reach every profile. The Fedora kernel,
NVIDIA base and board stay the same. This example uses a clean
[coordinated clone](README.md#inspect-a-source-selection). Run commands from
the parent. Pick an unused topic name.

### 1. Branch where the changes belong

```sh
make -C integration check-pins
topic=review/tegra-gpu-fix
git switch -c "$topic"
git -C source/linux-nvgpu.git switch -c "$topic"
git -C packaging/tegra-kmod switch -c "$topic"
git -C packaging/tegra-profiles switch -c "$topic"
git -C integration switch -c "$topic"
```

Edit the driver, exercise the affected Kbuild target and reproduce the
failure and fix where practical. In a writable development copy of the
prepared `tegra-kmod` tree, `make nvgpu KERNEL="$kernel_build"` uses the
matched kernel build directory and first builds the providers and headless
DRM symbols. Ensure that copy contains the edit. `Makefile.tegra` becomes
the top-level Makefile during RPM preparation. The standalone GPU checkout
lacks that layout.

Stage the intended hunks, including new files by name. Keep unrelated
cleanup separate.

```sh
git -C source/linux-nvgpu.git add -p
git -C source/linux-nvgpu.git diff --cached --check
git -C source/linux-nvgpu.git commit
git -C source/linux-nvgpu.git show --stat HEAD
```

Explain what failed, how the fix works, which boards use the path, what
you checked and any donor revision. For a shared implementation, explain
where Xavier needs different data or behavior. Keep project instructions
and generated packaging files out of vendor commit ranges.

### 2. Give changed packages a distinct identity

Edit `packaging/tegra-kmod/tegra-kmod.spec`. Advance `Release` and add a
changelog entry. For example, a successor to `36.5-3.13` could use
`3.14%{?dist}` if still available. Check the highest version already shipped.

In `packaging/tegra-profiles/tegra-profiles.spec` raise the three
minimum requirements together to the new version-release, here `36.5-3.14`.

- `kmod-tegra-%{candidate_kernel}` covers prebuilt modules at boot.
- `tegra-kmod-common` covers the matching shared files.
- `akmod-tegra` covers local rebuilds in the lab profile.

Leave `%global candidate_kernel` unchanged. Bump the profile spec's own
`Release` and changelog. One spec builds all four entry packages.

```sh
git -C packaging/tegra-kmod diff -- tegra-kmod.spec
git -C packaging/tegra-kmod commit -m "Build the Xavier GPU fix" -- tegra-kmod.spec
git -C packaging/tegra-profiles diff -- tegra-profiles.spec
git -C packaging/tegra-profiles commit -m "Require the fixed Tegra modules" -- tegra-profiles.spec
for path in source/linux-nvgpu.git packaging/tegra-kmod packaging/tegra-profiles
do
    printf '%s  ' "$path"
    git -C "$path" rev-parse HEAD
done
```

### 3. Pin the reviewed commits

Edit `integration/source-git.lock.json` using the full IDs printed above.

| Field | Value in this example |
|---|---|
| `repositories.nvgpu.build_branch` | `review/tegra-gpu-fix` |
| `repositories.nvgpu.branches["review/tegra-gpu-fix"]` | New GPU commit |
| `packaging.tegra-kmod.commit` | New module packaging commit |
| `packaging.tegra-profiles.commit` | New profile packaging commit |

Keep `repositories.nvgpu.base` and `upstream` intact. Moving the base to
your fix would exclude it from the exported mail series. The selected
branch must resolve to the pinned commit in an attached development
checkout. An exact detached checkout is sufficient for a build. If review
moves the change onto a maintenance branch, select that final branch and
commit before freezing the candidate. A squash changes the commit ID.

For other projects update the corresponding `projects` commit and any
changed branch metadata. Keep `dependencies.nvethernetrm` an unmodified
upstream commit. Record vendor payload changes in the relevant
`integration/vendor-*.lock.json` with their origin, size and digest.

```sh
git -C integration add -- source-git.lock.json
git -C integration diff --cached
git -C integration commit -m "Select the GPU fix and matching package revisions"
git add -- integration source/linux-nvgpu.git packaging/tegra-kmod packaging/tegra-profiles
git diff --cached --submodule=log
git commit -m "Coordinate the Xavier GPU fix across all profiles"
git submodule status
git status --short
make -C integration check-pins
make -C integration check-staging
```

Expect four changed gitlinks in this example. `git add` in the parent
records child commits only. The checks read committed selections, so saving
a file or staging a link alone is insufficient.

**Legacy bare forks only.** Check `git -C PATH rev-parse --is-bare-repository`
and `git -C PATH worktree list` first. For a bare path use
`git update-index --cacheinfo "160000,$sha,$path"` in place of `git add`
for that path, after verifying the reviewed commit in the fork and lock.
Use ordinary `git add` for a submodule worktree.

### 4. Inspect what the package will consume

When reviewing the exported series, use a new disk-backed directory.
Reuse the export for the same inputs.

```sh
scratch=$(mktemp -d /var/tmp/tegra-build.XXXXXXXX)
python3 integration/prepare_rpm_sources.py --output "$scratch/drivers"
grep '^Patch' "$scratch/drivers/generated.inc"
```

Compare `rpm-sources.json`, the last GPU mail and its predecessor with the
reviewed series. The exporter reads committed blobs, archives the bases
and generates the patches. Correct an error in its owning source commit.

For this fix, use incremental GPU builds during development. At package
time build the complete coordinated module RPM and verify the changed
profiles. Test the actual failure and the loaded GPU module on a disposable
root. For deliberate end-to-end qualification of this exact parent use
[replay](docs/building.md#choose-the-build). `update-drivers` can report
`unchanged` even with your new local commit.

## Kernel and board changes

1. Start with the Fedora reference corresponding to the signed SRPM. Compare
   the prepared source with the Git reference. Keep the optional development
   tip and its parent link aligned if you change that history.
2. Export each local source commit in dependency order with
   `git format-patch --stdout --no-signature --no-stat --full-index --binary -1 "$fix"`
   in the kernel fork. Save each mail under `packaging/kernel-tegra/` and
   list it in `tegra-layer.toml`. Configuration belongs in `kernel-local`
   and spec adaptations in `tegra-packaging.patch`.
3. For a changed local build of the same Fedora release choose a fresh
   `buildid`. Match `%global candidate_kernel` exactly, including architecture.
   Review the kernel, devel, module, board and profile dependencies together.
   Recheck the CPUFreq donor against `source/tegra-platform/fedora.sha256`.
4. Build the DTBs using the prepared `kernel-dts.tar.xz`. If references
   differ, compare decompiled trees and effective board behavior before
   updating `source/tegra-board/reference-dtbs.json`. Check which
   existing boot entries would still embed the previous tree.

## Review an upstream refresh

The operating baseline is NVIDIA R36 with selected fixes from later vendor
or upstream work. Check the shared path and the Xavier hardware assumptions
before adopting a newer fix. Record which part applies and why.

- For an unchanged donor fix, preserve authorship and use `git cherry-pick -x`.
  Describe the omitted parts of a partial backport. Keep hardware changes,
  compatibility work, performance fixes and policy separately reviewable.
- Compare both complete driver series with
  `git range-diff "$old_base..$old_tip" "$new_base..$new_tip"` in each
  affected fork. Investigate every dropped, split, reordered or empty patch.
  Record the replacement for a retired fix and repeat the relevant regression
  or measurement. A clean rebase only establishes that the text applied.
- Compare the selected OOT blobs in `integration/actmon.sources` and the
  `tegra-actmon` recipe independently. Changes there require a reviewed new
  monitor build and baseline. Check the Ethernet RM commit separately.
- Inspect the generated candidate's actual spec diffs, including board and
  monitor dependency floors, and the exported series. If review requires an
  edit, pin the correction and reassess the affected builds and tests.

## Send for review

Use the [review template](.github/pull_request_template.md). Include the
parent ID, child reviews, artifacts changed or reused, tests selected, gaps
and rollback impact. Make child revisions available first, integration next,
parent last. A gitlink alone transfers no objects.

Continue to [Building candidates](docs/building.md) or go directly to
[Testing](docs/testing.md) for a change with no package impact.
