# fedora4tegra

`fedora4tegra` builds headless Fedora systems for **Jetson AGX Xavier**
and **Jetson Xavier NX**. It pairs Fedora's aarch64 kernel with selected
NVIDIA Tegra drivers for CUDA compute, Ethernet, media engines and board
management. The aim is to install a matched set of RPMs, boot with
prebuilt drivers and keep the system current through DNF.

[Operator commands](docs/pipeline.md) · [Workflow](docs/README.md) · [Architecture](docs/integration.md) · [Contribute](CONTRIBUTING.md) · [Build](docs/building.md) · [Images](docs/images.md) · [Test](docs/testing.md) · [Release](RELEASING.md)

> **Developer preview**
>
> This is an independent port for Tegra194. The current distribution path
> uses a private signed RPM repository and a personalized KIWI image. There
> is no public installer or stable update channel yet. A source branch alone
> makes no promise about boot, cooling or firmware compatibility.

## What you can build

The Fedora 45 port uses the Fedora kernel source RPM with a small packaging
layer, 64 KiB base pages and 48-bit virtual addresses. NVIDIA's R36 driver sources
supply the GPU, Host1x, media and Ethernet paths. Xavier-specific platform
code, device trees and selected earlier vendor components supply the parts
Tegra194 still needs. For example, the 7.3.8 selection pairs Tegra 36.5
drivers with L4T 36.5.2 compute libraries and the CUDA 12.6.68 toolkit.
The [integration guide](docs/integration.md#read-a-selection) shows how to
check the versions on your branch.

The default kernel targets sustained inference on Xavier. Larger CPU pages
let each CPU TLB entry cover 16 times as much memory as a 4 KiB page.
GPU mappings and application throughput depend on the workload.

The standard [driver package](docs/driver-coverage.md) includes DLA and PVA.
On AGX Xavier, both DLA engines can share [4 MiB of CVSRAM](docs/agx-cvsram.md).
All profiles enable automatic fan control. Tegra peer memory requires a
separate 4 KiB kernel and matching modules.

Choose one image profile. The `tegra-profiles` source RPM builds the four
Xavier entry packages below. Each row includes the previous row.

| `TEGRA_PROFILE` | Entry package | What it adds |
|---|---|---|
| `boot` | `tegra-xavier-boot` | Matched kernel, board support, prebuilt modules, device firmware and automatic cooling |
| `compute` | `tegra-xavier-compute` | L4T runtime libraries for CUDA applications |
| `devel` | `tegra-xavier-devel` | CUDA development toolkit with cuDLA |
| `lab` | `tegra-xavier-lab` | Kernel development files, akmods, tests and reference inference workload |

For a headless application, start with `compute`. The builder defaults to
`lab` for qualification. Even `boot` needs separately acquired device firmware.
Installing the profile alone does not create a bootable board or update UEFI.

### Board and boot choices

| Target | `TEGRA_BOARD` | `MODULE_VARIANT` | Image paths in the composer |
|---|---|---|---|
| Xavier NX on P3509, P3668-0000 | `xavier-nx` | `0000` | Local disk or PXE |
| Xavier NX on P3509, P3668-0001 | `xavier-nx` | `0001` | Local disk or PXE |
| AGX Xavier developer kit, P2972-0000 | `agx-xavier` | `p2972-0000` | Local disk only, with separate layout review |

These are **build choices**. Check evidence for the exact module, carrier,
firmware and boot medium before use. The local disk target is called `sdcard`
and produces a raw image. It never writes a device. AGX eMMC has its own
partition constraints. Orin, original Nano and desktop display support are
outside this selection. The VA-API driver has a separate release lifecycle.

## Start here

| I want to… | Start with |
|---|---|
| Migrate an earlier Xavier checkout, build or package feed | [Tegra naming and upgrade guide](docs/migration.md) |
| See the whole process in one place | [From a patch to a release](docs/README.md) |
| Understand how this differs from stock Fedora and Jetson Linux | [Source ownership and the build graph](docs/integration.md) |
| Find which NVIDIA drivers we build and what remains | [Driver coverage and peer memory](docs/driver-coverage.md) |
| Fix a driver, board file or RPM | [Worked change and review procedure](CONTRIBUTING.md) |
| Reproduce a selection or pick up new Fedora or NVIDIA changes | [Candidate build guide](docs/building.md) |
| Compose an image using prebuilt RPMs | [Signed snapshots and KIWI](docs/images.md) |
| Check a specific fix or qualify a board | [Test selection and evidence](docs/testing.md) |
| Decide whether to ship or roll back | [Release procedure](RELEASING.md) and [release record](docs/release-record.md) |

### Inspect a source selection

This repository is a Git superproject. A parent commit pins the integration
recipe, source forks and packaging repositories.

```sh
git clone --recurse-submodules https://github.com/danhansen/fedora4tegra.git
cd fedora4tegra
git rev-parse HEAD
git submodule status
git status --short
make -C integration check-pins
make -C integration help
```

The first Make check prints the expected kernel release, for example
`7.3.8-300.9.tegra.64k.va48.fc45.aarch64`. Resolve any missing or mismatched component before building. See [checkout variants](docs/integration.md#checkout-variants)
for local mirrors and existing development workspaces.

For these checks use a Linux host with Git, GNU Make and Python 3.11 or
newer. Candidate builds also need Git 2.48+, rootless Podman, disk space,
signed inputs and a suitable build host. The [build guide](docs/building.md)
lists the requirements for each path.

## Project boundaries

Preserve a working OS fallback and a separate firmware recovery path.
Firmware distribution has its own trust checks and approval. Use a release record to decide what is qualified today.

The superproject metadata is licensed under [GPL-2.0-only](COPYING).
Components retain their own licenses. Vendor software, model data and
derived packages need separate redistribution review.
