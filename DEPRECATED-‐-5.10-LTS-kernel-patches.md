# DEPRECATED
## This repository is deprecated and set to archive status. It will eventually be deleted.

Welcome to the ampere-lts-kernel wiki!

# The wiki is *Work In Progress*
# Introduction
There are cases to run [upstream longterm maintenance kernel](https://www.kernel.org/category/releases.html) on the Ampere Altra® reference platform.
This guide lists Linux kernel patches and kernel configurations related with Ampere Altra®, targeting for [longterm 5.10 kernel](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/log/?h=linux-5.10.y). The guide is based on the [Ampere Altra® Linux Kernel Porting Guide](https://github.com/AmpereComputing/ampere-centos-kernel/wiki).

Kernel patches and configurations are back ported from [Ampere centos kernel](https://github.com/AmpereComputing/ampere-centos-kernel). Kernel patch is on linux-5.10.y branch: https://github.com/AmpereComputing/ampere-lts-kernel/tree/linux-5.10.y

Each backported patch is tracked by a github issue. The patches for 5.10 LTS is labeled as "5.10 kernel": https://github.com/AmpereComputing/ampere-lts-kernel/labels/5.10%20kernel.

## Back ported patches
**kdump: reserve crashkernel above 4GB**

* Patch details: https://github.com/AmpereComputing/ampere-lts-kernel/issues/94
* Background: https://github.com/AmpereComputing/ampere-lts-kernel/wiki/kdump-on-arm64

**HW Monitor**

These patches are required to support HW monitor:

<table><tbody><tr><td>Accepted Kernel</td><td>Hash Tag</td><td>Subject</td></tr><tr><td>TBD - 5.11?</td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/8109a6c885a4a638b63b07fa6f48e7db358f8ea2">8109a6c</a></td><td>hwmon: Add Ampere Altra HW monitor driver</td></tr></tbody></table>

**PMU**

<table><tr><th>Accepted Kernel</th><th>Hash Tag</th><th>Subject</th></tr>
<tbody>
<tr><td></td><td></td><td>ARM SMMU</td></tr>
<tr><td><a href="https://github.com/torvalds/linux/commit/4c1daba15c209b99d192f147fea3dade30f72ed2">5.14</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/79aa8c94e778af7a915e8d08063ba9f72edca4d3" target="_blank" rel="noopener noreferrer">79aa8c94e</a></td><td>perf/smmuv3: Don't trample existing events with global filter</td></tr>
<tr><td></td><td></td><td>ARM DSU</td></tr>
<tr><td>TBD</td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/48b4d60aea8e4c19ce8a06efdf9965dd2ff93a02" target="_blank" rel="noopener noreferrer">48b4d60</a></td><td>NOUPSTREAM:perf: arm_dsu: Allow IRQ to be shared among devices</td></tr>
<tr><td></td><td></td><td>DMC-620</td></tr>
<tr><td><a href="https://github.com/torvalds/linux/commit/53c218da220c3619b5befec4674ffa35d590092a" target="_blank" rel="noopener noreferrer">5.11</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/8895c293e2854ae8a0f24dfe3e57cdf037412e70" target="_blank" rel="noopener noreferrer">8895c29</a></td><td>perf: Add ARM DMC-620 PMU driver</td></tr>
<tr><td><a href="https://github.com/torvalds/linux/commit/53c218da220c3619b5befec4674ffa35d590092a#diff-9f90edc9a9632434469662d084d65f6b2c3ffa80dbc4df41e43beec70cd1bd89R712" target="_blank" rel="noopener noreferrer">5.11</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/51af7e23f48c923704f3f7303be3ba3f1fcb811c" target="_blank" rel="noopener noreferrer">51af7e2</a></td><td>perf: arm_dmc620: Update ACPI ID</td></tr>
</tbody>
</table>

**Altra LED driver**

Not upstream yet.

<table><tbody><tr><td>Accepted Kernel</td><td>Hash Tag</td><td>Subject</td></tr><tr><td>TBD</td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/5a19482181929825c7ccde4c72d6f4806939b356">5a19482</a></td><td>led: Add Altra LED driver</td></tr></tbody></table>


## Kernel configurations

Please refer to [altra_5.10_defconfig](https://github.com/AmpereComputing/ampere-lts-kernel/blob/linux-5.10.y/arch/arm64/configs/altra_5.10_defconfig). It is based on [Ampere centos 8 default kernel configure](https://github.com/AmpereComputing/ampere-centos-kernel/blob/amp-centos-8.0-kernel/arch/arm64/configs/emag_optimized_defconfig). 

Significant changes are:

| Ampere centos 8 kernel | 5.10.27 kernel |
|-|-|
| CONFIG_ARM64_USER_VA_BITS_52=y | replaced by CONFIG_ARM64_VA_BITS_52=y  |
| CONFIG_SYSTEM_TRUSTED_KEYS="certs/rhel.pem" | not set |

Enabled features:

| Features | Configures |
|-|-|
| 64KB page | CONFIG_ARM64_64K_PAGES=y |
| numa nodes | CONFIG_NODES_SHIFT=6 |
| Altra HW monitor driver | CONFIG_SENSORS_ALTRA=m |
| Altra LED driver | CONFIG_LEDS_ALTRA_SPCI=y |
| Arm CMN-600 PMU | CONFIG_ARM_CMN=y |
| ARM DynamIQ Shared Unit (DSU) PMU | CONFIG_ARM_DSU_PMU=y |
| DMC-620 PMU | CONFIG_ARM_DMC620_PMU=y |
| ARMv8.2 Statistical Profiling Extension | CONFIG_ARM_SPE_PMU=y |
| ARM SMMUv3 Performance Monitors Extension | CONFIG_ARM_SMMU_V3_PMU=y |