[Driver coverage](driver-coverage.md) / AGX Xavier

# CVSRAM on Tegra194

**One AGX Xavier passed the dual-DLA runtime test on 20 December 2026 UTC.**
Both engines used 2 MiB concurrently, returned correct results and released
all 4 MiB. The test covers P2972 with the 64 KiB VA48 kernel. It does not
qualify NX, PVA execution, other page sizes or a persistent clock policy.

The maintainer also reported over 20 hours of llama.cpp inference on
the 64 KiB VA48 build 8 stack. This exercises the GPU independently of
the dual-DLA test. Build 9 carries that page configuration forward and
requires fresh kernel modules and its own boot check.

## What changed

NVIDIA removed the Xavier supplier in R36 commit `9a317428`. The port uses
the [T194 binding](https://github.com/OE4T/linux-tegra-5.10/blob/db857ecdbe10de229a3cf125831afd6226417eac/nvidia/Documentation/devicetree/bindings/platform/tegra/tegra-cvnas.txt)
and [NVIDIA's power sequence](https://github.com/OE4T/linux-tegra-5.10/blob/db857ecdbe10de229a3cf125831afd6226417eac/nvidia/drivers/platform/tegra/cvnas/cvnas.c).
The standard and MAXN P2888/P2822 DTBs in R35.6.5 and R35.7 agree.
The [P2972 wrapper](../source/tegra-board/dt/tegra194-p2972-0000-xavier.dts)
adds only `/bus@0/cvnas@14000000`. Both NX DTBs retained their hashes.

* NvMap probes CVNAS before making its heap array available to clients.
  It checks silicon, SKU, resources, clock, resets, power and all four ECC
  completions. A failed or late supplier leaves the ordinary heaps usable.
  Check the probe log if bit 25 is absent. Avoid live unbind or module swaps.
* The heap holds 64 pages with 64 KiB pages. Allocations hold runtime power
  references. Failed allocations unwind the reference and the last release
  permits suspension. Active SRAM blocks system suspend to protect contents.
* Only the T194 DLA and PVA DMA importers receive the private bus addresses.
  Keep GPU input and output in shared DRAM. Use the SRAM for intermediates
  inside a CV graph. The CPU debug aperture stays disabled. The driver
  does not claim the HSM window or implement ECC error interrupts.

For each kernel, check the live CVNAS node and heap bit, allocate 2 MiB per DLA concurrently, verify both outputs and confirm all 4 MiB return after teardown.
