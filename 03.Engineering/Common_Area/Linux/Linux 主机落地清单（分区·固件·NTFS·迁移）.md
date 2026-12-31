---
tags:
  - type/note
  - Linux
  - Debian
  - 分区
  - 系统迁移
  - 稳定性
created: 2026-11-29
updated: 2026-12-31
status: done
source: 98.Raw/2026-11-29-linux主机选型与迁移.md
---
# Linux 主机落地清单（分区·固件·NTFS·迁移）

从 Windows 整机迁移到 Debian 13 的可执行清单：分区比例、固件/分区表判断、NTFS 数据盘保留、稳定性七层、迁移步骤与易错点。

## 一、分区规划（128G SSD + HDD）

128GB SSD 实际约 **119 GiB**，比例 ≈ **40 : 60**（`/` 与 `/home`）。

| # | 大小 | 类型 | 挂载 | 文件系统 |
|---|---|---|---|---|
| 1 | 1 GiB | EFI 系统分区 (esp) | `/boot/efi` | **FAT32（必须）** |
| 2 | 8 GiB | swap | — | swap |
| 3 | 45 GiB | Linux | `/` | ext4 |
| 4 | 剩余 ~65 GiB | Linux | `/home` | ext4 |

- `/` 给 45G 的依据：基础 1.5G + KDE 5–6G + 中文 1G + 工具链 2–3G + 浏览器/办公 1.5G + Docker 5–10G + 内核 1–2G + 日志缓存 3–5G ≈ 20–30G，留一倍余量。
- **swap 放 SSD，8G 够**（16G 内存基本不 OOM）；**不要开休眠**（要 swap ≥ 16G，空间不够），`suspend` 够用。
- **不要给 `/var` 单独分区**：小盘分越细越容易一个爆一个空。
- 文件系统 **ext4 首选**；btrfs 要开 `compress=zstd` 且定期 balance，否则小盘空间更紧。
- 装完：`df -h`、`apt clean`、`journalctl --vacuum-size=200M`。

> **LVM 版本**：若装的是「LVM + ext4」（`/` 与 `/home` 各一个 LV），分区比例不变，但运维要点不同——留 10–15% VG 空闲、扩缩顺序、快照与 TRIM 见 [[03.Engineering/Common_Area/Linux/LVM + ext4 安全配置|LVM + ext4 安全配置]]。

## 二、固件与分区表

**EFI/MBR 不是同类项**：两个维度——固件（UEFI vs Legacy BIOS）与分区表（GPT vs MBR）。

| 组合 | 何时 |
|---|---|
| **UEFI + GPT + EFI 分区（ESP）** | 2012 年后主板，现代标准 |
| Legacy BIOS + MBR，无 EFI 分区 | 只有 Legacy 的老主板 |

判断（三选一）：
- 已装系统：`[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS`
- 看现有 Windows 盘：`sudo parted -l /dev/sda` 的 `Partition Table:` 是 `gpt` 还是 `msdos`（Windows 10/11 默认 gpt → 主板支持 UEFI）
- 查主板型号：`sudo dmidecode -s baseboard-product-name`

**Legacy 模式分区**：去掉 EFI 分区 → 8G swap + 45G `/` + 剩余 `/home`，GRUB 装 `/dev/sda` MBR，安装 U 盘也要用 Legacy 模式写。

**老平台大容量 HDD**：SSD 用 MBR 启动，HDD 用 GPT 存数据（数据盘不需引导，内核两种启动方式都能读 GPT）。

不用 MBR 的理由：2TB 单盘上限、最多 4 主分区、引导代码损坏难修、无备份分区表。

**Secure Boot 建议关**（个人机器，避免自编译模块/第三方驱动签名麻烦）。

## 三、保留 Windows NTFS 数据盘

Debian 13 内核自带 `ntfs3` 驱动，**不格式化也能读写**。

```bash
sudo blkid                                   # 取 UUID
sudo mount -t ntfs3 -o uid=1000,gid=1000,umask=022,noatime \
  UUID=<uuid> /mnt/storage
# 失败退回 ntfs-3g
```

`/etc/fstab`：

```
UUID=<uuid>  /mnt/storage  ntfs3  uid=1000,gid=1000,umask=022,noatime  0 0
```

**三个坑**：
1. **Windows 快速启动/休眠没关** → NTFS 脏，Linux 拒写或只读。Windows 里关 Fast Startup 或 `powercfg /h off`；Windows 不在则 `sudo ntfsfix /dev/sdb1`。
2. **NTFS 无 Unix 权限**：挂载统一 uid/gid/umask。**git 仓库别放**（大小写不敏感）、**可执行文件别放**（chmod +x 不生效）、symlink 不稳。
3. **agent workspace 别放 NTFS**（临时文件、改权限、clone 仓库都会出问题）。

适合：大文件归档、视频、图片、旧项目备份、下载素材。不适合：git 仓库、可执行文件、workspace、systemd 配置、密钥目录。

**备份仓库放 NTFS 可行**（restic 加密 pack 文件不依赖 Unix 权限，恢复时权限信息在仓库里，恢复到 ext4 才生效）。首选在 HDD 空闲区切 20–50G ext4 专做备份；次选整块 NTFS。borg 在 NTFS 上会退化，**restic 更省心**。

## 四、稳定性七层

1. **系统层**：Debian stable 只装必需；`unattended-upgrades` 只开安全更新；内核 `apt-mark hold`；服务走 systemd + `Restart=on-failure`；`MemoryMax=` 限资源。
2. **数据层**：系统/数据分盘；备份必须**验证可恢复**（restic/borg 每日定时到外接盘/NAS）；`smartmontools` + `smartd`。
3. **可回滚**：btrfs 快照，或升级前手动备份 `/etc` 和 `/home`；记录「改了什么、怎么回退」。
4. **网络层**：`ufw default deny incoming`，只信 Tailscale 网段（100.64.0.0/10）；公网只走 Tailscale；xrdp 只听 `127.0.0.1`。
5. **服务隔离**：agent/MCP 用普通用户 + systemd user + linger；媒体/服务用 Docker + 内存限制；桌面本地登录。
6. **变更管理**：能回滚比不出事更重要；不可逆改动先备份；维护 `~/notes/system.md`。
7. **恢复演练**：每季度假装系统盘坏了恢复一遍。**没演练过的备份等于没有**。

## 五、公网接入（别做端口映射）

把 xrdp/dsh 端口在路由器上转发到公网 = 几小时内被扫描器盯上（RDP 暴力破解是个人主机被入侵头号原因）。

推荐程度：
1. **Tailscale**（`tailscale up`，设备加入同一 tailnet，用 100.x IP，不开任何公网端口）——最省心。
2. WireGuard（自建，一个 UDP 端口）。
3. SSH 隧道（`ssh -L 8001:127.0.0.1:8001`）。
4. nginx + TLS 直连（只暴露 443，加 Basic Auth/OAuth + fail2ban）。

xrdp 只监听本地：`port=tcp://127.0.0.1:3389`（`/etc/xrdp/xrdp.ini`），通过 Tailscale 或 SSH 隧道连；Plasma 6 也可用 KRDP。

## 六、Windows → Linux 迁移清单

**阶段 0（动 SSD 前，Windows 里做完）**
- [ ] 检查 HDD 是「基本磁盘」还是「动态磁盘」——动态磁盘 Linux 读不了，先转回基本
- [ ] 检查 BitLocker——有锁图标先关闭并等解密完成，否则 Linux 读出乱码
- [ ] 把 `C:\Users\<你>\` 数据拷到 HDD
- [ ] `powercfg /h off`（关快速启动+休眠，清 NTFS 脏标记）
- [ ] `diskpart` → `list disk` 看 SSD 是否 GPT，决定 GPT/UEFI 还是 MBR/Legacy
- [ ] 记软件清单、导出书签

**阶段 1**：Debian 13 netinst；Rufus 写入，分区类型必须与 ⑤ 一致（GPT+UEFI / MBR+BIOS），写错开不了机。

**阶段 2**：BIOS 启动 U 盘、关 Secure Boot、关 Fast Boot、SATA 设 AHCI。

**阶段 3**：手动分区**只动 SSD**，HDD 一个字节别碰。`lsblk -o NAME,SIZE,MODEL` 先记下 128G 那块。

**阶段 4**：`apt update && apt full-upgrade`；KDE + fcitx5 + fonts-noto-cjk；fstab 挂 HDD；ufw + fail2ban + Tailscale；用户级 Node ≥24.9；`npx playwright install-deps chromium`。

**阶段 5**：从 `/mnt/storage` 搬回数据。**从 NTFS 拷回不保留权限**：脚本要 `chmod +x`，git 仓库最好重新 clone。

**阶段 6 验证**：KDE 能进；`/mnt/storage` 可读写；中文输入法；`node -v` 24.x；`tailscale status`；`ufw status` active；agent/MCP 能跑。

## 七、最大三个「装完才后悔」点

| 问题 | 后果 | 预防 |
|---|---|---|
| HDD 是 **BitLocker 加密** | Linux 读出乱码 | 阶段 0 先解密 |
| HDD 是 **动态磁盘** | 挂不上 | 阶段 0 转回基本磁盘 |
| 安装时**格了 HDD** | 数据直接没 | 手动分区只认 128G 那块 |

## 相关

- [[03.Engineering/Common_Area/Linux/Linux 发行版选型（个人开发主机）|Linux 发行版选型]]
- [[03.Engineering/Common_Area/Linux/opencode-server-resource-optimization|opencode 服务器资源优化]]
- [[03.Engineering/Common_Area/Linux/nginx-reverse-proxy|Nginx 反向代理]]
- [[03.Engineering/Common_Area/Linux/Tailscale-只读安全审计-2026-12-31|Tailscale 网络只读安全审计（2026-12-31）— 本机加固验收与后续建议]]
