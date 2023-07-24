```
./qemu-system-aarch64 -nographic -machine virt -cpu host -accel kvm -bios QEMU_EFI.fd -net user,hostfwd=tcp::2222-:22 -net nic -smp cpus=8 -m 4G -net nic -net user,hostfwd=tcp::10021-:22 -drive if=none,file=/root/avocado/data/avocado-vt/images/debian-9.4.0-aarch64_test.qcow2,format=qcow2,id=hd1 -device virtio-blk-pci,drive=hd1,bootindex=0 -drive if=none,file=cloudinit,format=raw,id=hd10 -device virtio-blk-pci,drive=hd10,bootindex=10

ssh debian@127.0.0.1 -p 10021

VM stucks.
```

## AmpereOne 
07.24
```
git clone https://gitlab.com/qemu-project/qemu.git code
pushd code
./configure --target-list=aarch64-softmmu --enable-trace-backends=log --enable-debug --enable-debug-info --enable-vnc --disable-lzo --disable-snappy --disable-docs --disable-werror
make -j100
popd

mkdir bin
cd bin
cp ../code/aarch64-softmmu/qemu-system-aarch64 .

Copy some files for qemu from other server.

ls
cloudinit  debian-12-nocloud-arm64-20230711-1438_bk.qcow2  debian-12-nocloud-arm64-20230711-1438.qcow2  efi-virtio.rom  en-us  Image  QEMU_EFI.fd  qemu-system-aarch64  run.sh

./run.sh
+ cp debian-12-nocloud-arm64-20230711-1438_bk.qcow2 debian-12-nocloud-arm64-20230711-1438.qcow2
+ DISKFILE=debian-12-nocloud-arm64-20230711-1438.qcow2
+ DISK0_CFG='-drive if=none,file=debian-12-nocloud-arm64-20230711-1438.qcow2,format=qcow2,id=hd1 -device virtio-blk-pci,drive=hd1,bootindex=0'
+ DISK10_CFG='-drive if=none,file=cloudinit,format=raw,id=hd10 -device virtio-blk-pci,drive=hd10,bootindex=10'
+ ./qemu-system-aarch64 -nographic -machine virt -cpu host -bios QEMU_EFI.fd -smp cpus=8 -m 4G -net nic -net user,hostfwd=tcp::2222-:22 -enable-kvm -drive if=none,file=debian-12-nocloud-arm64-20230711-1438.qcow2,format=qcow2,id=hd1 -device virtio-blk-pci,drive=hd1,bootindex=0 -drive if=none,file=cloudinit,format=raw,id=hd10 -device virtio-blk-pci,drive=hd10,bootindex=10
qemu-system-aarch64: PMU: KVM_SET_DEVICE_ATTR: Invalid argument
qemu-system-aarch64: failed to set irq for PMU
./run.sh: line 22: 18000 Aborted                 (core dumped) ./qemu-system-aarch64 -nographic -machine virt -cpu host -bios QEMU_EFI.fd -smp cpus=8 -m 4G -net nic -net user,hostfwd=tcp::2222-:22 -enable-kvm "${KERNEL_CFG[@]}" $DISK0_CFG $DISK10_CFG
```