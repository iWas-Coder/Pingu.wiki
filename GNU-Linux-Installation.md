# GNU/Linux

## Table of Contents
1. [GNU/Linux Installation](#gnu-linux-installation)

## GNU/Linux Installation

### Table of Contents
1. [Disks Preparation](#disks-preparation)
2. [Partition Mounting](#partition-mounting)
3. [Pingu Repository](#pingu-repository)
4. [Stage 3 Tarball](#stage-3-tarball)
5. [make.conf](#makeconf)
6. [Chrooting](#chrooting)
7. [Portage Configuration](#portage-configuration)

### Disks preparation
```bash
for disk in nvme0n1 nvme1n1; do
  dd if=/dev/zero of=/dev/"$disk" bs=1M status=progress
done
```
```bash
lsblk
cfdisk /dev/nvme0n1
```
| Partition | Label | Size | Type             | Mountpoint |
|-----------|-------|------|------------------|------------|
| nvme0n1p1 | EFI   | 128M | EFI System       | /boot/EFI  |
| nvme0n1p2 | BOOT  | 896M | Linux filesystem | /boot      |
| nvme0n1p3 | SYS   | REST | Linux filesystem | /          |

| Partition | Label | Size | Type             | Mountpoint |
|-----------|-------|------|------------------|------------|
| nvme1n1p1 | DATA  | ALL  | Linux filesystem | $HOME/data |

```bash
mkfs.fat -F 32 -n EFI /dev/nvme0n1p1
mkfs.ext4 -L BOOT /dev/nvme0n1p2
mkfs.ext4 -L SYS /dev/nvme0n1p3
mkfs.ext4 -L DATA /dev/nvme1n1p1
```
### Partition mounting
```bash
mount --mkdir -L SYS /mnt/pingu && cd $_
mount --mkdir -L BOOT /mnt/pingu/boot
mount --mkdir -L EFI /mnt/pingu/boot/EFI
```
### Pingu repository
```bash
git clone https://github.com/iwas-coder/pingu pingu-repo
```
### Stage 3 tarball
```bash
URL=https://bouncer.gentoo.org/fetch/root/all/releases/amd64/autobuilds

curl -sL "$URL/latest-stage3-amd64-desktop-openrc.txt" \
  | grep -v '#'                                        \
  | awk '{print $1}'                                   \
  | { read pkg; wget "$URL/$pkg"; }
```
```bash
tar -xpvf stage3-*.tar.xz --xattrs-include='*.*' --numeric-owner
```
### make.conf
```bash
cp /mnt/pingu/pingu-repo/portage/make.conf etc/portage/make.conf
```
### Chrooting
```bash
mkdir -p /mnt/pingu/etc/portage/repos.conf
cp /mnt/pingu/usr/share/portage/config/repos.conf /mnt/pingu/etc/portage/repos.conf/gentoo.conf
```
```bash
cp -L /etc/resolv.conf /mnt/pingu/etc
```
```
mount -t proc /proc /mnt/pingu/proc
```
```bash
mount -R /sys /mnt/pingu/sys
mount --make-rslave /mnt/pingu/sys
```
```bash
mount -R /dev /mnt/pingu/dev
mount --make-rslave /mnt/pingu/dev
```
```bash
mount -B /run /mnt/pingu/run
mount --make-slave /mnt/pingu/run
```
```bash
test -L /dev/shm && rm /dev/shm && mkdir /dev/shm
mount -t tmpfs --options nosuid,nodev,noexec shm /dev/shm
chmod 1777 /dev/shm /run/shm
```
```bash
chroot /mnt/pingu /bin/bash
source /etc/profile
export PS1="(chroot) $PS1"
```
### Portage Configuration
```bash
emerge-webrsync
emerge -v --sync
```
```bash
eselect profile list
eselect profile set <N>(default/linux/amd64/*/desktop)
```