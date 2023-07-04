## virtualbox已经启动,此时再启动vm,此处提示设备忙
```
thread 'vmm' panicked at 'called `Result::unwrap()` on an `Err` value: VmCreate(Device or resource busy (os error 16))', vmm/src/vm.rs:863:41
```

## 启动vm里的--disk所指定的文件不存在时报错:
```
Error booting VM: VmBoot(DeviceManager(Disk(Os { code: 2, kind: NotFound, message: "No such file or directory" })))
```

## VM netowrk,参考
```
https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/docs/macvtap-bridge.md
```


以下方法仅能在x86平台上验证pass,命令./ch-remote --api-socket=/tmp/ch-socket3 add-net tap=chtap1无法在arm VM上生成ens5.
另外,之前的命令中有一条brctl stp br0 on,导致交换机的端口直接关闭,任何设备接入该端口都没有网络连接,慎用.
```
sudo ./cloud-hypervisor \
        --kernel ./hypervisor-fw \
        --console off \
        --serial tty \
        --disk path=./focal-server-cloudimg-amd64.raw \
        --cmdline "root=/dev/vda1 console=hvc0" \
        --cpus boot=4 \
        --memory size=1024M \
        --api-socket=/tmp/ch-socket3

#Create chtap1 on host and create ens5 on VM
sudo ./ch-remote --api-socket=/tmp/ch-socket3 add-net tap=chtap1         

## in the host machine
sudo brctl addbr br0             #add bridge
sudo brctl addif br0 eno2        #add an interface to bridge
sudo ifconfig eno2 0 up          #The Ethernet physical interface becomes a logical port on the network bridge 
                                 #and a part of the logical bridge device, so the IP address is no longer required. Release these IP addresses
sudo dhclient br0                #get IP
route -n
sudo ip link set dev chtap1 up   #enable chtap1
sudo brctl addif br0 chtap1      #add another interface to bridge
sudo iptables -P FORWARD ACCEPT  #it is needed to connect to internet

## in the guest
sudo ip link set dev ens3 up
sudo dhclient ens3 # (or set static ip using this command:  sudo ip addr add ***.***.***.***/24 dev ens3)
```

## Proxy配置
```
[7] Couldn't connect to server (Failed to connect to 127.0.0.1 port 4781 after 0 ms: Connection refused); class=Net (12)
```
config.json 配置代理要用host的IP,而不是127.0.0.1

/root/.docker/config.json
```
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
```

## 重启网卡
```
ifconfig eno2 0
``` 
会把eno2关闭,下次再打开,输入ifconfig eno2 up但此时没有获取IP,需要再执行dhclient eno2

## wget不支持socks5代理
```
wget --quiet
``` 
该命令除了不打印下载过程,连报错也不打印,把quiet删了后才打印出error:
```
Error parsing proxy URL socks5://10.0.0.41:4781: Unsupported scheme 'socks5'.
```

## wget配置http代理
```
Error parsing proxy URL socks5://10.0.0.41:4781: Unsupported scheme 'socks5'.
```
把/root/.docker/config.json里的socks5://10.0.0.41:4781换成 http://10.0.0.41:4780 就好了

## MSHV
```
cargo build --no-default-features --features kvm,mshv --all --release --target aarch64-unknown-linux-gnu
use of undeclared crate or module `mshv`
```
mshv是微软贡献 Linux 内核代码，可运行多个 Windows

mshv: 增加对检测嵌套的 hypervisor 的支持

hv, mshv : 改变嵌套 root 分区的中断向量

## boot_time
```
Test 'boot_time_ms' running .. (control: test_timeout = 2s, test_iterations = 10, overrides: )

thread '<unnamed>' panicked at 'called `Result::unwrap()` on an `Err` value: Os { code: 2, kind: NotFound, message: "No such file or directory" }', test_infra/src/lib.rs:1232:18
```
See [Performance-Metrics](https://github.com/AmpereComputing/ampere-lts-kernel/wiki/Cloud-Hypervisor-Performance-Metrics#1)
## uart error
启动vm命令:
```
sudo ./target/release/cloud-hypervisor \
          --kernel ../linux-cloud-hypervisor/arch/arm64/boot/Image  \
          --disk path=$ROOTFS --disk path=/tmp/ubuntu-cloudinit.img  \
          --cmdline "console=hvc0 root=/dev/vda1 rw" \
          --cpus boot=4   \
          --memory size=0,shared=on  \
          --memory-zone id=mem0,size=1G,shared=on,host_numa_node=0 \
          --net "tap=,mac=,ip=,mask=" \
          --serial tty \
          --console off
```
vm启动几秒就卡住
```
[    1.200267] EXT4-fs (vda1): re-mounted. Opts: (null). Quota mode: disabled.
[    1.888490] squashfs: SQUASHFS error: Xattrs in filesystem, these will be ignored
[    1.890036] unable to read xattr id index table
or
[    0.001761] Console: colour dummy device 80x25
[    0.002461] printk: console [tty0] enabled
[    0.003070] printk: bootconsole [pl11] disabled
cloud-hypervisor: 698.505152ms: <vcpu2> WARN:devices/src/legacy/uart_pl011.rs:358 -- [Debug I/O port: Kernel code: 0x41] 0.695055 seconds
```
此时VM仍在正常工作，只是console里不打印了。

通过ssh可以登录VM。

以下是几种不同配置的不同效果：
```
--kernel Image --cmdline "console=ttyAMA0" --serial tty --console off  只能通过ssh登录，在ssh中echo 111 > /dev/ttyAMA0，VM显示111
--kernel Image --cmdline "console=ttyAMA0" --serial pty --console off  只能通过ssh登录，在ssh中echo 111 > /dev/ttyAMA0，VM中没有反应
--kernel CLOUDHV_EFI.fd --serial tty --console off                     有开机log，有Press ESCAPE for boot options，有login prompt
--kernel Image --cmdline "console=hvc0"                                有开机log，有login prompt
--kernel Image --cmdline "console=ttyAMA0"                             无开机log，有login prompt
```
如果不指定--console，其默认值为tty