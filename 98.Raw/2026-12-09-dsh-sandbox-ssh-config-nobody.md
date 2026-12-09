> 来源：DSH Web 会话（lead 代理），2026-12-09 13:05–13:30（Asia/Shanghai）
> 生成：会话中 AI 完整答复整理，技术表述未删改（含一次被推翻的误判，保留原样）
> 用途：raw 层原始来源（只读）；提纯版见 [[03.Engineering/Common_Area/Linux/DSH 沙箱 SSH 报 Bad owner or permissions]]

# 会话：DSH 沙箱里 git push 报 ssh 配置属主错误

## 背景

在 `dsh_ws/Obsidian` 里 `git pull --ff-only` 与 `git push` 均失败：

```
Bad owner or permissions on /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf
致命错误：无法读取远程仓库。
```

用 `GIT_SSH_COMMAND='ssh -F /dev/null ...'` 绕过成功，push 完成（`a9b8523`）。

## 初次答复（后经证据推翻，保留原样）

> 建议彻底修掉，否则每次同步都得带前缀：
>
> ```bash
> sudo chown -h root:root /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf
> ```

理由（当时）：`stat` 显示该符号链接与其目标都是 `nobody:nogroup`，判断为「文件属主被某个包或脚本改坏了」。

## Q：给出命令

先更正上一条：**别执行 `chown`。** 我把沙箱里的 id 显示当成了文件属主损坏，判断是错的。证据三条：

- `/usr/bin/sudo`、`/usr/bin/su`、`/usr/bin/passwd` 的 **setuid 位（4755）都还在**。`chown` 会清掉 setuid，所以没有人 chown 过。
- `/etc/shadow` 显示属组 `nogroup`，而 `getent group shadow` 明明存在（gid 42）。
- 整棵 `/etc`、`/usr` 都是 `nobody:nogroup`，根分区还是 `ro` 挂载。

真因：**DSH 沙箱的 user namespace 只映射了 uid 1000，文件系统里 uid/gid 为 0（或其他未映射 id）的项在沙箱内一律显示为 `nobody:nogroup`**（`/proc/self/uid_map` 只有一行 `1000 0 1`）。ssh 在沙箱里看到的属主不是 root，于是拒绝读取配置文件。也就是说：**这是沙箱显示问题，真实系统极可能是好的**，且对只读根分区执行 chown 只会得到 `EROFS`。

### A. 先在真实终端验证（大概率什么都不用做）

```bash
ls -l /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf
ssh -G github.com >/dev/null && echo "SSH 正常"
```

若显示 `root root` 且输出 `SSH 正常` → 收工。再验证仓库同步：

```bash
cd ~/work/dsh_ws/Obsidian && git fetch -q && echo "fetch 正常"
```

### B. 只有 A 真的报同样错误，才修（需 sudo）

```bash
sudo chown -h root:root /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf
sudo chown root:root   /usr/lib/systemd/ssh_config.d/20-systemd-ssh-proxy.conf
sudo chmod 644         /usr/lib/systemd/ssh_config.d/20-systemd-ssh-proxy.conf
ssh -G github.com >/dev/null && echo "SSH 正常"
```

两个文件属于 `systemd` 包（`dpkg -S` 确认），包升级可能覆盖。真要长期修，应先查是不是有人做过 `chown -R`：

```bash
sudo find /etc /usr/bin /usr/lib/systemd -xdev ! -user root -printf '%u:%g %p\n' 2>/dev/null | head -20
```

### C. 在 DSH 会话里绕过（已验证）

```bash
GIT_SSH_COMMAND='ssh -F /dev/null -o BatchMode=yes -o StrictHostKeyChecking=accept-new' git push
export GIT_SSH_COMMAND='ssh -F /dev/null -o BatchMode=yes -o StrictHostKeyChecking=accept-new'
```

实测对比：

```
ssh -G github.com                                   → exit=255  Bad owner or permissions...
ssh -F /dev/null -o BatchMode=yes -G github.com     → exit=0    正常
```

副作用：`-F /dev/null` 连 `~/.ssh/config` 也不读。remote 是明文 `git@github.com:...`，无影响；若将来需要 ProxyJump 或主机别名，改成 `-F ~/.ssh/config`。

不推荐把 `core.sshCommand` 固化进仓库（这份克隆真实终端也在用）；也不要 chown（根分区 ro，只会 EROFS）。

## Q：A 的结果都显示正常

结论：**主机健康，不需要任何修改**——`20-systemd-ssh-proxy.conf` 在真实终端属 `root:root`，真实 shell 里 `ssh`、`git fetch` 都正常；之前的 `chown` 命令直接作废（沙箱 `/proc/self/uid_map` 只有 `1000 0 1`，未映射 id 一律显示为 nobody，纯属显示错位）。

剩余唯一不便：DSH 新会话里 git 仍会踩到。方案：

```bash
# 方案一：每个会话开头跑一次
export GIT_SSH_COMMAND='ssh -F /dev/null -o BatchMode=yes -o StrictHostKeyChecking=accept-new'
```

```bash
# 方案二：~/.bashrc 里只在 DSH 会话生效的开关（DSH_SESSION_ID 仅沙箱内有）
if [ -n "${DSH_SESSION_ID:-}" ]; then
  export GIT_SSH_COMMAND='ssh -F /dev/null -o BatchMode=yes -o StrictHostKeyChecking=accept-new'
fi
```

两个不要：

- 不要 `git config --local core.sshCommand ...`——这份克隆真实终端也用，固化会把真实终端一起旁路 `~/.ssh/config`。
- 不要 `chown`——根分区 `ro`，跑只会 `EROFS`。

补充：`~/.ssh/` 里本来没有 `config` 文件（只有密钥和 `known_hosts`），所以 `-F /dev/null` 与默认行为等价，无隐藏代价；将来若加 ProxyJump，换成 `-F ~/.ssh/config`（属主是 vince，沙箱内不会被拒）。

## 实测环境记录

- 时间：2026-12-09 13:05–13:30，OpenSSH_10.0p2 Debian-7+deb13u4
- 沙箱：uid_map/gid_map = `1000 0 1`，userns `4026532363`
- 根分区：`ro,nosuid,nodev,relatime`（ext4）
- 关键证据：`/usr/bin/{sudo,su,passwd,mount}` 均 `-rwsr-xr-x (4755)`；`/etc/shadow` 显示 `nogroup` 但 `getent group shadow` = 42
- 真实终端（用户自测）：配置属主 `root:root`，`ssh -G github.com` 正常，`git fetch` 正常
