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
