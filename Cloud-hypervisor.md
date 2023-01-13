编译cloud-hypervisor:

在arm64服务器上,不需要指定--target=aarch64-unknown-linux-musl

使用cargo build --release 就可以了.

编译完成后:

file target/release/cloud-hypervisor

target/release/cloud-hypervisor: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, BuildID[sha1]=6188673dff9f9a438cc8bbef34eb769fb3d74575, for GNU/Linux 3.7.0, stripped


cloud-hypervisor运行命令:

./target/release/cloud-hypervisor \
          --kernel ../linux-cloud-hypervisor/arch/arm64/boot/Image  \
          --disk path=$ROOTFS path=/tmp/ubuntu-cloudinit.img  \
          --cmdline "console=hvc0 root=/dev/vda1 rw" \
          --cpus boot=4   \
          --memory size=0,shared=on  \
          --memory-zone id=mem0,size=1G,shared=on,host_numa_node=0 \
          --net "tap=,mac=,ip=,mask="



thread 'vmm' panicked at 'called `Result::unwrap()` on an `Err` value: VmCreate(Device or resource busy (os error 16))', vmm/src/vm.rs:863:41
virtualbox已经启动,此处提示设备忙

Error booting VM: VmBoot(DeviceManager(Disk(Os { code: 2, kind: NotFound, message: "No such file or directory" })))

--disk指定的disk找不到


--net "tap=virbr,mac=52:54:00:12:34:56"

Error booting VM: VmBoot(DeviceManager(CreateVirtioNet(OpenTap(TapOpen(ConfigureTap(Os { code: 16, kind: ResourceBusy, message: "Device or resource busy" }))))))

  [7] Couldn't connect to server (Failed to connect to 127.0.0.1 port 4781 after 0 ms: Connection refused); class=Net (12)
config.json 配置代理要用host的IP,而不是127.0.0.1
/root/.docker/config.json

{
 "proxies":
 {
   "default":
   {
     "httpProxy": "socks5://10.0.0.41:4781",
     "httpsProxy": "socks5://10.0.0.41:4781",
     "noProxy": "*.test.example.com,.example2.com,127.0.0.0/8"
   }
 }
}
