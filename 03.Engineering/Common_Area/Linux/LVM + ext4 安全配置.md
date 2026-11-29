---
tags:
  - type/note
  - Linux
  - LVM
  - ext4
  - 磁盘管理
created: 2026-11-29
updated: 2026-11-29
status: done
source: 98.Raw/2026-11-29-lvm-ext4-安全配置.md
---
# LVM + ext4 安全配置

已经用 LVM + ext4 时的布局与运维要点。核心三件事：**留空闲、顺序对、有快照**。

## 先看现状

```bash
sudo pvs        # 物理卷
sudo vgs        # 卷组，重点看 VFree
sudo lvs        # 逻辑卷
df -h           # 使用率
```

## 目标布局

```
/dev/sda
├─ sda1   EFI 1G          /boot/efi   vfat
├─ sda2   /boot 1G        ext4        ← 放 LVM 外面
└─ sda3   LVM PV（其余约 117G）
      └─ vg0
         ├─ root LV  40–45G   /       ext4
         ├─ home LV  55–60G   /home   ext4
         ├─ swap LV  8G       swap
         └─ 空闲      ~8–10G           ← 预留池
```

## 三条原则

### 1. VG 留 10–15% 空闲

不要全部分给 LV。扩 `/` 或 `/home` 时直接从池子拿，不用缩别的 LV（缩是唯一有真实数据风险的操作用）。快照也从池子要空间。

### 2. 扩/缩顺序

| 操作 | 正确顺序 | 省心版 |
|---|---|---|
| **扩** | `lvextend` → `resize2fs` | `sudo lvextend -r -L +10G /dev/vg0/root`（在线） |
| **缩** | 卸载 → `e2fsck -f` → `resize2fs` → `lvreduce` | 见下 |

缩（ext4 不支持在线缩）：

```bash
sudo umount /home
sudo e2fsck -f /dev/vg0/home
sudo resize2fs /dev/vg0/home 50G     # 先缩文件系统
sudo lvreduce -L 50G /dev/vg0/home   # 再缩 LV
sudo mount /home
```

顺序反了（先 `lvreduce`）→ 文件系统比 LV 大，直接坏。

### 3. 变更前打快照

```bash
sudo lvcreate -L 10G -s -n root_before_upgrade /dev/vg0/root
sudo lvconvert --merge /dev/vg0/root_before_upgrade   # 回滚
```

快照空间要够装变更量；COW 会拖慢写入，用完 `lvremove`；**快照不是备份**（同盘同 VG）。

## 基础配置

**fstab 用 `/dev/vg0/xxx`**：

```
/dev/vg0/root  /      ext4  noatime,errors=remount-ro  0 1
/dev/vg0/home  /home  ext4  noatime                    0 2
/dev/vg0/swap  none   swap  sw                          0 0
```

**TRIM 用定时器**（别用 `discard` 挂载选项）：

```bash
sudo systemctl enable --now fstrim.timer
```

`/etc/lvm/lvm.conf` 设 `issue_discards = 1`，删除时也发 TRIM。

**备份 LVM 元数据**：`/etc/lvm/backup/` 每次变更自动生成，纳入 restic 备份；坏了用 `vgcfgrestore` 恢复。

**确认 initramfs 有 LVM 模块**：

```bash
lsinitramfs /boot/initrd.img-$(uname -r) | grep -i lvm
# 没有则：sudo update-initramfs -u
```

**每月看**：`sudo vgs`、`df -h`、`sudo lvs -o +devices`。

## 三个坑

| 坑 | 后果 | 避免 |
|---|---|---|
| 先 `lvreduce` 后缩 fs | 文件系统损坏 | 先 `resize2fs` 再 `lvreduce`，或用 `-r` |
| 用 **thin pool** | 空间超卖、元数据满时整池只读 | 个人机器用 **thick**（默认） |
| `/boot` 放 LVM 里 | 老 GRUB 读不到，起不来 | `/boot` 单独 ext4 分区 |

## 与「装完再改分区」的关系

LVM 的价值不是「能用」，而是**以后想调 `/` 和 `/home` 时不用搬家**：`lvreduce` + `lvextend` 即可。相比之下 ext4 裸分区相邻时，缩出来的空间在磁盘末尾、给不了前面的分区，实际等于备份 + 重建 + 恢复。详见 raw 原文。

## 相关

- [[03.Engineering/Common_Area/Linux/Linux 主机落地清单（分区·固件·NTFS·迁移）|Linux 主机落地清单]]
- [[03.Engineering/Common_Area/Linux/Linux 发行版选型（个人开发主机）|Linux 发行版选型]]
