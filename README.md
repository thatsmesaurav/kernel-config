# kernel-config

Gentoo `gentoo-sources` kernel config for a Lenovo Yoga Slim 7x
(Snapdragon X Elite, x1e80100, `LENOVO/83ED`), aarch64.

One tag per kernel version. Compare with `git diff 7.3.3 7.3.4 -- defconfig`.

## Layout

| Path | What |
|---|---|
| `defconfig` | `make savedefconfig` output. The file to read and diff. |
| `config` | Full `.config`. Restore with `cp config /usr/src/linux/.config && make olddefconfig`. |
| `boot/grub.default` | `/etc/default/grub` (cmdline lives here) |
| `boot/dracut.conf.d/` | firmware + early drivers for the initramfs |
| `boot/local.d/` | OpenRC boot script that blocks aosd sleep |
| `boot/postinst.d/` | copies the yoga-slim7x DTB into `/boot/dtbs` after install |
| `patches/` | user patches for gentoo-sources, see Patches below |
| `scripts/kernel-update.sh` | build + install the tree you're in, snapshot, commit, tag, push |
| `scripts/snapshot.sh` | refresh everything above from the live system |
| `scripts/kernel-debug-config.sh` | enables lockup detectors / pstore / GPU crash state |

## Updating

New kernel, as root:

```sh
emerge -uDN @world            # new gentoo-sources lands in its own /usr/src dir
eselect kernel set linux-X.Y.Z-gentoo
cd /usr/src/linux
kernel-update   # symlink in /usr/local/sbin -> /home/saurav/workspace/kernel-config/scripts/kernel-update.sh
```

It refuses to run unless `/usr/src/linux` points at the tree (the DTB hook copies
from it). Then it seeds `.config` from this repo if the tree has none, lists new
symbols and asks before taking their defaults (`-y` skips the prompt), builds, runs
`modules_install` and `make install` (dracut, grub, DTB hook), and commits, tags and
pushes the result as the repo owner.

To snapshot without building: `scripts/snapshot.sh`, then commit and tag yourself.

The script runs kconfig's `conf` directly with srctree pointed at the root-owned
tree, so it needs no root and writes nothing into `/usr/src`.

## Why the odd bits

Cmdline (`boot/grub.default`):

- `clk_ignore_unused pd_ignore_unused`: needed for boot and the video codec.
  Without them, unused-clock/PD cleanup kills things firmware left running.
- `efi=noruntime`: TODO, reason not recorded (presumably flaky EFI runtime services on X1E).
- `sbsa_gwdt.timeout=60`, `reserve_mem=…:oops`, `ramoops.*`,
  `panic_on_rcu_stall=1`, `log_buf_len=16M`: diagnostics for the silent
  hang/reset (GMU stops answering GX_BW_PERF_VOTE → GPU hang → SoC reset).
  Panics land in pstore (`/sys/fs/pstore/`) and survive the reset.
- `cma=128M`: TODO, reason not recorded.

Elsewhere:

- `typec_displayport` is no longer blacklisted (dropped 2026-11-14; the Belkin
  dock runs over a USB2-only cable, so no alt-mode is possible). On a SuperSpeed
  cable, UCSI enters DP alt-mode and the dock's USB disappears. Fix:
  `echo 'blacklist typec_displayport' > /etc/modprobe.d/no-typec-dp.conf`, then rerun dracut.
- dracut firmware list: the GPU (`gen70500_*`), BT, ath12k and board firmware
  must be in the initramfs or those devices probe without firmware.

## Patches

`patches/` holds mainline 7.5 backports for 7.4.x. Portage applies them from
`/etc/portage/patches/sys-kernel/gentoo-sources/` on every emerge; never hand-apply
to `/usr/src`, where a re-emerge silently drops them.

| Patches | Mainline | Why |
|---|---|---|
| 0001-0006 | `c7bef0a5cc4d` `83c3e3e71bc0` `d664dba6751f` `43e75e5c03b3` `09ddeb76eb7e` `0d5461dd40f0` | Bind a driver to the GMU so gcc/gpucc reach sync_state. 0003 has context adjusted for 7.4. |
| 0007-0008 | `40c3cd53e18f` `4c89f7ffa618` | Make QCE buildable, power management only, so the interconnects reach sync_state. Needs `CONFIG_CRYPTO_DEV_QCE=m`. Tagged for stable. |
| 0009 | `347e02073b08` | Internal mic capture (broken since 7.3). |
| 0010 | `a88cf7414990` | Make the `prevent_aoss_sleep` debugfs switch work. Used by `boot/local.d/aoss-no-deep.start`. |

Install, as root:

```sh
mkdir -p /etc/portage/patches/sys-kernel/gentoo-sources
cp /home/saurav/workspace/kernel-config/patches/*.patch /etc/portage/patches/sys-kernel/gentoo-sources/
```

The directory applies to every gentoo-sources version. If a 7.4.x emerge fails on a
patch, check whether that release already includes it, then delete it from both places.
Delete all of them before moving to 7.5.

## Deep sleep

Reaching cxsd/ddr in suspend needs all of: patches 0001-0008, `CONFIG_HOTPLUG_PCI_PCIE=y`
(otherwise the PCIe root ports are barred from D3), and `sys-kernel/x1e-adsp-pwr-lmts`
from the local overlay (`emerge @module-rebuild` after each new kernel version).

In aosd, the deepest state, the machine hard-reset about an hour after boot. So
`/etc/local.d/aoss-no-deep.start` blocks aosd only. Expected after a suspend:
cxsd and ddr counts go up, aosd stays 0. Keep the script on 7.5 too.

## History

Starts at 7.3.4 (2026-11-14). Earlier kernels deliberately not tracked.
