
# DEPRECATED
## This repository is deprecated and set to archive status. It will eventually be deleted.

Welcome to the ampere-lts-kernel wiki!

# Introduction
There are cases to run [upstream longterm maintenance kernel](https://www.kernel.org/category/releases.html) on the Ampere Altra® reference platform.
This guide lists Linux kernel patches and kernel configurations related with Ampere Altra®, targeting for [longterm 5.4 kernel](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/log/?h=linux-5.4.y). The guide is based on the [Ampere Altra® Linux Kernel Porting Guide](https://github.com/AmpereComputing/ampere-centos-kernel/wiki).

Kernel patches and configurations are back ported from [Ampere centos kernel](https://github.com/AmpereComputing/ampere-centos-kernel). Kernel patch is on linux-5.4.y branch: https://github.com/AmpereComputing/ampere-lts-kernel/tree/linux-5.4.y

## Back ported patches

**kdump: reserve crashkernel above 4GB**

* Patch details: https://github.com/AmpereComputing/ampere-lts-kernel/issues/102
* Background: https://github.com/AmpereComputing/ampere-lts-kernel/wiki/kdump-on-arm64

**eventpoll bug fix**

Issue: https://github.com/AmpereComputing/ampere-lts-kernel/issues/72

<table><tbody><tr><td>Accepted Kernel</td><td>Hash Tag</td><td>Subject</td></tr><tr><td><a href="https://github.com/torvalds/linux/commit/84a24bf8c52e66b7ac89ada5e3cfbe72d65c1896">5.12</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/e9e15f48922072c1fa376a97d0c2565d27293ffb">e9e15f48</a></td><td>locking/qrwlock: Fix ordering in queued_write_lock_slowpath()</td></tr></tbody></table>


**NUMA**

Issue: https://github.com/AmpereComputing/ampere-lts-kernel/issues/73

These patches provide multi-socket optimization:

<table><tbody><tr><td>Accepted Kernel</td><td>Hash Tag</td><td>Subject</td></tr><tr><td><a href="https://github.com/torvalds/linux/commit/2a13c13b39a8aea4c69a31549e4cb0094f30103b">5.10</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/409b0327ccd462f32ca71d4395e8d9ba2b922245">409b032</a></td><td>arm64: NUMA: Kconfig: Increase NODES_SHIFT to 4</td></tr><tr><td>N/A</td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/30abc1a2d4791038f831a2d6615ae622b5abd3e4">30abc1a</a></td><td>NOUPSTREAM: arm64: Kconfig: Enable NODES_SPAN_OTHER_NODES config for NUMA</td></tr></tbody></table>

**ARM64**

Issue: https://github.com/AmpereComputing/ampere-lts-kernel/issues/78

This patch is required to fix PCI ECAM reading:

<table><tbody><tr><td>Accepted Kernel</td><td>Hash Tag</td><td>Subject</td></tr><tr><td><a href="https://github.com/torvalds/linux/commit/877c1a5f79c6984bbe3f2924234c08e2f4f1acd5">5.10</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/44b1b99783b5e52eff2bf364d560f1175a044752">44b1b99</a></td><td>drivers/pci: Add ecam quirk for Ampere Altra SOC.</td></tr></tbody></table>

Issue: https://github.com/AmpereComputing/ampere-lts-kernel/issues/79

This patch is required to fix soft lockup during heavy stress test:

<table><tbody><tr><td>Accepted Kernel</td><td>Hash Tag</td><td>Subject</td></tr><tr><td><a href="https://github.com/torvalds/linux/commit/ac7b34218a0021bafd1d4c11c54217b930f516b0">5.8</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/480804b67b80b9590da1edfd311c09cb067f6c9e">480804b</a></td><td>BACKPORT: Split the old READ_IMPLIES_EXEC workaround from executable.</td></tr></tbody></table>

**HW Monitor**

Issue: https://github.com/AmpereComputing/ampere-lts-kernel/issues/80

These patches are required to support HW monitor:

<table><tbody><tr><td>Accepted Kernel</td><td>Hash Tag</td><td>Subject</td></tr><tr><td>TBD - 5.11?</td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/8109a6c885a4a638b63b07fa6f48e7db358f8ea2">8109a6c</a></td><td>hwmon: Add Ampere Altra HW monitor driver</td></tr></tbody></table>

**APEI**

Issue: https://github.com/AmpereComputing/ampere-lts-kernel/issues/81

These patches are required to support APEI/RAS features:

<table><tbody><tr><td>Accepted Kernel</td><td>Hash Tag</td><td>Subject</td></tr><tr><td><a href="https://github.com/torvalds/linux/commit/062022315e8ad9e0628515dfc756ab54b5fdb26b">5.8</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/af3b5850e06967814cf15ee7e0884eab3a34f9cd">af3b585</a></td><td>BACKPORT: mm/memory-failure: Add memory_failure_queue_kick()</td></tr><tr><td><a href="https://github.com/torvalds/linux/commit/7f17b4a121d0d50eca22cb1edebf0a157f3e43bf">5.8</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/16ac324e39d2e2f1b8a3741b917258a3feeb1209">16ac324</a></td><td>BACKPORT: ACPI / APEI: Kick the memory_failure() queue for synchronous err</td></tr></tbody></table>

**PMU**

CMN-600 Issue: https://github.com/AmpereComputing/ampere-lts-kernel/issues/74

ARM DSU Issue: https://github.com/AmpereComputing/ampere-lts-kernel/issues/75

DMC-620 Issue: https://github.com/AmpereComputing/ampere-lts-kernel/issues/76

<table><tr><th>Accepted Kernel</th><th>Hash Tag</th><th>Subject</th></tr><tbody><tr><td></td><td></td><td>CMN-600</td></tr>
<tr><td><a href="https://github.com/torvalds/linux/commit/c8fdbbfa981a7bc64acec234620788c97d1f6a88">5.10</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/80264b8aad8c57b34d3a61eaa8e1346535d261b2" target="_blank" rel="noopener noreferrer">80264b8</a></td><td>perf:Add Arm CMN-600 DT binding</td></tr>
<tr><td><a href="https://github.com/torvalds/linux/commit/0ba64770a2f2e5a104bf835e133d78d3f82287ad">5.10</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/cdaf907080df9e48f033931530dd3984da7abc22" target="_blank" rel="noopener noreferrer">cdaf907</a></td><td>perf: Add Arm CMN-600 PMU driver</td></tr>
<tr><td><a href="https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/drivers/perf/arm-cmn.c?id=1c8147ea89c883d1f4e20f1b1d9c879291430102">5.12</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/2aef8e03818a25dde9a87a41263c7072fcf1ae49" target="_blank" rel="noopener noreferrer">2aef8e0</a></td><td>BACKPORT: perf/arm-cmn: Move IRQs when migrating context</td></tr>
<tr><td><a>Not upstream </a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/ad712839ce63f17d6a59099ec3fd490f75d56ccf" target="_blank" rel="noopener noreferrer">ad71283</a></td><td>perf/arm-cmn: Fix kernel crash when access dtc object sharing same IRQ number</td></tr>
<tr><td></td><td></td><td>ARM DSU</td></tr>
<tr><td><a href="https://github.com/torvalds/linux/commit/2b694fc92a34e8c8b774a17266656d72b8cd4429" target="_blank" rel="noopener noreferrer">5.10</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/92163d0928eef18d8e962cdb96cd4f7960600a43" target="_blank" rel="noopener noreferrer">92163d</a></td><td>perf: arm_dsu: Support DSU ACPI devices</td></tr><tr><td>TBD</td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/48b4d60aea8e4c19ce8a06efdf9965dd2ff93a02" target="_blank" rel="noopener noreferrer">48b4d60</a></td><td>NOUPSTREAM:perf: arm_dsu: Allow IRQ to be shared among devices</td></tr><tr><td></td><td></td><td>DMC-620</td></tr><tr><td><a href="https://github.com/torvalds/linux/commit/53c218da220c3619b5befec4674ffa35d590092a" target="_blank" rel="noopener noreferrer">5.11</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/8895c293e2854ae8a0f24dfe3e57cdf037412e70" target="_blank" rel="noopener noreferrer">8895c29</a></td><td>perf: Add ARM DMC-620 PMU driver</td></tr><tr><td><a href="https://github.com/torvalds/linux/commit/53c218da220c3619b5befec4674ffa35d590092a#diff-9f90edc9a9632434469662d084d65f6b2c3ffa80dbc4df41e43beec70cd1bd89R712" target="_blank" rel="noopener noreferrer">5.11</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/51af7e23f48c923704f3f7303be3ba3f1fcb811c" target="_blank" rel="noopener noreferrer">51af7e2</a></td><td>perf: arm_dmc620: Update ACPI ID</td></tr><tr><td></td><td></td><td>ARM SMMUv3 PMU (PMCG)</td></tr><tr><td><a href="https://github.com/torvalds/linux/commit/8ae4bcf4821c18a8fbfa0b2c1df26c1085e9d923" target="_blank" rel="noopener noreferrer">5.5</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/a4b00c95978d6194c62b7a9a55bb5e4110097f89" target="_blank" rel="noopener noreferrer">a4b00c9</a></td><td>perf/smmuv3: Remove the leftover put_cpu() in error path</td></tr>
<tr><td><a href="https://github.com/torvalds/linux/commit/52f3fab0067d6fa9e99c1b7f63265dd48ca76046" target="_blank" rel="noopener noreferrer">5.8</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/779bed7502d9d2c77c3a70521d4baf9a3b8f4669" target="_blank" rel="noopener noreferrer">779bed7</a></td><td>perf/smmuv3: Allow sharing MMIO registers with the SMMU drive</td></tr>
<tr><td><a href="https://github.com/torvalds/linux/commit/4c1daba15c209b99d192f147fea3dade30f72ed2" target="_blank" rel="noopener noreferrer">5.14</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/5cfcc6261e6bbf22a204428c889c36ed8e186b16" target="_blank" rel="noopener noreferrer">5cfcc6261</a></td><td>perf/smmuv3: Don't trample existing events with global filter</td></tr>
</tbody></table>

**Altra LED driver**

Issue: https://github.com/AmpereComputing/ampere-lts-kernel/issues/82

Not upstream yet.

<table><tbody><tr><td>Accepted Kernel</td><td>Hash Tag</td><td>Subject</td></tr><tr><td>TBD</td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/5a19482181929825c7ccde4c72d6f4806939b356">5a19482</a></td><td>led: Add Altra LED driver</td></tr></tbody></table>

**smmu-pmu PMCG**

Fix smmu-pmu PMCG conflicts with nvme, see this issue: https://github.com/AmpereComputing/ampere-lts-kernel/issues/30

Issue: https://github.com/AmpereComputing/ampere-lts-kernel/issues/77

<table><tbody><tr><td>Accepted Kernel</td><td>Hash Tag</td><td>Subject</td></tr><tr><td><a href="https://github.com/torvalds/linux/commit/52f3fab0067d6fa9e99c1b7f63265dd48ca76046">5.8</a></td><td><a href=https://github.com/AmpereComputing/ampere-lts-kernel/commit/87957b27f791fb4ea044264e0342a3da1b711dfa">87957b27f</a></td><td>iommu/arm-smmu-v3: Don't reserve implementation defined register space</td></tr></tbody></table>

**PMU NMI**

Issue: https://github.com/AmpereComputing/ampere-lts-kernel/issues/83

This patch serials enable Non-maskable-interrupt for PMU. Please refer to wiki: https://github.com/AmpereComputing/ampere-lts-kernel/wiki/perf-pmu-and-more#pmu-non-maskable-interrupt-nmi for details.

The patch serial includes three parts:
1. pseudo-NMIs. The feature is in upstream 5.1 kernel, no need to backport.
2. PMU NMI based on pseudo-NMIs, totally 7 patches

| Upstream kernel | Patch-set for pmu nmi |
|---|---|
| 5.14 | [1aa0030](<https://github.com/AmpereComputing/ampere-lts-kernel/commit/1aa00302a36e338b815637cfb35b20617109d604>) [77bb12e](<https://github.com/AmpereComputing/ampere-lts-kernel/commit/77bb12e3a1b6a62b57393d444c3ae9632254a4dd>) [c21bbca](<https://github.com/AmpereComputing/ampere-lts-kernel/commit/c21bbcaf3f8900d86e1b934788874644ba1f74bb>) [1aa0030](<https://github.com/AmpereComputing/ampere-lts-kernel/commit/1aa00302a36e338b815637cfb35b20617109d604>) [cc3a384](<https://github.com/AmpereComputing/ampere-lts-kernel/commit/cc3a38414251b1e869fea26cc5b8b378d9097ad4>) [de91dc3](<https://github.com/AmpereComputing/ampere-lts-kernel/commit/de91dc300e246a28d24b212eb94bcef57f1cc6dd>) [ccc2351](<https://github.com/AmpereComputing/ampere-lts-kernel/commit/ccc235138f94e5876bf8e7b25ca141710ff6e600>) [9b87ed3](<https://github.com/AmpereComputing/ampere-lts-kernel/commit/9b87ed39376c58fb41adc71f217a0ab01b6c8bd2>) |

3. Fix PMU NMI hang issue

| Upstream kernel | Patch-set for 'arm64: Fix cpuidle/suspend with pseudo-NMI enabled' |
|---|---|
| 5.14 | [0036b25](<https://github.com/AmpereComputing/ampere-lts-kernel/commit/0036b2582f6380c5595fa81a873b3cad1ea0a114>) [497e665](<https://github.com/AmpereComputing/ampere-lts-kernel/commit/497e665667cd914c0fa6d299cc28dad535e31e5f>) [662d30f](<https://github.com/AmpereComputing/ampere-lts-kernel/commit/662d30f936e5d298064977d12d52973ec4824190>) [a91183eb](<https://github.com/AmpereComputing/ampere-lts-kernel/commit/a91183eb7977bb35b1e1e11ed10594795fd68c17>) |

**Perf tool**

Issue: https://github.com/AmpereComputing/ampere-lts-kernel/issues/84

Enhance linux perf tool features. These patches is not required for Altra.
| Upstream kernel | Patch-set for 'perf kvm stat' |
|---|---|
| 5.14 | [7129c5a](<https://github.com/AmpereComputing/ampere-lts-kernel/commit/7129c5a7f2cd01136e53f4f7b36ba3689f6d94a5>) [35b65b84](<https://github.com/AmpereComputing/ampere-lts-kernel/commit/35b65b84d586f8205f365ff160c01b90d09cd5dc>) [f7408370](<https://github.com/AmpereComputing/ampere-lts-kernel/commit/f740837057ddcf7e2b2a5e2362b6de8e09efa63e>) [35938d93](<https://github.com/AmpereComputing/ampere-lts-kernel/commit/35938d93981e7d1465d71d8113d60c8fcf8730a5>) |

## Patches already in upstream LTS 5.4 kernel

**scsi: mpt3sas**

Fix CPU lock up when doing fio test. The issue is because of the driver didn't handle IRQ
correctly when number of cores greater than number of MSIx supported

<table><tbody><tr><td>Accepted Kernel</td><td>5.4 kernel version</td><td>Hash Tag</td><td>Subject</td></tr>
<tr><td><a href="https://github.com/torvalds/linux/commit/b614d55b970d08bcac5b0bc15a5526181b3e4459">5.9</a></td><td><a href="https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/log/?h=v5.4.66">5.4.66</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/122cdbd5019fd6c74dd234479bc15467afecc252">122cdbd</a></td><td>scsi: mpt3sas: Don't call disable_irq from IRQ poll handler</td></tr></tbody></table>

**APEI**

<table><tbody><tr><td>Accepted Kernel</td><td>5.4 kernel version</td><td>Hash Tag</td><td>Subject</td></tr>
<tr><td><a href="https://github.com/torvalds/linux/commit/8fcc4ae6faf8b455eeef00bc9ae70744e3b0f462">5.8</a></td><td><a href="https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/log/?h=v5.4.69">5.4.69</a></td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/af02933d59bd1621a48d8b0b331cca9e530ba14b">af02933</a></td><td>arm64: acpi: Make apei_claim_sea() synchronise with APEI's irq work</td></tr></tbody></table>

**PMU**

<table><thead><tr><th>Accepted Kernel</th><th>5.4 kernel version</th><th>Hash Tag</th><th>Subject</th></tr></thead><tbody><tr><td><a href="https://github.com/torvalds/linux/commit/50c8ab8d9fbf5b18d5162a797ca26568afc0af1a" target="_blank" rel="noopener noreferrer">5.8</a></td><td>Already in 5.4.93</td><td><a href="https://github.com/AmpereComputing/ampere-lts-kernel/commit/b1d2d3dd016f3548c3bca9471e122b867c6b9327" target="_blank" rel="noopener noreferrer">b1d2d3d</a></td><td>ACPI/IORT: Fix PMCG node always look for a single ID mapping</td></tr></tbody></table>

## Kernel configurations

Please refer to [altra_5.4_defconfig](https://github.com/AmpereComputing/ampere-lts-kernel/blob/linux-5.4.y/arch/arm64/configs/altra_5.4_defconfig). It is based on [Ampere centos 8 default kernel configure](https://github.com/AmpereComputing/ampere-centos-kernel/blob/amp-centos-8.0-kernel/arch/arm64/configs/emag_optimized_defconfig). 

Significant changes are:

| Ampere centos 8 kernel | 5.4.93 kernel |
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

## Kernel patch test

For each kernel patch, there is a functional test case. The test cases are tracked in https://github.com/AmpereComputing/ampere-lts-kernel/issues/6