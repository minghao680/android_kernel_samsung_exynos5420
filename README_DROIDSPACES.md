# Exynos 5420 (`klimtlte` / SM-T705C) DroidSpaces Kernel

Linux `3.4.113` kernel fork based on [`exynos5420/android_kernel_samsung_exynos5420`](https://github.com/exynos5420/android_kernel_samsung_exynos5420) (`lineage-18.1`), configured and patched for **DroidSpaces** Linux containers on **Samsung Galaxy Tab S 8.4 LTE (`SM-T705C` / `klimtlte`)** running LineageOS 17.1 (Android 10, Mali-T628 R15P0).

## Kernel Changes

1. **`kernel/pid_namespace.c`**
   - Allow `capable(CAP_SYS_ADMIN)` in `pidns_install()` when `USER_NS` is disabled.
   - Implement `pidns_inum()` in `pidns_operations` (fixes a NULL pointer kernel panic when inspecting `/proc/<pid>/ns/pid`).
2. **`kernel/sched/fair.c`**
   - Include `<linux/ratelimit.h>` required when `CONFIG_CFS_BANDWIDTH` is enabled.
3. **`net/netfilter/xt_qtaguid.c`**
   - Avoid `dev_get_stats()` dereference in `iface_stat_fmt_proc_read()` inside network namespaces (DroidSpaces non-GKI fix).
4. **`arch/arm/configs/klimtlte_droidspaces_defconfig`**
   - `LOCALVERSION="-Deathly-1.0-DroidSpaces"`
   - Enables `NAMESPACES`, `UTS_NS`, `IPC_NS`, `PID_NS`, `NET_NS` (with `USER_NS` disabled)
   - Enables `SYSVIPC`, `POSIX_MQUEUE`, `SECCOMP_FILTER`, `CFS_BANDWIDTH`, `CGROUP_DEVICE`, `CGROUP_FREEZER`, `CGROUP_CPUACCT`, `CGROUP_MEM_RES_CTLR`
   - Enables `DEVTMPFS` (`DEVTMPFS_MOUNT` disabled), `BLK_DEV_LOOP`, `FUSE_FS`, `TUN`, `VETH`, `BRIDGE`, `BRIDGE_NETFILTER`, `MACVLAN`, `IP_NF_TARGET_MASQUERADE`, `NETFILTER_XT_MATCH_ADDRTYPE`
   - Disables `ANDROID_PARANOID_NETWORK`

Verified on `SM-T705C` with 32-bit `armhf` Droidspaces v7.5.0: **10/10 `[MUST HAVE]`** checks passing.

## Build Locally

```bash
export ARCH=arm
export SUBARCH=arm
export CROSS_COMPILE=/path/to/arm-linux-androideabi-4.9/bin/arm-linux-androideabi-
export HOSTCFLAGS="-fcommon -Wno-error=implicit-function-declaration -Wno-error=incompatible-pointer-types"

make HOSTCFLAGS="$HOSTCFLAGS" klimtlte_droidspaces_defconfig
make -j"$(nproc)" HOSTCFLAGS="$HOSTCFLAGS" zImage
```

Output: `arch/arm/boot/zImage`

> [!NOTE]
> When manually repacking a Samsung `boot.img` for `SM-T705C` (`klimtlte`), keep total image size `<= 8 MiB` (`8,388,608` bytes), `pagesize=2048`, `kernel_addr=0x10008000`, and append the 16-byte `SEANDROIDENFORCE` trailer. The CI-generated AnyKernel3 zip handles flashing onto the existing `BOOT` ramdisk in TWRP.

## GitHub Actions CI

`.github/workflows/build-kernel.yml` runs on pushes/PRs to `lineage-18.1-droidspaces`, `v*` tags, and manual `workflow_dispatch`, producing:
- `zImage`
- `kernel.config`
- `klimtlte-droidspaces-<sha>.zip` (AnyKernel3 flashable zip)
- `SHA256SUMS.txt`
