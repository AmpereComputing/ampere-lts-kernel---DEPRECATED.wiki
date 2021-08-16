## How to enable

1. Enable `CONFIG_ARM_SPE_PMU` in defconfig
2. add `kpti=off` option in kernel cmdline

If everything ok, you will see below log:

```
[   20.235322] arm_spe_pmu arm,spe-v1: probed for CPUs 0-159 [max_record_sz 64, align 64, features 0x17]
```

## Tests

To check if arm spe pmu is enabled, run `sudo perf list | grep -i arm_spe`:

```
  arm_spe_0//                                        [Kernel PMU event]
```

Run:
```
sudo perf record -e arm_spe/ts_enable=1,pa_enable=1/ dd if=/dev/zero of=/dev/null count=10000
sudo perf report --dump-raw-trace
```

Will get:

```
. ... ARM SPE data: size 1910208 bytes
```