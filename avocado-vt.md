ln -s /usr/bin/qemu-system-aarch64 /usr/bin/kvm

avocado run type_specific.io-github-autotest-qemu.migrate.default.tcp
```
JOB ID     : e78eaf95a074ea9ede6a3793175c5b53cab5c063
JOB LOG    : /root/avocado/job-results/job-2023-07-10T23.21-e78eaf9/job.log
 (01/21) type_specific.io-github-autotest-qemu.migrate.default.tcp.default: STARTED
```

Error:
```
sudo ./qemu-system-aarch64 -machine virt -cpu host -accel kvm -bios QEMU_EFI.fd -kernel Image -append 'root=/dev/vda1 nokaslr console=ttyAMA0' -drive if=none,file=debian-sid-nocloud-arm64-daily.qcow2,format=qcow2,id=hd -device virtio-blk-pci,drive=hd -nographic -net user,hostfwd=tcp::2222-:22 -net nic -smp cpus=8 -m 4G
./qemu-system-aarch64: error while loading shared libraries: libsasl2.so.2: cannot open shared object file: No such file or directory
```
Solution:
```
wget https://rpmfind.net/linux/openmandriva/cooker/repository/aarch64/main/release/lib64sasl2-2.1.28-2-omv2390.aarch64.rpm
rpm -i lib64sasl2-2.1.28-2-omv2390.aarch64.rpm
```

When use a external kernel to start JeOS.27,it crash::
```
-kernel Image -append 'root=/dev/vda1 nokaslr console=ttyAMA0'
-drive if=none,file=/root/avocado/data/avocado-vt/images/jeos-27-aarch64.qcow2,format=qcow2,id=hd.

[    0.557921] VFS: Mounted root (vfat filesystem) readonly on device 254:1.
[    0.558915] devtmpfs: error mounting -2
[    0.560725] Freeing unused kernel memory: 8192K
[    0.600837] Run /sbin/init as init process                                                                                                                                      [    0.602014] Run /etc/init as init process
[    0.603061] Run /bin/init as init process
[    0.604074] Run /bin/sh as init process
[    0.646743] Kernel panic - not syncing: No working init found.  Try passing init= option to kernel. See Linux Documentation/admin-guide/init.rst for guidance.
[    0.649363] CPU: 3 PID: 1 Comm: swapper/0 Not tainted 6.1.0-rc4-01340-g8bcf8bc8f52b #17
[    0.650859] Hardware name: QEMU KVM Virtual Machine, BIOS unknown unknown
[    0.652134] Call trace:
[    0.652741]  dump_backtrace+0x11c/0x128
[    0.653479]  show_stack+0x18/0x40
[    0.654112]  dump_stack_lvl+0x68/0x84
[    0.654810]  dump_stack+0x18/0x34
[    0.655438]  panic+0x184/0x344
[    0.656021]  kernel_init+0x128/0x130
[    0.656704]  ret_from_fork+0x10/0x20
[    0.657382] SMP: stopping secondary CPUs
[    0.658181] Kernel Offset: disabled
[    0.658847] CPU features: 0x00000,00070097,e6567ea7
[    0.659761] Memory Limit: none
[    1.800497] ---[ end Kernel panic - not syncing: No working init found.  Try passing init= option to kernel. See Linux Documentation/admin-guide/init.rst for guidance. ]---
```
Solution:
```
Delete -kernel Image -append "root=/dev/vda1 nokaslr console=ttyAMA0" in the command.
VM will use the kernel in the qcow2 to start.
```

Error of openvswitch on ubuntu:
```
2023-07-12 11:21:40,859 avocado.virttest.utils_net ERROR| 01-type_specific.io-github-autotest-qemu.migrate.default.tcp.default: Host does not support OpenVSwitch: Command         'systemctl restart openvswitch.service' failed.
stdout: b''
stderr: b'Failed to restart openvswitch.service: Unit openvswitch.service not found.\n'
additional_info: None
2023-07-12 11:21:40,859 avocado.virttest.utils_misc ERROR| 01-type_specific.io-github-autotest-qemu.migrate.default.tcp.default: Fail to create qemu command:
2023-07-12 11:21:40,859 avocado.virttest.utils_misc ERROR| 01-type_specific.io-github-autotest-qemu.migrate.default.tcp.default: Original Traceback (most recent call last):
  File "/usr/local/lib/python3.10/dist-packages/virttest/qemu_vm.py", line 3310, in create
    self.devices, self.spice_options = self.make_create_command()
  File "/usr/local/lib/python3.10/dist-packages/virttest/qemu_vm.py", line 1688, in make_create_command
    devs = devices.machine_by_params(params)
  File "/usr/local/lib/python3.10/dist-packages/virttest/qemu_devices/qcontainer.py", line 1506, in machine_by_params
    devices = machine_arm64_mmio(machine_params)
  File "/usr/local/lib/python3.10/dist-packages/virttest/qemu_devices/qcontainer.py", line 1347, in machine_arm64_mmio
    pflash_devices = pflash_handler("aavmf", machine_params)
  File "/usr/local/lib/python3.10/dist-packages/virttest/qemu_devices/qcontainer.py", line 1083, in pflash_handler
    raise exceptions.TestError("The firmware path is not exist."
avocado.core.exceptions.TestError: The firmware path is not exist. Maybe you need to install related packages.
```
Solution:
```
New version of openvswitch on ubuntu install /lib/systemd/system/openvswitch-switch.service instead of /lib/systemd/system/openvswitch.service.
But avocado use "systemctl restart openvswitch.service".
We can copy /lib/systemd/system/openvswitch-switch.service to /lib/systemd/system/openvswitch.service
service openvswitch start.
systemctl status openvswitch
```

Error:
```
service openvswitch-switch restart
A dependency job for openvswitch-switch.service failed. See 'journalctl -xe' for details.
```
Solution for db.sock:
```
rm -r /usr/var/run
ln -s /run /usr/var
```

Error:
```
/usr/bin/ld: cannot find -luuid: No such file or directory
```
Solution:
```
ln -s /usr/lib64/libuuid.so.1.3.0 /usr/lib64/libuuid.so
```

Error on Altra
```
Reproduced traceback from: /usr/local/lib/python3.10/dist-packages/avocado_vt/test.py:274
Traceback (most recent call last):
  File "/usr/local/lib/python3.10/dist-packages/virttest/error_context.py", line 135, in new_fn
    return fn(*args, **kwargs)
  File "/root/avocado/data/avocado-vt/virttest/test-providers.d/downloads/io-github-autotest-qemu/qemu/tests/migration.py", line 230, in run
    vm.migrate(mig_timeout, mig_protocol, mig_cancel_delay,
  File "/usr/local/lib/python3.10/dist-packages/virttest/error_context.py", line 135, in new_fn
    return fn(*args, **kwargs)
  File "/usr/local/lib/python3.10/dist-packages/virttest/qemu_vm.py", line 4631, in migrate
    clone.create(migration_mode=protocol, mac_source=self,
  File "/usr/local/lib/python3.10/dist-packages/virttest/error_context.py", line 135, in new_fn
    return fn(*args, **kwargs)
  File "/usr/local/lib/python3.10/dist-packages/virttest/qemu_vm.py", line 3450, in create
    raise e
```
Root cause:
```
[qemu output] qemu-system-aarch64: -vnc :0: Failed to find an available port: Address already in use
```
Solution:
```
Use other vnc number,eg 1.
qemu-syst 27125 27129 qemu-syst             root   16u     IPv4            5255373        0t0        TCP *:5900 (LISTEN)
qemu-syst 27324 27354 qemu-syst             root   17u     IPv6            5403990        0t0        TCP *:5901 (LISTEN)
vnc 0 use port 5900,vnc1 use port 5901
```


AmpereOne has the following error, but Ampere Altra uses the same command and the image works fine:
```
sudo ./qemu-system-aarch64 -machine virt -cpu max -accel kvm -bios QEMU_EFI.fd -drive if=none,file=/root/avocado/data/avocado-vt/images/jeos-27-aarch64.qcow2,format=qcow2,id=hd -device virtio-blk-pci,drive=hd -nographic -net user,hostfwd=tcp::2222-:22 -net nic -smp cpus=8 -m 4G

The VM blocks after print:
EFI stub: Booting Linux Kernel...
EFI stub: EFI_RNG_PROTOCOL unavailable, no randomness supplied
EFI stub: Using DTB from configuration table
EFI stub: Exiting boot services and installing virtual address map...
```
How to show more kernel log:
```
Press E in grub
Add earlycon=pl011,mmio,0x09000000 at the tail of "linux /boot/vmlinuz"
Press Ctrl+x

[    0.000000] Booting Linux on physical CPU 0x0                                                                                                                                   
[    0.000000] Linux version 4.13.9-300.fc27.aarch64 (mockbuild@buildvm-aarch64-02.arm.fedoraproject.org) (gcc version 7.2.1 20170915 (Red Hat 7.2.1-2) (GCC)) #1 SMP Mon Oct 23 13:33:18 UTC 2017                                                                                                                                                                    
[    0.000000] Boot CPU: AArch64 Processor [c00fac31]                                                                                                                              
[    0.000000] earlycon: pl11 at MMIO 0x0000000009000000 (options '')                                                                                                              
[    0.000000] bootconsole [pl11] enabled                                                                                                                                          
[    0.000000] efi: Getting EFI parameters from FDT:                                                                                                                               
[    0.000000] efi: EFI v2.70 by EDK II                                                                                                                                            
[    0.000000] efi:  SMBIOS 3.0=0x13bed0000  MEMATTR=0x13a892018  ACPI 2.0=0x138430018                                                                                             
[    0.000000] cma: Reserved 64 MiB at 0x00000000fc000000                                                                                                                          
[    0.000000] ------------[ cut here ]------------                                                                                                                                
[    0.000000] kernel BUG at arch/arm64/mm/mmu.c:154!                                                                                                                              
[    0.000000] Internal error: Oops - BUG: 0 [#1] SMP                                                                                                                              
[    0.000000] Modules linked in:                                                                                                                                                  
[    0.000000] CPU: 0 PID: 0 Comm: swapper Not tainted 4.13.9-300.fc27.aarch64 #1                                                                                                  
[    0.000000] task: ffff0000092d3400 task.stack: ffff0000092c0000                                                                                                                 
[    0.000000] PC is at alloc_init_pud+0x530/0x598                                                                                                                                 
[    0.000000] LR is at alloc_init_pud+0x264/0x598
```


./run-kvm-unit-test.sh
```
RESULTS    : PASS 27 | ERROR 0 | FAIL 0 | SKIP 11 | WARN 0 | INTERRUPT 0 | CANCEL 0
```
Downalod https://nmap.org/dist/nmap-7.94.tar.bz2 and install it.
```
RESULTS    : PASS 33 | ERROR 0 | FAIL 0 | SKIP 5 | WARN 0 | INTERRUPT 0 | CANCEL 0
```


Error:
```
avocado-vt/virttest/test-providers.d/downloads/io-github-autotest-qemu/generic/tests/cfg/unattended_install.cfg:241:            nfs_dir = REPLACE_THIS_WITH_NFS_DIRECTORY
```
Solution:
```
avocado-vt/backends/qemu/cfg/subtests.cfg
            - nfs:
                only Linux
                medium = nfs
                nfs_server = "10.76.*.*"       
                nfs_dir = "/root/Dom/nfs"
Setup nfs server and config nfs_server and nfs_dir.
```

## How to use monitor on qemu.
```
./qemu-system-aarch64 ... -monitor unix:/tmp/qmp-test,server,nowait

Start another shell:
nc -U /tmp/qmp-test 
```

