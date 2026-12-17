---
created: 2026-12-09
updated: 2026-12-17
tags:
  - type/note
  - Linux
  - ssh
  - 沙箱
  - userns
status: done
source: 98.Raw/2026-12-09-dsh-sandbox-ssh-config-nobody.md
---

# DSH 沙箱 SSH 报 Bad owner or permissions

> 适用环境：DSH 沙箱会话（bwrap + userns）；观测于**个人主机**（Debian 13，hostname `vince`），2026-12-09。同机真实终端不受影响。

## 症状

DSH 会话里 `git pull` / `git push` / `ssh` 全部失败：

```
Bad owner or permissions on /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf
致命错误：无法读取远程仓库。
```

真实终端同一命令正常。**文件没坏，是沙箱的 id 映射显示错位。**

## 根因

DSH bash 跑在 `bwrap` user namespace 里，`/proc/self/uid_map` 只有一行：

```
1000  0  1        # 沙箱内 uid 1000 ← 外层 uid 0
```

只映射了一个 id，**其余宿主 id 全部落入 overflow，显示为 `nobody:nogroup`**。于是 `/etc`、`/usr` 下大量 root:root 文件在沙箱内看起来都是 nobody，ssh 的配置属主校验（要求 root 或当前用户）直接拒绝。

## 判定：真损坏 vs 映射假象（三条决定性证据）

| 检查 | 映射假象（本例） | 真被 chown 过 |
|---|---|---|
| `stat -c '%A' /usr/bin/sudo` | 仍是 `-rwsr-xr-x (4755)` | setuid 被清（chown 会清 setuid） |
| `/etc/shadow` 属组显示 | `nogroup`，但 `getent group shadow` = 42 存在 | 组名与 gid 表一致/不存在都说得通，但配合上条即可排除 |
| 范围 | **整棵** `/etc`、`/usr` 都是 nobody | 通常只涉及被误操作的那几项 |
| 根分区挂载 | `ro`（本例），chown 根本不可能成功 | 可写 |

**一条命令定性**：`cat /proc/self/uid_map`。只有单行映射 → 一切陌生人属主都应先怀疑映射，而不是文件。

## 绕过（沙箱内）

```bash
# 单次
GIT_SSH_COMMAND='ssh -F /dev/null -o BatchMode=yes -o StrictHostKeyChecking=accept-new' git push

# 会话内
export GIT_SSH_COMMAND='ssh -F /dev/null -o BatchMode=yes -o StrictHostKeyChecking=accept-new'
```

`-F /dev/null` 跳过系统与用户 ssh 配置，因此不触发该校验。本机 `~/.ssh/` 无 `config` 文件，与默认行为等价，无副作用；若将来需要 ProxyJump/别名，改用 `-F ~/.ssh/config`（属主 vince，沙箱内可读）。

可选：`~/.bashrc` 条件化，只在 DSH 会话生效（`DSH_SESSION_ID` 仅沙箱内有）：

```bash
if [ -n "${DSH_SESSION_ID:-}" ]; then
  export GIT_SSH_COMMAND='ssh -F /dev/null -o BatchMode=yes -o StrictHostKeyChecking=accept-new'
fi
```

## 不要做

| 动作 | 后果 |
|---|---|
| `sudo chown root:root …` | 根分区 `ro` → `EROFS`；若可写，等于去"修"一个没坏的文件 |
| `git config --local core.sshCommand …` | 该克隆真实终端也在用，会把真实终端一起旁路 `~/.ssh/config` |
| 改 `sshd_config` / 重装 openssh | 与问题无关，属误诊扩大化 |

## 结论

- **主机侧不动**：真实终端 `ls -l` 显示 `root:root`、`ssh -G github.com` 正常即健康。
- **沙箱侧加环境变量**：每个 DSH 会话开头 export 一次最省事。
- 通用教训：在沙箱/容器里判断"文件属主异常"前，先看 `uid_map` 与 setuid 位；`nobody:nogroup` 在这类环境里高概率是 overflow 映射而非损坏。

## 相关笔记

- [[03.Engineering/Common_Area/Linux/shell|Shell]]
- [[03.Engineering/Common_Area/AI/DeepSeek Harness 最佳实践|DeepSeek Harness 最佳实践]]
- [[03.Engineering/Common_Area/AI/DSH Go 移动端接入|DSH Go 移动端接入]]
