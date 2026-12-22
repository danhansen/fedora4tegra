[Home](../README.md) / [Integration](integration.md) / Driver coverage

# What the Xavier driver package contains

The standard 36.5-3.14 package includes **DLA** for inference,
**PVA** for vision and the Tegra peer-memory interface. Both DLA engines passed the
[AGX CVSRAM test](agx-cvsram.md). PVA needs separate qualification. The [accelerator checks](../integration/tests/accelerators/README.md)
separate firmware communication from actual workload execution.
A working CUDA application cannot establish that either engine ran.

## Which number answers which question?

| Evidence | Count | Meaning |
|---|---:|---|
| NVIDIA 36.5.2 T234 `nvidia-l4t-kernel-oot-modules` | 103 | Distinct loadable module names in the Orin distribution |
| Xavier build 36.5-3.10 | 15 | 11 matching names plus four local platform modules |
| Xavier build 36.5-3.11 | 16 | The above plus the Tegra peer-memory provider |
| Xavier builds 36.5-3.12 and 3.13 | 18 | Adds DLA and PVA. 3.13 supports the VPI 2 task layout. Four of the 18 are local platform modules |
| Xavier build 36.5-3.14 | 18 | [AGX CVSRAM](agx-cvsram.md) adds the CVNAS supplier inside NvMap |
| NVIDIA names outside the 3.13 package | **89** | 103 minus 14. The inventory below lists each once |
| Same name in our 7.3.8 kernel | 15 of 89 | 14 loadable modules and one built-in. APIs and board support can differ |
| Other R36 `linux-nv-oot` Kbuild names | 65 | Conditional source targets outside the NVIDIA binary package |
| NVIDIA display package | 3 | Separate `nvidia`, `nvidia-drm`, and `nvidia-modeset` drivers, outside both totals |

R36's reference package targets **T234 (Orin)**. Using its entire list as
a Xavier task list would mix other SoCs, optional peripherals, tests and
functions already served elsewhere. Conversely, module names alone miss
differences inside a built driver. The checked-in `tegra-drm` build is
headless. Its NVDEC, NVENC, NVJPG and VIC paths do not imply display,
sensor capture or ISP support.

[Coordinated Kbuild](../packaging/tegra-kmod/Kbuild.tegra) and
[the package's other build targets](../packaging/tegra-kmod/Makefile.tegra)
produce these modules.

| Role | Providers |
|---|---|
| Host and submission | `host1x`, `host1x-fence`, `host1x-nvhost` |
| Inference and vision | `nvhost-nvdla`, `nvhost-pva` |
| GPU, memory and IPC | `nvgpu`, `nvmap`, `nvsciipc`, `nvidia-p2p` |
| Media, memory and scaling | `tegra-drm`, `mc-utils`, `governor_pod_scaling`, `tegra_wmark` |
| Ethernet | `nvethernet`, including the separately pinned `nvethernetrm` sources |
| Local platform providers | `tegra194-cpufreq`, `tegra194-tachometer`, `userspace_alert`, `nvpmodel_emc_cap` |

The independent `tegra-actmon` RPM supplies restored `tegra-cactmon` for
T194. Do not count it as the T234 module `tegra-cactmon-mc-all`.

## Xavier DLA and PVA

The hardware reference is NVIDIA's R35.7.0 AGX and NX board trees, with
both drivers built into 5.10.216. The R36 sources still carry the T194
implementations. We build them as modules on the existing R36 Host1x
stack. The reference Orin modules depend on `nvhwpm`. The Xavier build
omits its optional profiler hooks and retains the command, reset,
runtime power, SMMU, syncpoint and firmware paths.

| Component | First matching candidate | Role |
|---|---|---|
| `tegra-kmod` | 36.5-3.13 | Both drivers, the Xavier PVA submit adapter and matched host1x providers |
| `tegra-board` | 0.1-18 | Two DLA and two PVA nodes on AGX and both NX variants |
| `tegra-firmware` | 35.6.2-4 | Tegra194 DLA and PVA firmware, identical to the R35.7.0 binaries |
| `tegra-cuda-toolkit` | 12.6.68-3 | cuDLA 12.6.68 runtime and headers for the development profile |
| `tegra-profiles` | 45.1-16 | Coordinated package minimums |

The [shared board include](../source/tegra-board/dt/tegra194-xavier-accelerators.dtsi)
declares the clocks, resets, domains, interrupts, registers and DMA
clients. The drivers honor fused-off engines. A matching DTB must reach
the running kernel. Updating only the modules on a boot with an older DTB
cannot create these devices. Reuse the kernel when its ABI is unchanged
and prepare a new test boot entry with the matching tree. Preserve
working entries, including when the kernel release string is unchanged.

The optional PVA workload uses an isolated VPI 2 runtime and its original
application allowlist. Xavier defaults to the 176-byte R35 task format.
The R36 format is selectable at module load for a separate R36 client
stack. The formats share an ioctl number and cannot be mixed on one boot. [VPI 3 removed Xavier support](https://docs.nvidia.com/vpi/3.2/release_notes_3_0_10.html).
The firmware RPM supplies device code. The administrator controls which
VPU programs are authorized. A successful DLA ping or PVA mailbox
read still needs a known-answer workload before release.

## Tegra peer memory

On the default 64 KiB kernel, `nvidia_p2p_get_pages()` returns
`-EOPNOTSUPP`. If you use this interface, keep a 4 KiB boot entry
with its matching kernel and modules.

R36 includes `drivers/nv-p2p`. The 3.10 package skipped this directory.
There was no port of its client interface to DMA-BUF. Existing DMA-BUF
users such as NvMap can coexist with a peer driver using a host address.
The new `nvidia-p2p.ko` is loaded on demand through its kernel consumers.
It requires no DT node and does not create a userspace device by itself.

The [CUDA 12.6 Tegra contract](https://docs.nvidia.com/cuda/archive/12.6.3/gpudirect-rdma/index.html#porting-to-tegra)
uses the CPU address of a writable `cudaHostAlloc` allocation on 4 KiB
boundaries. A desktop GPU consumer using `cudaMalloc`, desktop signatures
or PCI BAR pages needs separate adaptation. The Tegra driver's lifetime
and pinning also differ from Linux PCI P2PDMA.

The kernel-specific kmod installs `nv-p2p/include/linux/nv-p2p.h` and a
six-export `nv-p2p/Module.symvers` under
`/lib/modules/<release>/extra/tegra/`. Use the matching kit and kernel-devel.
The [separate KUnit peer](../integration/tests/nv-p2p/README.md) is a working
consumer. It covers registration, mapping and teardown in a guest. Confirm
real hardware transfers with the intended peripheral before deployment.

## How to prioritize the remaining drivers

The inventory used the R35.7 standard P2888/P2822 and both P3668/P3509
base DTBs. The Fedora 0.1-18 templates add the accelerator nodes to the
0.1-17 baseline. Confirm parent availability, driver binding, userspace ABI
and a workload for each additional capability.

1. **Capture and ISP.** The 33 names in the five camera rows include
   alternative sensors. For one camera, start with the capture path and
   one sensor. Following R36 binary dependencies from `nvhost-vi5` reaches
   ten omitted modules including itself, capture IVC, mailbox, IVC bus,
   IVC extension, host capture, NVCSI, camera core, RTCPU and camera platform.
   The Xavier-specific NVCSI frontend, ISP, sensor, routes and firmware
   need separate checks. These nodes are absent from the Fedora base trees.
2. **CAN and timing.** R35.7 enables two M_TTCAN controllers on AGX and
   one on NX. The Fedora templates lack their nodes. The R36 `mttcan`
   module depends on `nvpps`. Our Ethernet build disables `CONFIG_TEGRA_NVPPS`.
   Generic M_CAN and PTP support alone cannot establish Tegra CAN or PPS ABI
   compatibility. Verify pinmux, transceiver, timestamps and loopback.
3. **Board-specific needs.** Twelve omitted audio names occur in the
   kernel with an audio graph card available. `tegra-se` and `max96712`
   are modules and `spi-tegra210-quad` is built in. Check bindings before
   adding duplicates. The local power, thermal and tachometer paths have
   their own interfaces. PCIe host mode works independently of endpoint
   mode, EDMA tests, chip-to-chip transport and the peer-memory API.

## NVIDIA binaries outside the coordinated 3.13 package

The table omits the `.ko` suffix. Groups describe function, not a required
set of dependencies.

| Family | Count | Module names |
|---|---:|---|
| Camera firmware and IVC | 8 | `ivc_ext`, `tegra-camera-rtcpu`, `ivc-bus`, `hsp-mailbox-client`, `capture-ivc`, `camchar`, `camera-diagnostics`, `rtcpu-debug` |
| Capture, VI, CSI and ISP | 7 | `tegra-camera`, `tegra_camera_platform`, `nvhost-capture`, `nvhost-vi5`, `nvhost-nvcsi`, `nvhost-nvcsi-t194`, `nvhost-isp5` |
| Camera control and timing | 3 | `cam_cdi_tsc`, `pca9570`, `virtual_i2c_mux` |
| Sensors and camera links | 15 | `ar1335_common`, `lt6911uxc`, `max9295`, `max9296`, `max929x`, `max96712`, `nv_ar0234`, `nv_hawk_owl`, `nv_imx185`, `nv_imx219`, `nv_imx274`, `nv_imx318`, `nv_imx390`, `nv_imx477`, `nv_ov5693` |
| Audio with a matching kernel module name | 12 | `snd-soc-tegra186-asrc`, `snd-soc-tegra186-dspk`, `snd-soc-tegra210-admaif`, `snd-soc-tegra210-adx`, `snd-soc-tegra210-ahub`, `snd-soc-tegra210-amx`, `snd-soc-tegra210-dmic`, `snd-soc-tegra210-i2s`, `snd-soc-tegra210-mixer`, `snd-soc-tegra210-mvc`, `snd-soc-tegra210-ope`, `snd-soc-tegra210-sfc` |
| Other audio | 5 | `snd-soc-tegra-machine-driver`, `snd-soc-tegra-utils`, `snd-soc-tegra186-arad`, `snd-soc-tegra210-afc`, `snd-soc-tegra210-iqc` |
| CAN and timing | 2 | `mttcan`, `nvpps` |
| PCIe, endpoint and test drivers | 5 | `tegra-pcie-edma`, `pci-epf-dma-test`, `tegra-pcie-dma-test`, `pci-epf-tegra-vnet`, `tegra_vnet` |
| Realtek networking and Bluetooth | 5 | `r8126`, `r8168`, `rtl8822ce`, `rtl8852ce`, `rtk_btusb` |
| Display, serializers and TSEC | 4 | `tegra-dce`, `maxim_gmsl_dp_serializer`, `ti_fpdlink_dp_serializer`, `tsecriscv` |
| Monitoring, sensors and power sequencer | 5 | `bmi088`, `f75308`, `i2c-nvvrs11`, `nvidia-vrs-pseq`, `nvvrs-pseq-rtc` |
| Power, tachometer, ACTMON and thermal events | 5 | `nvpmodel-clk-cap`, `pwm-tegra-tachometer`, `tegra-cactmon-mc-all`, `thermal-trip-event`, `tegra234-oc-event` |
| SPI, USB-C and serial | 4 | `spi-tegra124-slave`, `spi-tegra210-quad`, `fusb301`, `wch` |
| Profiling and MCE | 4 | `nvhwpm`, `mc-hwpm`, `tegra23x_perf_uncore`, `tegra-mce` |
| Always-on processor and FSI | 3 | `tegra234-aon`, `tegra-aon-ivc-echo`, `tegra-fsicom` |
| Security engine | 2 | `tegra-se`, `tegra-se-nvrng` |

## Additional conditional source targets

These are distinct leaf object names after expanding the Realtek and WCH
names and excluding directory entries. They include optional test code,
virtualization, hardware for other boards and alternatives selected by
configuration. Their presence does not establish that NVIDIA builds or
ships them together.

| Family | Count | Module names |
|---|---:|---|
| Camera, test patterns and controls | 12 | `cam_fsync`, `cdi_dev`, `cdi_gpio`, `cdi_mgr`, `cdi_pwm`, `isc_dev`, `isc_gpio`, `isc_mgr`, `isc_pwm`, `nvhost-vi-tpg-t19x`, `sensor_kernel_tests`, `tegracam_log` |
| Audio, ADSP and display | 7 | `nvadsp`, `safety-i2s`, `snd-soc-tegra-virt-t210ref-pcm`, `snd-soc-tegra210-virt-alt-admaif`, `maxim_gmsl_hdmi_serializer`, `pinctrl-tegra234-dpaux`, `tegra_cec` |
| PCIe and chip-to-chip | 5 | `nvscic2c-pcie-epc`, `nvscic2c-pcie-epf`, `pcie-tegra-vf`, `pex9749-thermal`, `pinctrl-tegra194-pexclk-padctrl` |
| Peripheral and storage drivers | 8 | `bluedroid_pm`, `i2c-tegra-slave-byte`, `lan743x`, `oak_pci`, `rtkm`, `spi-aurix-tegra`, `ufs-tegra`, `ufs-tegra-provision` |
| MAX77851 PMIC family | 8 | `max77851`, `gpio-max77851`, `max77851-poweroff`, `max77851-regulator`, `max77851_thermal`, `max77851_wdt`, `pinctrl-max77851`, `rtc-max77851` |
| Hypervisor, virtual I/O and inter-VM paths | 11 | `hvc_sysfs`, `ivc-cdev`, `nv-virtio-console-poc`, `tegra_gr_comm`, `tegra_hv`, `tegra_hv_mtd`, `tegra_hv_pm_ctl`, `tegra_hv_vblk_oops`, `tegra_hv_vcpu_yield`, `tegra_vblk`, `userspace_ivc_mempool` |
| Diagnostics, CPU, safety and platform | 14 | `arm64-ras`, `cpuidle-debugfs`, `cpuidle-tegra-auto`, `ioctl_example`, `kfuse`, `mods`, `softdog-platform`, `tegra-bootloader-debug`, `tegra-hv-vse-safety`, `tegra-nvvse-cryptodev`, `tegra-uss-io-proxy`, `tegra23x_psc`, `tegra_bpmp`, `watchdog-tegra-t18x` |

## Refresh the inventory

Use [NVIDIA's T234 r36.5 index](https://repo.download.nvidia.com/jetson/t234/dists/r36.5/main/binary-arm64/Packages.gz).
The comparison used `5.15.199-tegra-36.5.2-20260716114719`. Verify the
DEB SHA-256 against that version's index entry. List files without running
maintainer scripts. Given paths to the OOT DEB and a matching kernel-specific
kmod RPM, run in a fresh temporary directory.

```sh
set -o pipefail
export LC_ALL=C
dpkg-deb --fsys-tarfile "$OOT_DEB" | tar -tf - |
  sed -nE 's@.*/([^/]+)\.ko(\.(xz|zst|gz))?$@\1@p' | sort -u > vendor
rpm -qpl "$KMOD_RPM" |
  sed -nE 's@.*/([^/]+)\.ko(\.(xz|zst|gz))?$@\1@p' | sort -u > selected
comm -12 vendor selected
comm -23 vendor selected
comm -13 vendor selected
```

For the source list, inspect `obj-m` and `obj-$(CONFIG_…)` in all Makefiles
and Kbuild files at `linux-nv-oot` base
`f08dc36d706eb4f188423f98762665a07a0149a0`. There are 166 distinct targets,
101 matching the DEB. `nvgpu` and `nvhwpm` come from outside that tree.
The other 65 are listed above. Track `nvidia-l4t-display-kernel` separately.
Check module aliases and dependencies with `modinfo`, built-ins with
`modules.builtin`, then inspect the selected DTBs including parent status.
Record the source pins and repeat after any configuration or vendor refresh.
