# Lenovo ideapad 530S-14IKB — Linux Stability Fixes

## Hardware

| Component | Detail |
|-----------|--------|
| Model | Lenovo ideapad 530S-14IKB (81EU) |
| BIOS | 7PCN46WW (2020-11-26) |
| CPU | Intel i5-8250U (Kaby Lake R) |
| RAM | 8 GB |
| NVMe | SK hynix PC401 256GB (`1c5c:1527`) |
| GPU | Intel UHD 620 + NVIDIA MX150 (disabled) |
| OS | Arch Linux (LTS kernel 6.18) |

---

## Issue 1: NVMe Controller Hangs (ROOT CAUSE)

### Symptom
- Hard system crashes with zero log output
- Filesystem corruption on `/`, `/home`, `/boot`
- Kernel and GRUB binaries getting corrupted
- `system.journal corrupted or uncleanly shut down` on every boot
- MongoDB WiredTiger crashing with `SIGSEGV` in `__wt_checksum_hw`

### Root Cause
The SK hynix PC401 NVMe drive is known to have issues with **APST** (Autonomous Power State Transitions) and **PCIe ASPM L1.2** deep power saving on Linux. The drive enters a low-power state and **fails to wake up**, causing:
- NVMe controller timeout → I/O hang → kernel panic / silent crash
- Dirty filesystems left on every crash
- Data corrupted on disk because writes never complete

The dmesg warning `nvme nvme0: using unchecked data buffer` is a related firmware incompatibility.

### Fix

**`/etc/modprobe.d/nvme-apst.conf`:**
```
options nvme_core default_ps_max_latency_us=0
```

**Kernel cmdline** (`/etc/default/grub` `GRUB_CMDLINE_LINUX`):
```
nvme_core.default_ps_max_latency_us=0 pcie_aspm=off
```

- `default_ps_max_latency_us=0` — completely disables NVMe APST
- `pcie_aspm=off` — disables PCIe Active State Power Management (stops L1.2)

Regenerate GRUB config and initramfs:
```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
sudo mkinitcpio -P
```

---

## Issue 2: Shutdown Cascade Failure

### Symptom
```
[FAILED] Failed to start Generate shutdown-ramfs.
[FAILED] Failed unmounting /boot.
[FAILED] Failed unmounting /home.
[FAILED] Failed unmounting /tmp.
[FAILED] Failed deactivating swap.
[FAILED] Failed to execute shutdown binary.
```

### Root Cause
The `mkinitcpio-generate-shutdown-ramfs.service` runs during shutdown to build a minimal initramfs at `/run/initramfs/`. It was failing (likely due to `ProtectSystem=strict` sandboxing or missing mkinitcpio hooks), so no shutdown binary was generated. systemd couldn't pivot root for clean unmounting, causing all mounts and swap to fail to unmount.

### Fix

**Add `shutdown` hook to `/etc/mkinitcpio.conf`:**
```bash
HOOKS=(base systemd autodetect microcode modconf kms keyboard sd-vconsole block filesystems shutdown fsck)
```

**Mask the broken service:**
```bash
sudo systemctl mask mkinitcpio-generate-shutdown-ramfs.service
```

**Rebuild initramfs:**
```bash
sudo mkinitcpio -P
```

The `shutdown` hook embeds the shutdown binary directly into the initramfs at build time, bypassing the runtime service entirely.

---

## Issue 3: Docker MongoDB Crash Loop

### Symptom
- `maxter_mongodb_dev` container restarting every 60 seconds
- Exit code 139 (SIGSEGV) at `__wt_checksum_hw` in WiredTiger
- Core dumps filling `/var/lib/systemd/coredump`

### Root Cause
Repeated unclean shutdowns (from the NVMe hangs) corrupted MongoDB's WiredTiger data files. On startup, WiredTiger recovered the journal and hit corrupted pages, causing a segmentation fault.

### Fix
Removed Docker entirely (containers were inactive for months anyway):
```bash
docker stop $(docker ps -aq)
docker rm $(docker ps -aq)
docker volume rm $(docker volume ls -q)
docker system prune -af --volumes
sudo pacman -Rns docker docker-compose
sudo rm -rf /var/lib/docker /etc/docker
```

---

## Issue 4: Swap Fragmentation

### Symptom
```
[FAILED] Failed deactivating swap /dev/disk/by-diskseq/2.
[FAILED] Failed deactivating swap Compressed Swap on /dev/zram0.
[FAILED] Failed deactivating swap /swapfile.
```

### Root Cause
Three swap devices (zram 6.5GB + swapfile 12GB) complicated shutdown deactivation.

### Fix
Consolidated to a single 19GB swapfile, removed zram:
```bash
sudo swapoff /dev/zram0
sudo rm -f /etc/systemd/zram-generator.conf
sudo swapoff /swapfile
sudo rm /swapfile
sudo fallocate -l 19G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

`/etc/fstab` already had:
```
/swapfile none swap sw 0 0
```

---

## Issue 5: Filesystem Corruption From Unclean Shutdowns

### Symptom
- `system.journal corrupted or uncleanly shut down` on boot
- MongoDB WiredTiger detecting unclean shutdown

### Fix
Forced a full filesystem check on next boot to repair any accumulated damage:
```bash
# In /etc/default/grub GRUB_CMDLINE_LINUX_DEFAULT:
fsck.mode=force
```
Remove this after a few clean boots to avoid slow startups.

---

## Issue 6: DBus Service Duplicates

### Symptom
```
Ignoring duplicate name 'org.freedesktop.FileManager1' in service file
Ignoring duplicate name 'org.freedesktop.Notifications' in service file
```

### Root Cause
Multiple packages providing the same DBus interface:
- **FileManager1**: dolphin, nautilus, thunar all installed (normal, harmless)
- **Notifications**: both dunst and swaync installed (conflict)

### Fix
Disabled dunst DBus service (swaync was the active notification daemon):
```bash
sudo mv /usr/share/dbus-1/services/org.knopwob.dunst.service \
        /usr/share/dbus-1/services/org.knopwob.dunst.service.disabled
```

---

## Issue 7: Executable udev Rules & Autostart Files

### Symptom
```
Configuration file /etc/udev/rules.d/50-android.rules is marked executable.
Configuration file /etc/udev/rules.d/51-edl.rules is marked executable.
Configuration file /home/mrhell/.config/autostart/jetbrains-toolbox.desktop is marked executable.
```

### Fix
```bash
sudo chmod -x /etc/udev/rules.d/50-android.rules \
              /etc/udev/rules.d/51-edl.rules \
              /home/mrhell/.config/autostart/jetbrains-toolbox.desktop
```

---

## Issue 8: Missing Wireless Regulatory Database

### Symptom
```
faux_driver regulatory: Direct firmware load for regulatory.db failed with error -2
cfg80211: failed to load regulatory.db
```

### Fix
```bash
sudo pacman -S wireless-regdb
```

---

## Issue 9: Corrupted System Journals

### Symptom
```
File /var/log/journal/.../system.journal corrupted or uncleanly shut down
File /var/log/journal/.../user-1000.journal corrupted or uncleanly shut down
```

### Root Cause
Accumulated unclean shutdowns from NVMe crashes corrupted old journal files.

### Fix
```bash
sudo journalctl --rotate
sudo journalctl --vacuum-size=200M
```

---

## Issue 10: lm_sensors BUS_MODULES Warning

### Symptom
```
lm_sensors.service: Referenced but unset environment variable evaluates to an empty string: BUS_MODULES
```

### Fix
Add empty definition to `/etc/conf.d/lm_sensors`:
```bash
echo 'BUS_MODULES=""' | sudo tee -a /etc/conf.d/lm_sensors
```

---

## Issue 11: ACPI/PS2/HPET Firmware Warnings

### Symptom
```
[Firmware Bug]: TSC ADJUST: CPU0: ... force to 0
hpet_acpi_add: no address or irqs in _CRS
i8042: PNP: PS/2 appears to have AUX port disabled
```

### Root Cause
Lenovo BIOS firmware bugs. These are harmless but fill kernel log with noise.

### Fix
Added kernel parameters to `/etc/default/grub` `GRUB_CMDLINE_LINUX`:
```
i8042.nopnp hpet=disable
```
The TSC firmware bug is handled by the kernel automatically (already logged as "fixing all errors").

---

## Final Kernel Cmdline

```
zswap.enabled=0 rootfstype=ext4 nvme_core.default_ps_max_latency_us=0 pcie_aspm=off i8042.nopnp hpet=disable
```

---

## Verification Commands

```bash
# Check NVMe APST is disabled
cat /sys/module/nvme_core/parameters/default_ps_max_latency_us
# Should output: 0

# Check swap
swapon --show

# Check no failed units
systemctl --failed

# Check initramfs hooks
grep "^HOOKS=" /etc/mkinitcpio.conf

# Check kernel cmdline
cat /proc/cmdline
```

---

## References

- [Arch Wiki: NVMe Power Management](https://wiki.archlinux.org/title/Solid_state_drive/NVMe#Power_management)
- [SK hynix PC401 Linux APST bug reports](https://bugzilla.kernel.org/show_bug.cgi?id=202665)
- [mkinitcpio shutdown hook](https://wiki.archlinux.org/title/Mkinitcpio#Common_hooks)
