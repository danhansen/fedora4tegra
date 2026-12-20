[Home](../README.md) / Integration

# How the Tegra stack fits together

**One Git commit selects the code. A build receipt identifies the binaries.
A release record says where those binaries work.** Start with the parent
commit when reproducing a build. Start with the release record when deciding
whether a particular board can run it.

[Repository map](#repository-map) · [Kernel and drivers](#kernel-and-drivers) · [Read a selection](#read-a-selection) · [Checkout variants](#checkout-variants)

## From inputs to a running board

```mermaid
flowchart TD
    P["Parent commit and gitlinks"] --> L["Integration lock and component revisions"]
    L --> K["Fedora SRPM and Tegra layer"]
    L --> D["R36 drivers and T194 platform sources"]
    L --> U["Support specs and private vendor inputs"]
    K --> B["Kernel, devel files and prepared DTS"]
    B --> T["Board DTBs"]
    B --> M["16 coordinated modules and MC ACTMON"]
    D --> M
    T --> R["Reviewed RPM set"]
    B --> R
    M --> R
    U --> R
    R --> S["Signed repository snapshot"]
    S --> F["Fresh KIWI image"]
    S --> A["DNF upgrade on a disposable copy"]
    F --> Q["Verify boot, hardware and recovery"]
    A --> Q
```

The diagram shows dependencies. A device tree source (DTS) describes the
hardware. The board build compiles it to a device tree blob (DTB). Local
boot bundles the personalized DTB, kernel, initramfs and command line into
a unified kernel image (UKI). The board's installed UEFI is an input to
qualification. The OS pipeline never installs a capsule.

## Repository map

The superproject is the contributor entry point. [`.gitmodules`](../.gitmodules)
maps local paths to sibling repositories. Paths in code font below are
relative to a coordinated checkout. Each child has its own Git history.

This split lets a driver fork keep its upstream history, a packager issue
a new RPM without touching that fork and a maintainer select the two with
one parent commit. Git records the selection, Make and Kbuild track build
dependencies, Mock builds RPMs in clean roots, DNF resolves packages and
KIWI composes the disk. Integration supplies the Xavier-specific inputs
and checks between those tools.

| Where to look | What belongs there |
|---|---|
| Parent | Gitlinks, checkout policy, contributor and release guides, [source CI](../.github/workflows/source-selection.yml) |
| `integration/` | Reviewed source selection, Make targets, build containers, Mock configs, source exporters, artifact checks, image inputs and acceptance plans |
| `source/` | Forks with upstream ancestry and independently developed projects. Change implementation here. |
| `packaging/` | One dist-git style repository per source RPM. Change specs, package-owned files, release numbers and dependencies here. One spec can emit several binary RPMs. |
| Outside Git | Vendor archives, signing homes, caches, generated sources, build results, deployment inputs, images, logs and private qualification records |

### Names and hardware scope

Use `tegra` for shared build infrastructure, packages and tools. Sibling
repository names come from `.gitmodules`. A packaging repository uses the
`fedora4tegra-rpms-` prefix on the host and lives under `packaging/` in a checkout.
For example, `fedora4tegra-rpms-profiles.git` supplies `tegra-profiles.spec`.
The spec emits `tegra-xavier-*` entry packages so each workload always
selects a matching hardware family.

Use the product order in `TEGRA_BOARD` (`agx-xavier` or `xavier-nx`).
`MODULE_VARIANT` identifies the supported module and carrier combination.
`TEGRA_PROFILE` chooses software and `BOOT_MODE` chooses the boot path.
Keep upstream names, compatible strings, capsule GUIDs and board IDs intact.
Adding a board requires a reviewed mapping, package set and qualification
record. A name alone never enables another device. See the
[migration guide](migration.md) for earlier names and compatibility limits.

### Component ownership

Names in the middle column are under `source/`. Packaging names are under
`packaging/` unless a different location is shown.

| Area | Source or input | Packaging and consumer |
|---|---|---|
| Fedora Linux | Signed source RPM | `kernel-tegra` |
| External modules | `linux-nv-oot.git`, `linux-nvgpu.git`, `nvethernetrm.git`, `tegra-platform` | `tegra-kmod`, plus the separate `tegra-actmon` build from selected OOT files |
| Board and boot | `tegra-board` and the prepared kernel DTS subset | `tegra-board`, kernel-install, dracut and UKI tooling |
| Power and cooling | `tegra-platform-tools`, vendor power lock | `tegra-platform-tools` and `tegra-platform-vendor`. Management services are opt-in. |
| Device firmware and compute | `tegra-userspace-repack` and four vendor locks | `tegra-firmware`, `tegra-l4t-compute`, `tegra-cuda-toolkit` and the vendor power package |
| Test workloads | `tegra-cuda-tests`, `tegra-platform-tests` | Matching test RPMs, `tegra-llama-reference` and `smollm2-360m-instruct-f16` for the lab |
| Optional tools | Spec-owned inputs and reviewed third-party sources | `tegrastats`, `jetson-stats`, `python-smbus2` and `tegra-cdi` |
| Installation and images | `fedora-kiwi-descriptions` and `integration/prepare_image_inputs.py` | `tegra-profiles` builds all four profiles. `integration/repository/` owns the site-specific `tegra-repos` RPM. |
| Boot firmware | `tegra-uefi` | Independent UEFI, payload and capsule workflow under `integration/firmware/` |

Three distinctions matter when debugging a board.

- **Device firmware and UEFI have different owners.** The device firmware
  RPM installs files Linux loads for hardware such as GV11B and XUSB. UEFI
  changes boot firmware. It requires independent layout, trust and recovery
  checks. An NX image choice does not establish capsule eligibility.
- **An installed module and a loaded module can differ.** A driver may have
  come from the initramfs before the root filesystem was mounted. Check the
  live build ID as well as the installed RPM and `modinfo` path.
- **The packaged DTB and the live tree can differ.** Boot preparation adds
  board identity, and firmware can modify the flattened device tree again.
  Preserve each relevant representation when investigating clocks, memory,
  network or cooling.

## Kernel and drivers

### The kernel has two useful views

For development, the optional Git fork shows the upstream Linux, Fedora and
Xavier changes separately. For packaging, the exact signed Fedora **source
RPM** (SRPM) supplies the Linux archive, distribution patch, spec and other
Fedora inputs. `packaging/kernel-tegra/tegra-layer.toml` lists the local
mails, configuration, build ID and narrow spec adaptation.

For example, in the 7.3.8 selection, `v7.3.8` is the Linux reference,
`kernel-7.3.8-0` is the Fedora source reference and `tegra/r36-7.3.8` adds
the local work. The corresponding package starts from
`kernel-7.3.8-300.fc45.src.rpm`. The local build ID `.8.tegra.va39` gives
`7.3.8-300.8.tegra.va39.fc45.aarch64`. These labels answer different
questions. The Fedora Git tag alone does not select a signed SRPM.

Compare patch contents with the prepared Fedora source at each refresh.
Fedora can supply files separately, including `Makefile.rhelver`. Never
apply the Fedora distribution patch twice. The inherited dist-git spec
and a developer's full Linux worktree are outside the release input path.
See `packaging/kernel-tegra/README.tegra.md` for the exact export format.

### The driver history is the source

The driver exporter archives each NVIDIA base and emits ordered Git mails
for the linear range from base to selected tip. It also archives the
Xavier platform project and the unmodified Ethernet resource manager.
The spec places the latter under `nvethernet/`. The `tegra-kmod` SRPM
builds 18 modules together, including [DLA and PVA](driver-coverage.md#xavier-dla-and-pva)
and the [on-demand Tegra peer-memory provider](driver-coverage.md#tegra-peer-memory).
The separate MC activity monitor, `tegra-cactmon`,
uses the files listed in `integration/actmon.sources` and its own spec.

A prebuilt **kmod** targets one kernel release. An **akmod** carries source
for a later local rebuild. Initial boot uses the prebuilt kmods, including
the separate monitor. A matching kernel-devel package is needed to rebuild
them. Kernel release, architecture, module provider, symbol compatibility
and the actual loaded bytes are all relevant.

Two dependencies are easy to miss when rebasing.

- `source/tegra-platform/tegra194-cpufreq.c` can supply the active CPUFreq
  driver even if Fedora also has an implementation. Kernel builds compare
  the prepared Fedora donor with `source/tegra-platform/fedora.sha256`.
  Inspect a changed donor for fixes the external provider also needs.
- The board RPM builds against a DTS and header subset from the selected
  RPM-prepared kernel. Its `kernel-dts.tar.xz` and reference DTB digests
  bind it to those inputs. A checkout of a similarly named kernel branch
  cannot substitute for that archive.

## Read a selection

A **gitlink** is the commit ID the parent records for a submodule. The
parent pins `integration`. That commit contains `source-git.lock.json`,
which supplies the details a gitlink cannot express. The remaining parent
links materialize the reviewed component choices. Review them together.

```sh
git rev-parse HEAD
git ls-tree HEAD -- integration source/linux-nvgpu.git packaging/tegra-kmod
recipe=$(git rev-parse HEAD:integration)
git -C integration show "$recipe:source-git.lock.json"
make -C integration check-pins
```

| Lock entry | Meaning |
|---|---|
| `kernel.fedora` | Exact source RPM name, version, release, URL, digest and approved signing key |
| `development.kernel` | Optional source history with a Fedora base and a development tip |
| `repositories` | NVIDIA OOT and GPU paths, upstream URLs, base commits, `build_branch` selectors and full tips in `branches` |
| `dependencies` | Exact unmodified Ethernet RM revision |
| `projects` | Source commits for the board, platform, tools, tests, repacker, image description and firmware |
| `packaging` | One commit per packaging repository, including the profile spec |

The separate `integration/vendor-{firmware,power,compute,cuda}.lock.json`
files describe the required DEBs. The integration commit pins these files.
`integration/updates.toml` defines where to **discover** newer versions.
The lock defines what to **build**. Neither includes the operator's signing
home, user keys or machine addresses.

`check-pins` compares the committed parent links with the checked-out
integration commit and its committed lock. It checks the declared profile
kernel release and both vendor patch ranges. It deliberately skips the
optional kernel history. It does not certify every working tree, binary or
board. Check `git status` and `git submodule status` as separate steps.

Read package versions from the **selected** specs even if a component
worktree has moved since the parent commit. Run this from the parent.

```sh
for name in tegra-kmod tegra-board tegra-l4t-compute tegra-cuda-toolkit
do
    pin=$(git rev-parse "HEAD:packaging/$name")
    git -C "packaging/$name" show "$pin:$name.spec" | grep -E '^(Name|Version|Release):'
done
```

These are recipe declarations. Query the built RPM headers for expanded
release and architecture values. Use the guest inventory for installed
versions.

## Checkout variants

**Fresh clone.** Follow the [quick start](../README.md#inspect-a-source-selection).
The `.git` suffix in some directory names is historical. In a fresh clone
these are ordinary submodule worktrees, usually detached. A blank status
prefix means the expected commit, `-` means uninitialized, `+` means a
different checkout and `U` means a conflict. Preserve local work before
changing any checkout. Avoid `git submodule update --remote` for a pinned build.

**Local mirrors.** Set `LOCAL_PARENT` to the absolute path of the bare
`fedora4tegra.git` repository. Keep the sibling repositories beside it
under the names specified in `.gitmodules`. For trusted local sources,
scope file transport permission to the clone command.

```sh
git -c protocol.file.allow=always clone --recurse-submodules \
  --branch "${RELEASE_REF:?}" "${LOCAL_PARENT:?}" fedora4tegra-local
```

If location overrides are necessary, clone the parent without recursion,
set `submodule.<name>.url` in its local Git config, then initialize the
reviewed components. Fetch enough history for both driver bases. A shallow
tip can contain all the files but lack the history needed to export them.

**Existing mixed workspace.** Some early checkouts contain bare forks and
linked worktrees alongside independent repositories. A recursive update
there can disturb active development. Inspect `git ls-tree -r HEAD` and
`git -C PATH worktree list`. Use a fresh clone for coordination and builds.

## Find the implementation

| Question | Start in `integration/` |
|---|---|
| Which refs can change and what gets frozen? | `updates.toml`, `update_candidates.py`, `run-update.sh` |
| How are inputs staged? | `rpm_inputs.py`, `kernel_layer.py`, `prepare_*_sources.py` |
| Which packages are built or reused? | `update-build.mk`, `support-rpms.mk`, `actmon.mk`, `optional-rpms.mk` |
| What justifies build acceptance? | `update_receipt.py`, `mock/` and `containers/` |
| What reaches clients and images? | `image-build.mk`, `repository/`, `prepare_image_inputs.py` and `verify_image.py` |
| What runs on a board? | `plans/hardware.fmf` and `tests/hardware/*.fmf` |

For a new component change, continue to [Contributing](../CONTRIBUTING.md).
For an existing selection, go to [Building candidates](building.md).
