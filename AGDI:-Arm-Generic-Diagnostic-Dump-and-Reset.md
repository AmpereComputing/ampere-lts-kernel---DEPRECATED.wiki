### Upstream Patches
Upstream 5.18 kernel added support for AGDI:
1. https://github.com/torvalds/linux/commit/e86801b0ff1c5c6d1f78232f7e3b52c0b0631560, "ACPI: tables: Add AGDI to the list of known table signatures"
2. https://github.com/torvalds/linux/commit/a2a591fb76e6f5461dfd04715b69c317e50c43a5, "ACPI: AGDI: Add driver for Arm Generic Diagnostic Dump and Reset device"
3. Optional patch: https://github.com/torvalds/linux/commit/5579649e7eb756a4e3d5784b6958374e5bfc41de, "ACPICA: iASL: Add suppport for AGDI table"

Beside above two patches, another dependent patch:
https://github.com/torvalds/linux/commit/dc4e8c07e9e2f69387579c49caca26ba239f7270 - Since AGDI driver depends on SDEI driver, sdei_init() need to be called before agdi_init().

These patches has been backported to 5.15, 5.10 and 5.4 kernel.

### Test on Altra system
1. Enable AGDI in BIOS: Chipset->Enable AGDI
2. Enable AGDI in kernel: CONFIG_ACPI_AGDI=y
3. Issue IPMI command to trigger dump:

in-band:
```
ipmitool raw 0x3c 0x16
```
OOB:
```
ipmitool raw 0x3c 0x16
```
This will trigger kernel panic. If kdump is properly configured (refer to: https://github.com/AmpereComputing/ampere-lts-kernel/wiki/kdump-on-arm64), kdump will be triggered automatically.

