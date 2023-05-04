## virtualbox已经启动,此时再启动vm,此处提示设备忙
```
thread 'vmm' panicked at 'called `Result::unwrap()` on an `Err` value: VmCreate(Device or resource busy (os error 16))', vmm/src/vm.rs:863:41
```

## 启动vm里的--disk所指定的文件不存在时报错:
```
Error booting VM: VmBoot(DeviceManager(Disk(Os { code: 2, kind: NotFound, message: "No such file or directory" })))
```

## VM netowrk还没有调通,参考
```
https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/docs/macvtap-bridge.md
```
在启动vm时使用--net "tap=virbr,mac=52:54:00:12:34:56",
```
Error booting VM: VmBoot(DeviceManager(CreateVirtioNet(OpenTap(TapOpen(ConfigureTap(Os { code: 16, kind: ResourceBusy, message: "Device or resource busy" }))))))
```
使用--net fd=3,mac=$mac 3<>$"$tapdevice"
```
Error booting VM: VmBoot(DeviceManager(CreateVirtioNet(TapError(IoctlError(2147767506, Os { code: 25, kind: Uncategorized, message: "Inappropriate ioctl for device" })))))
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
把脚本改成cargo build --all --release --target $BUILD_TARGET

成功了几个测试,但还是失败了
```
 Test 'boot_time_ms' running .. (control: test_timeout = 2s, test_iterations = 10, overrides: )                                                                                                                     
 Test 'boot_time_ms' .. ok: mean = 413.76223999999996, std_dev = 28.015316271611148                                                                                                                                 
 Test 'boot_time_pmem_ms' running .. (control: test_timeout = 2s, test_iterations = 10, overrides: )                                                                                                                
 Test 'boot_time_pmem_ms' .. ok: mean = 18.412709999999997, std_dev = 0.21074413135364106                                                                                                                           
 Test 'boot_time_16_vcpus_ms' running .. (control: test_timeout = 2s, test_iterations = 10, overrides: )                                                                                                            
 Test 'boot_time_16_vcpus_ms' .. ok: mean = 749.25443, std_dev = 144.4245624768658                        
 Test 'boot_time_16_vcpus_pmem_ms' running .. (control: test_timeout = 2s, test_iterations = 10, overrides: )
 thread '<unnamed>' panicked at 'assertion failed: `(left == right)`                                                                                                                                                
   left: `1`,                                                                                                                                                                                                        
 right: `2`: Expecting two matching lines for 'Debug I/O port: Kernel code'', performance-metrics/src/performance_tests.rs:176:9
 stack backtrace:                                                                                         
 note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
```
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
通过kill进程的方式停止vm,可以打印以下错误:
```
VMM thread exited with error: Error shutting down VMM: SetTerminalCanon(Error(5))
thread 'main' panicked at 'called `Result::unwrap()` on an `Err` value: Error(5)', src/main.rs:594:50
```
相关代码如下:
```
 589     // SAFETY: trivially safe
 590     let on_tty = unsafe { libc::isatty(libc::STDIN_FILENO) } != 0;
 591     if on_tty {
 592         // Don't forget to set the terminal in canonical mode
 593         // before to exit.
 594         std::io::stdin().lock().set_canon_mode().unwrap();
 595     }
```