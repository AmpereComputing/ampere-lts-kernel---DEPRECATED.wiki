# Network
How to use macvtap:
```
https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/docs/macvtap-bridge.md

More details:
https://github.com/cloud-hypervisor/cloud-hypervisor/discussions/5084
```
How does a virtual machine automatically obtain an IP address:
```
test_data/cloud-init/ubuntu/user-data
-        echo -n "@DEFAULT_TCP_LISTENER_MESSAGE" > /dev/tcp/@HOST_IP/@TCP_LISTENER_PORT
+        echo -n "booted" > /dev/tcp/192.168.2.1/8001

The patch comes from test_infra/src/lib.rs:
prepare_cloudinit
  user_data_string.replace("@DEFAULT_TCP_LISTENER_MESSAGE",DEFAULT_TCP_LISTENER_MESSAGE,);
  user_data_string.replace("@TCP_LISTENER_PORT", &network.tcp_listener_port.to_string());

Generate /tmp/ubuntu-cloudinit.img:
./scripts/create-cloud-init.sh

cp /root/workloads/focal-server-cloudimg-arm64-custom-20210929-0.raw /root/ch_files/osdisk.img
target/aarch64-unknown-linux-gnu/release/cloud-hypervisor \
        --api-socket /tmp/ch0 \
        --event-monitor path=/tmp/event.json \
        --cpus boot=4 \
        --memory size=4G,hotplug_method=virtio-mem,hotplug_size=32G \
        --balloon size=0 \
        --kernel /root/workloads/Image \
        --disk path=/root/ch_files/osdisk.img \
        --disk path=/tmp/ubuntu-cloudinit.img,iommu=on \
        --net id=net123,tap=,mac=12:34:56:78:90:ab,ip=192.168.2.1,mask=255.255.255.0 \
        --vsock cid=3,socket=/tmp/vsock \
        --cmdline "console=hvc0 root=/dev/vda1 rw systemd.journald.forward_to_console=1"

Run "nc -l 8001" on host,after receive "booted",I can connect the VM by `ssh cloud@192.168.2.2`

More details:https://github.com/cloud-hypervisor/cloud-hypervisor/discussions/5274
```
Q&A:
```
Q:What does "--net id=net123,tap=,mac=12:34:56:78:90:ab,ip=192.168.2.1,mask=255.255.255.0" mean?
A:We can find id0 in test_data/cloud-init/ubuntu/network-config.
  id0:
    match:
      macaddress: 12:34:56:78:90:ab
    addresses:
    - 192.168.2.2/24
    gateway4: 192.168.2.1
There are also some other ids with different mac and ip addresses.

Cloud-init detects the VM's mac address "12:34:56:78:90:ab" and sets the id0's ip address "192.168.2.2" to VM.

We can find "192.168.2.1" and "aa:16:ea:a7:03:93" after call ifconfig on host.

Please find more details in https://cloudinit.readthedocs.io/en/latest/
```