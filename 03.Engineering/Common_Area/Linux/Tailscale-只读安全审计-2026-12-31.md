---
created: 2026-12-31
updated: 2026-12-31
tags:
  - type/note
  - tailscale
  - security
  - security-audit
  - linux
  - network-security
status: done
source: 98.Raw/2026-12-31-tailscale-只读安全审计报告.md
---

# Tailscale 网络只读安全审计报告（2026-12-31）

> 一句话：**本机 Tailscale 审计初稿（风险中高）的 4 项问题已加固并验收——dsh web / opencode / nginx 收到回环、过期设备 aliyun-dsh 移除、SSH 改为仅密钥；风险降为中。剩余最高优先项是默认全通 ACL 仍未收紧**，任意 tailnet 设备仍可达本机 SSH :22、Jupyter :8888、orca-ide :6768 等；Tailnet Lock 未启用、设备无标签、Jupyter/orca-ide 暴露未收敛、DNS 健康告警仍在。
>
> 适用环境：本机 `homepc-linux` / `vince`（个人主机），tailnet `vincechenpa.github`（MagicDNS 后缀 `tail44e47c.ts.net`），观测时间：审计初稿 2026-12-31 19:23 CST，加固后只读复核 2026-12-31 20:30 CST。结论只针对该机该时刻，不代表其他机器或副本。
>
> 来源：Researcher 定稿报告《Tailscale 网络只读安全审计报告》（2026-12-31，主人已确认入库），原文见 [[98.Raw/2026-12-31-tailscale-只读安全审计报告|报告原文 raw]]。审计本身只读；加固由主人授权、Implementor 执行，报告在加固后做只读验收并整理第九节建议。

## 1. 结论速览

| 阶段 | 风险等级 | 关键状态 |
|---|---|---|
| 加固前（19:23） | **中高** | 默认全通 ACL + 多台/过期设备 + 本机 Tailscale IP 暴露高权限开发服务 + vince SSH 允许密码 |
| 加固后（20:30） | **中** | 已修复：dsh/opencode/nginx 仅回环、`aliyun-dsh` 移除、SSH 仅密钥；剩余：默认全通 ACL（最高剩余风险）、Tailnet Lock 关闭、无标签、Jupyter `:8888` 与 orca-ide `:6768` 暴露、DNS 告警 |

## 2. 加固前后状态

### 2.1 本机监听面（`ss -ltnp` + 进程）

| 监听地址:端口 | 加固前 | 加固后（20:30 只读复核） |
|---|---|---|
| `100.116.210.82:80`（nginx→dsh web） | 直接监听 Tailscale IP | **已消失**，curl 返回 000 |
| `100.116.210.82:44927`（dsh web） | 直接监听 Tailscale IP | **已消失** |
| `100.116.210.82:44928` | — | **已消失**；改为仅回环 `127.0.0.1:44928` |
| `100.116.210.82:49374`（opencode serve） | 直接监听 Tailscale IP | **已消失**；改为仅回环 `127.0.0.1:49374`（curl 200） |
| `100.116.210.82:8888`（jupyter-lab） | token 认证、password_required=False | **仍在**（绑定 Tailscale IP） |
| `100.116.210.82:36571`、`[fd7a:...]:53055` | Tailscale peerapi4/6（Taildrop 等） | 仍在，属正常内部组件 |
| `0.0.0.0:22` / `[::]:22`（sshd） | 监听所有接口，vince 允许密码 | 仍全接口监听，但**仅密钥** |
| `0.0.0.0:6768`（orca-ide） | 监听所有接口 | **未改**（本次范围外，需确认认证） |
| 回环 `127.0.0.1:80/44927/44928/49374` | dsh/opencode/nginx 部分回环 | nginx `127.0.0.1:80`→`127.0.0.1:44928`；dsh 回环代理 `127.0.0.1:44927`→44928；dsh web `127.0.0.1:44928`；opencode `127.0.0.1:49374` |

加固后验证：无 token 访问 `127.0.0.1:80` 返回 401，`127.0.0.1:49374` 返回 200；Implementor 验证 `127.0.0.1:44928`/44927 带 token 303、无 token 401。

### 2.2 Tailnet 设备（`tailscale status --json`）

| 设备（CLI 名 / HostName） | OS | Tailscale IP | 状态/连接 | 密钥到期 | 标签 |
|---|---|---|---|---|---|
| homepc-linux / vince（本机） | Linux | `100.116.210.82`、`fd7a:115c:a1e0::c632:d253` | 在线，relay sfo | JSON 未给出 KeyExpiry | 无 |
| homepc-windows / HOME_PC | Windows | `100.126.207.53` | 在线/活跃，direct `192.168.31.197:41641`（同局域网） | 2027-06-16 | 无 |
| mobile / MIA-AL00 | Android | `100.84.136.119` | 在线/活跃，relay lax | 2027-05-28 | 无 |
| surface-go / DESKTOP-M84VMF3 | Windows | `100.110.80.11` | 离线 7 天，relay lax | 2027-06-21 | 无 |
| aliyun-dsh | Linux | `100.92.137.10` | 离线 25 天，**已从 tailnet 移除** | 2026-12-04（Expired: true） | 无 |

- tailnet `vincechenpa.github`，MagicDNS 已启用（后缀 `tail44e47c.ts.net`），本机加入时间 2026-11-29。
- 加固后 `Peer=3`（HOME_PC、MIA-AL00、DESKTOP-M84VMF3），`aliyun-dsh` 已不在列表。

### 2.3 关键配置（`debug prefs` / `debug netmap` / status）

| 项目 | 值 | 安全含义 |
|---|---|---|
| 客户端版本 | 1.106.6（commit 30c547a2） | 未比对是否最新 |
| 后端 | Running，TUN=true | 正常 |
| MagicDNS / DNS 代理 | 启用（CorpDNS=True、Proxied=true） | 正常；健康告警提示 `/etc/resolv.conf` 被 Tailscale 重写 |
| **Tailnet Lock** | **未启用**（`TKAEnabled=false`） | 中高：无法防控制面/恶意节点密钥变更 |
| **数据包过滤规则** | 1 条：Src=整个 tailnet 网段，Dst `0.0.0.0/0`、`::/0`，端口 0–65535，协议 6/17/1/58 | **高：等价默认全通 ACL（加固后未变）** |
| Tailscale SSH 服务端 | 关闭（RunSSH=False） | 系统 sshd 仍在 22 端口监听 |
| RunWebClient | 关闭 | 正常 |
| Exit Node / 子网路由 | 未使用；未宣告路由；IPv4/IPv6 forwarding=0 | 本机非出口节点/转发跳板 |
| AdvertiseTags | 无 | 与“无标签、全通”一致 |
| ShieldsUp | False | 允许入站 |
| Serve / Funnel | 无配置 | 未把本地服务发布到公网 |
| 端口映射 | 无；UDP=true；IPv4 可用、IPv6 不可用 | NAT 类型较好 |
| 最近 DERP | sfo 168 ms；移动设备 relay lax | 无自建 DERP；属可用性/性能问题 |

## 3. 发现与证据（F1–F7）

| 编号 | 级别 | 发现 | 状态与证据 |
|---|---|---|---|
| **F1** | **高** | Tailnet ACL 等价于**默认全通**：任意 tailnet 设备可达本机全部端口 | **仍未修复**。netmap `PacketFilterRules`：SrcIPs = `100.115.94.0-100.127.255.255`、`100.64.0.0-100.115.91.255`、`fd7a:115c:a1e0::/48`；Dst `0.0.0.0/0`/`::/0` 端口 0–65535，TCP/UDP/ICMP 全放行。只要任一台 tailnet 设备被攻破即可横向访问本机所有监听端口 |
| **F2** | **中高** | Tailnet Lock 未启用，无法防控制面/恶意节点密钥变更 | **仍未修复**。`tailscale lock status`：NOT enabled；netmap `TKAEnabled=false` |
| **F3** | 中 | 本机 SSH 对 vince 启用密码登录（`Match User vince` / `PasswordAuthentication yes` 覆盖全局 `no`）；22 监听 `0.0.0.0`/`[::]` | **已修复**。删除 Match 块；全局 `PasswordAuthentication no`、`PubkeyAuthentication yes`、`PermitRootLogin no`；Implementor root 日志 `sshd -T -C user=vince` 生效：passwordauthentication no、pubkeyauthentication yes、kbdinteractiveauthentication no、permitrootlogin no；密钥登录成功、仅密码被拒 `Permission denied (publickey).` |
| **F4** | 中 | 过期设备与密钥治理：`aliyun-dsh` 密钥 2026-12-04 过期（离线 25 天）；全部设备无标签；本机 KeyExpiry 未知 | **部分修复**：`aliyun-dsh` 已移除；其余设备无标签未变，到期 2027-05/06（surface-go 2027-06-21） |
| **F5** | 中 | 开发服务直接监听 Tailscale IP（dsh/nginx/opencode/Jupyter） | **部分修复**：dsh web、opencode、nginx 已收至回环；**Jupyter 仍监听 `100.116.210.82:8888`**（token 已设，但可执行代码=远程 shell 风险）；**orca-ide 仍监听 `0.0.0.0:6768`**（本次范围外）；各服务认证强度未深测，尾网内明文 HTTP（WireGuard 隧道加密） |
| **F6** | 低 | 系统 DNS 健康告警：“System DNS config not ideal. /etc/resolv.conf overwritten” | **仍未变**；`/etc/resolv.conf` 由 Tailscale 生成（nameserver 100.100.100.100 / fd7a...53，search tail44e47c.ts.net）。功能性/兼容性提示，非直接漏洞 |
| **F7** | 信息/正向 | 未启用 Serve/Funnel、无 Exit Node/子网路由、forwarding=0、Tailscale SSH 关闭、RunWebClient 关闭、UDP 正常、IPv6 未启用、peerapi 属正常组件 | 正向基线 |

**主要风险路径**：全通 ACL 下，任一被控设备可直接访问本机开发工具端口（opencode 49374、dsh 80/44927、Jupyter 8888），若服务认证薄弱即可执行命令/访问文件；SSH 22 虽已仅密钥，仍暴露在 tailnet 及同一局域网（22 监听所有接口）。

## 4. 加固实施与验收（2026-12-31 20:26–20:30）

| 项目 | 加固前 | 加固后 | 验收证据 |
|---|---|---|---|
| dsh web / nginx | dsh `100.116.210.82:44927`；nginx `100.116.210.82:80` | dsh web `127.0.0.1:44928`；回环代理 `127.0.0.1:44927`；nginx `127.0.0.1:80`→`127.0.0.1:44928` | `ss -ltnp` 仅回环；`curl 127.0.0.1:80` 无 token 401；`curl 100.116.210.82:80/:44927/:44928` 均 000；Implementor 验证带 token 303、无 token 401 |
| opencode | `100.116.210.82:49374` | `127.0.0.1:49374` | `ss` 仅回环；`curl 127.0.0.1:49374` 200；`curl 100.116.210.82:49374` 000；orca-serve 正常、`orca status connected` |
| aliyun-dsh | 在 Peer 列表，Expired: true | 已移除 | `tailscale status --json` Peer=3，无 aliyun-dsh |
| SSH | `Match User vince` + `PasswordAuthentication yes`，密码可登录 | 无 Match 块；全局 `PasswordAuthentication no`、`PubkeyAuthentication yes`、`PermitRootLogin no` | 配置复核无 Match；Implementor root `sshd -T` 生效值如上；新会话密钥登录成功、仅密码被拒 |
| 本次未改 | Jupyter `100.116.210.82:8888`、orca-ide `0.0.0.0:6768`、全通 ACL、Tailnet Lock 关闭、DNS 告警、无标签 | 同左 | — |

- 备份/过程/回滚：`/home/vince/work/oc_ws/impl/tailscale-hardening-2026-12-31/README.md`；用户级 `rollback-user.sh`；root 级 `sudo bash .../root/rollback-root.sh`；root 脚本由主人约 20:05 运行，20:26 完成最终验证，日志 `verify/final-after-root-and-tailscale.txt`。
- 本机 20:30 只读复核未改任何配置，仅复核监听、配置文本、Tailscale 设备列表与本机 HTTP 状态码。

## 5. 后续加固建议（第九节，均未执行，待主人决定）

| 优先级 | 措施 | 解决的问题 | 主要风险/注意 |
|---|---|---|---|
| **P0** | 管理台收紧 ACL（按标签/设备最小权限） | 默认全通：任意 tailnet 设备可达 SSH、Jupyter、orca-ide、peerapi 等 | 改错会锁死自己；先测试、保留本地回退 |
| **P0** | Jupyter、orca-ide 改为仅监听 `127.0.0.1` | 剩余暴露在 Tailscale IP/所有网卡的高权限服务 | Jupyter 重启中断 kernel；远程访问改 SSH 隧道 |
| **P1** | 设备打标签、启用设备审批、核对 Auth Key/MFA | 无标签、准入治理缺失 | 改标签可能需重新认证；逐台操作 |
| **P1** | 启用 Tailnet Lock | 控制面/恶意节点密钥变更风险 | 配错会影响新设备加入；先备份恢复密钥并测试 |
| **P2** | 密钥到期与设备清理、客户端更新、DNS 告警 | 长期维护项 | 影响较小 |

### 5.1 P0-1 收紧 ACL

- 现状：过滤规则仍允许整个 tailnet 网段访问本机全部端口；前三项加固只减少监听面，未阻止其余设备访问 SSH 22、Jupyter 8888、orca-ide 6768、peerapi 等。
- 建议步骤（管理台 → Access controls）：
  1. 给设备分类打标签：`tag:admin`（可信管理设备，如 HOME_PC，必要时手机）、`tag:linux-dev`（homepc-linux）、`tag:mobile`/`tag:other`（其余设备）。
  2. 默认最小权限，只放行必要端口：如 `tag:admin` → `tag:linux-dev:22`；若仍需远程 Jupyter/orca-ide，仅允许 `tag:admin` → `:8888`、`:6768`；手机等非管理设备默认不可访问本机。
  3. 结构示意（**勿直接粘贴**，字段语法以管理台当前版本为准，先在预览/测试工具验证）：

```hujson
"tagOwners": {
  "tag:admin": ["autogroup:member"],
  "tag:linux-dev": ["autogroup:member"]
},
"acls": [
  {"action": "accept", "src": ["tag:admin"], "dst": ["tag:linux-dev:22"]},
  {"action": "accept", "src": ["tag:admin"], "dst": ["tag:linux-dev:8888,6768"]}
]
```

  4. 先确认本机有本地/局域网回退通道再应用；用 ACL 测试工具验证非管理设备无法访问 22/8888/6768，并实测 HOME_PC 仍可 SSH。

### 5.2 P0-2 收敛 Jupyter 与 orca-ide

- **Jupyter**：`ServerApp.ip=100.116.210.82`（token 已开）改为 `127.0.0.1`（改 `~/.jupyter/jupyter_server_config.py` 后重启 jupyter-lab）；远程用 SSH 隧道：`ssh -L 8888:127.0.0.1:8888 vince@100.116.210.82`；注意重启会中断 kernel。
- **orca-ide**：监听 `0.0.0.0:6768`（未改）。先确认用途、认证与是否必须全网卡；能改则改 `127.0.0.1`；若 Orca 远程 UI 依赖它，至少通过 ACL 仅允许 HOME_PC 访问并确认认证。两者均不做公网暴露；确需 Web 用带认证反向代理或 Tailscale Serve（不要用 Funnel）。

### 5.3 P1-1 设备治理：标签、审批、Auth Key、MFA

1. **设备审批**：管理台 → Settings → Device approval 开启；开启前确认不会踢掉现有管理设备。
2. **Auth Key/OAuth**：管理台 → Settings → Keys 删除不用/过期 key；用短期/一次性 key，避免长期 reusable key；检查 OAuth 客户端与权限范围。
3. **管理员安全**：确认登录账号开启 MFA，检查管理员列表与审计日志。
4. **剩余设备**：`surface-go`（DESKTOP-M84VMF3，离线 7 天）如不再用则移除；核对其余设备密钥到期（2027-05/06）；确认本机 KeyExpiry 是否被设为永不过期（非必要勿对手机/笔记本关闭到期）。
5. **对端更新**：Windows/Android 的 Tailscale 客户端和系统更新，开启自动更新。

### 5.4 P1-2 启用 Tailnet Lock

- 当前 NOT enabled / `TKAEnabled=false`。启用后节点密钥新增/变更需可信节点签名，降低控制面被攻破或恶意节点被植入风险。
- 建议在 ACL 收紧、设备清理后按官方 Tailnet Lock 流程操作：提前准备并备份恢复/签名密钥，逐台签名现有节点，用非关键设备验证加入流程；操作前确保有本地/局域网管理通道，避免误配置导致新设备无法加入。

### 5.5 P2 维护项

- **DNS 健康告警**：`/etc/resolv.conf` 由 Tailscale 生成导致 Health 提示；解析正常可不处理，若用 systemd-resolved 等按官方 dns-fight 文档调整。
- **凭据轮换**：定期轮换 Jupyter/dsh web token，不写入明文脚本或命令历史；不需要远程访问的服务直接关闭。
- **定期复查**：每季度复核 `ss -ltnp`、`tailscale status --json`、`tailscale debug netmap` 与管理台新增设备/日志。

### 5.6 推荐执行顺序

1. 先做 **P0-2（Jupyter/orca-ide 仅本地）**：风险低、收益直接；
2. 再做 **P0-1（ACL 最小权限）**：保留本地/局域网回退并测试；
3. 然后 **P1-1（标签、设备审批、Auth Key、清理 surface-go）**；
4. 最后 **P1-2（Tailnet Lock）** 与 **P2（DNS、轮换、复查）**。

## 6. 局限与待核对

- **仅本机视角**：未登录 Tailscale 管理台，未读取 ACL 源文件、设备审批设置、Auth Key、日志；F1“全通”来自本机 netmap 下发的 `PacketFilterRules`（实际生效），不能区分默认策略还是有意设置；`aliyun-dsh` 由主人通过管理台移除，本机仅验证已不在设备列表。
- **未做主动扫描**：未做端口/漏洞扫描；dsh web/opencode 认证强度、Jupyter token 强度、orca-ide 认证与已知漏洞均未验证；加固后仅验证基本 HTTP 状态码（401/200）与本机可达性。
- **SSH 生效值**：本机无 root，`sshd -T` 无输出；配置文本复核已无 Match 块，生效值依据 Implementor root 验证日志 [E2]。
- **对端**：未检查 Windows/Android 设备防火墙、补丁、客户端版本；`aliyun-dsh` 移除后未检查该云主机本身。
- **时间**：初稿为 2026-12-31 19:23 CST 快照，加固后为 20:26–20:30 CST 快照，可能随网络/服务状态变化。
- **管理台待核对项**：ACL 源文件与测试、Machines 审批/密钥到期、Auth keys/OAuth 客户端、管理员 MFA、日志；Windows/Android 客户端版本与自动更新；本机未发现 ufw/iptables 命令。

## 7. 来源与相关

- 完整原文（含全部证据、命令、来源清单 [L1]–[L7]/[E2]/[知1] 与任务完成记录）：[[98.Raw/2026-12-31-tailscale-只读安全审计报告|报告原文 raw]]
- 报告副本：`/home/vince/work/oc_ws/research/2026-12-31-tailscale-readonly-security-audit.md`
- 加固实施与验证：`/home/vince/work/oc_ws/impl/tailscale-hardening-2026-12-31/README.md`、`verify/final-after-root-and-tailscale.txt`
- 相关：[[03.Engineering/Common_Area/Linux/Linux 主机落地清单（分区·固件·NTFS·迁移）|Linux 主机落地清单]]、[[03.Engineering/Common_Area/Linux/nginx-reverse-proxy|Nginx 反向代理]]、[[03.Engineering/Common_Area/Linux/opencode-web-setup|opencode web 部署]]
- 本报告无内嵌配图（按入库规则无需补抓图）。
