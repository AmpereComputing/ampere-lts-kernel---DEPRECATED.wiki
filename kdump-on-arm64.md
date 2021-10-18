Refer to: https://www.kernel.org/doc/Documentation/admin-guide/kdump/kdump.rst
There are two ways to reserve crashkernel memory:
	a) crashkernel=size. The crashkernel region can be automatically placed by the system kernel at run time.
	b) crashkernel=size@offset. User specify offset. If memory [offset, offset+size] is used, reservation may fail.

In case a), arm64 kernel by default reserves memory in region bellow 4GB (a.k.a. low region).
If for some reason there is no enough space in low region, reservation fails.

We backported bellow patches from: https://lkml.org/lkml/2021/1/30/53, to make 5.4 and 5.10 LTS kernel supports reservation above 4GB.

0001-x86-kdump-move-reserve_crashkernel-_low-into-crash_c.patch
0002-arm64-kdump-introduce-some-macroes-for-crash-kernel-.patch
0003-arm64-kdump-reimplement-crashkernel-X.patch
0004-x86-arm64-Add-ARCH_WANT_RESERVE_CRASH_KERNEL-config.patch
0005-arm64-kdump-add-memory-for-devices-by-DT-property-li.patch
0006-kdump-update-Documentation-about-crashkernel.patch
0007-arm64-kdump-remove-dependency-on-arm64_dma32_phys_li.patch

Recommended kernel option:
----------------------------------
"crashkernel=512M-12G:128M,12G-64G:256M,64G-128G:512M,128G-:768M crashkernel=16M,low"
This option tries to reserved 16MB bellow 4G, and 768MB above 4G.
From dmesg:
```
[    0.000000] Reserving 16MB of low memory at 3052MB for crashkernel (low RAM limit: 4096MB) //Note, offset and size may be different
[    0.000000] Reserving 768MB of memory at 67370240MB for crashkernel (System RAM: 523009MB) //Note, offset and size may be different
```

Optional patch: 
------------------------------
Centos-8.3 kexec-tools(2.0.22) by default uses kexec_file_load() syscall.
These two patches add Kexec_file crashdump support in kernel. Otherwise, kexec cannot load crashkernel.

0008-libfdt-include-fdt_addresses.c.patch
0009-arm64-kexec_file-add-crash-dump-support.patch

If your kexec-tools does not use kexec_file_load() to load crashkernel, just ignore these two patches.

kernel option details:
-------------------------
1) If set option: "crashkernel=512M-12G:128M,12G-64G:256M,64G-128G:512M,128G-:768M"
By default, "Kernel will allocate at least 256M memory below 4G automatically if crashkernel=Y,low is not specified."
On some platforms, this automatical allocation may fail:
"Cannot reserve 256MB crashkernel low memory, please try smaller size".

2) If above error, try allocating smaller size in low region:
E.g: "crashkernel=512M-12G:128M,12G-64G:256M,64G-128G:512M,128G-:768M crashkernel=16M,low"
This size depends on how much memory the crash kernel may use in low region, e.g, for DMA buffer.