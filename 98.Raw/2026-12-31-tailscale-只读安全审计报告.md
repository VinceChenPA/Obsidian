> 来源：Researcher 定稿研究报告《Tailscale 网络只读安全审计报告》（2026-12-31，含加固验收更新与第九节后续加固建议）
> 审定：主人明确确认入库（2026-12-31）；本文件为报告原文，未删改
> 原始副本：/home/vince/work/oc_ws/research/2026-12-31-tailscale-readonly-security-audit.md
> 用途：raw 层原始来源；提纯版见 03.Engineering/Common_Area/Linux/Tailscale-只读安全审计-2026-12-31.md
# Tailscale 网络只读安全审计报告

审计日期：2026-12-31（CST）  
加固验收更新：2026-12-31 20:30 CST（工程实施后只读复核）  
审计对象：本机（homepc-linux / vince）所在的 Tailscale tailnet `vincechenpa.github`（MagicDNS 后缀 `tail44e47c.ts.net`）  
审计方式：**审计本身只读**（仅查询本机状态、内核/网络配置与进程监听信息；未修改任何配置、未安装软件、未对外发送消息）。加固由主人授权、Implementor 执行，本报告在加固后做只读验收并更新。

## 摘要（一页以内）

**总体结论（加固后更新）**：审计初稿（19:23）识别的主要问题已在 20:26 完成加固并经本机只读复核——**dsh web、opencode、nginx 已仅监听 127.0.0.1；过期设备 `aliyun-dsh` 已从 tailnet 移除；SSH 已改为仅密钥登录**。**加固前风险为中高**（默认全通 ACL + 多个开发服务监听 Tailscale IP + SSH 允许密码 + 过期设备）；**加固后风险降为中**。剩余重点：**默认全通 ACL 仍未收紧**（任意 tailnet 设备仍可达本机 SSH :22、Jupyter :8888、orca-ide :6768 等其余服务）、**Tailnet Lock 未启用**、**全部设备无标签**、Jupyter 仍绑定 Tailscale IP、orca-ide 监听所有接口、DNS 健康告警未处理。

**加固后状态（2026-12-31 20:30 只读复核）**：

- **监听面**：`100.116.210.82` 上已无 `:80`、`:44927`、`:44928`、`:49374`（`ss` 无监听，`curl` 返回 000）；仅余 Jupyter `:8888` 与 Tailscale peerapi `:36571`。本机回环：nginx `127.0.0.1:80`→`127.0.0.1:44928`，dsh 回环代理 `127.0.0.1:44927`→`44928`，dsh web `127.0.0.1:44928`，opencode `127.0.0.1:49374`；无 token 访问 `127.0.0.1:80` 返回 401，opencode `127.0.0.1:49374` 返回 200。
- **设备**：`tailscale status --json` Peer 仅 3 台（HOME_PC、mobile、surface-go），`aliyun-dsh` 已不在列表。
- **SSH**：`/etc/ssh/sshd_config` 的 `Match User vince` / `PasswordAuthentication yes` 已删除；全局 `PasswordAuthentication no`、`PubkeyAuthentication yes`、`PermitRootLogin no`；Implementor root 验证日志显示 `sshd -T -C user=vince` 生效值为 `passwordauthentication no`、`pubkeyauthentication yes`、`kbdinteractiveauthentication no`、`permitrootlogin no`，新会话密钥登录成功、仅密码尝试被拒（`Permission denied (publickey)`）。

**加固前发现（审计初稿 19:23）**：

| 级别 | 发现 | 关键证据 |
|---|---|---|
| **高** | Tailnet 访问控制等价于**默认全通**：任意 tailnet 内地址可访问本机全部端口（**加固后仍未变**） | 本机 netmap `PacketFilterRules`：SrcIPs 为整个 `100.64/10` 等 tailnet 段，DstPorts 0–65535 全放行 |
| **中高** | **Tailnet Lock 未启用**，无法防控制面/恶意节点密钥变更（**加固后仍未变**） | `tailscale lock status`：NOT enabled；netmap `TKAEnabled=false` |
| **中** | 本机 SSH 对用户 vince 启用密码登录，22 端口监听 `0.0.0.0` 与 `[::]`（**已修复：仅密钥**） | 原 `/etc/ssh/sshd_config` 第 127–128 行 `Match User vince` / `PasswordAuthentication yes` 覆盖 hardening drop-in 的 `no` |
| **中** | 过期设备未清理：`aliyun-dsh` 密钥 2026-12-04 过期（离线 25 天）（**已修复：已移除**） | 原 `tailscale status --json`：`Expired: true`、`KeyExpiry 2026-12-04` |
| **中** | 多个服务直接监听 Tailscale IP（**已修复：dsh/opencode/nginx 已收至回环；Jupyter 仍在**） | 原 `100.116.210.82:80`（nginx→dsh web 44927）、`:49374`（opencode）、`:44927`（dsh web）、`:8888`（jupyter-lab） |
| **低** | 系统 DNS 健康告警：`/etc/resolv.conf` 被 Tailscale 重写（**仍未变**） | `tailscale status` Health：System DNS config not ideal |
| **信息** | 无 Exit Node/子网路由、无 Serve/Funnel、Tailscale SSH 关闭、UDP 正常、IPv6 不可用、全部设备未打标签 | `debug prefs`、`serve/funnel status`、`netcheck`、`status --json` |

**未从本机只读确认的管理台项**：ACL 源文件、设备审批/手动批准设置、Auth Key/OAuth 客户端、管理角色与 MFA、日志审计、Windows/Android 对端版本与本地防火墙。详见“局限”与“待办”。

## 一、审计范围与方法

- **范围**：本机 Tailscale 状态、tailnet 设备列表、本机收到的数据包过滤规则（netmap）、DNS/路由/SSH/Exit Node/Serve/Funnel 配置、本机在 Tailscale IP 上监听的端口、相关本机 SSH/Jupyter 配置（只读）。
- **只读命令/操作**：
  - `tailscale version`、`tailscale status`、`tailscale status --json`、`tailscale netcheck`
  - `tailscale debug prefs`、`tailscale debug netmap`（仅解析，不输出节点密钥等敏感值）
  - `tailscale serve status`、`tailscale funnel status`、`tailscale lock status`
  - `ss -ltnp`、`ps`、`/proc/sys/net/ipv4/ip_forward`、`/etc/resolv.conf`
  - 只读查看 `/etc/ssh/sshd_config`、`/etc/ssh/sshd_config.d/*`、`/etc/nginx/sites-enabled/*`、`~/.jupyter/jupyter_server_config.py`（token 等值已脱敏，未写入报告）
- **未执行**：任何 `tailscale up/set`、ACL 修改、服务启停、软件安装、端口探测/漏洞扫描、外部消息发送。`tailscale netcheck` 仅做 Tailscale 官方 STUN/DERP 连通性探测。
- **检索日期**：2026-12-31。

## 二、Tailscale 网络现状

### 2.1 设备清单（`tailscale status --json`）

| 设备（CLI 名 / HostName） | OS | Tailscale IP | 在线状态 | 连接方式 | 密钥到期 | 标签 |
|---|---|---|---|---|---|---|
| homepc-linux / vince（本机） | Linux | 100.116.210.82、fd7a:115c:a1e0::c632:d253 | 在线 | relay sfo | JSON 未给出 KeyExpiry | 无 |
| homepc-windows / HOME_PC | Windows | 100.126.207.53 | 在线/活跃 | direct 192.168.31.197:41641（同一局域网） | 2027-06-16 | 无 |
| mobile / MIA-AL00 | Android | 100.84.136.119 | 在线/活跃 | relay lax | 2027-05-28 | 无 |
| surface-go / DESKTOP-M84VMF3 | Windows | 100.110.80.11 | 离线 7 天 | relay lax | 2027-06-21 | 无 |
| aliyun-dsh | Linux | 100.92.137.10 | 离线 25 天（**加固后已移除**） | — | **2026-12-04（Expired: true）** | 无 |

- tailnet：`vincechenpa.github`；MagicDNS 已启用（后缀 `tail44e47c.ts.net`）；本机加入时间 2026-11-29。
- **加固后复核（20:30）**：`tailscale status --json` Peer 仅 3 台（HOME_PC、MIA-AL00、DESKTOP-M84VMF3），`aliyun-dsh` 已不在列表；其余设备信息未变。
- 说明：上表“CLI 名”取自 `tailscale status` 展示名，括号内为 JSON HostName；surface-go 对应 DESKTOP-M84VMF3。

### 2.2 关键配置（`debug prefs` / `debug netmap` / status）

| 项目 | 值 | 安全含义 |
|---|---|---|
| 客户端版本 | 1.106.6（commit 30c547a2） | 未比对是否为最新；netmap 含 `default-auto-update` 能力 |
| 后端状态 | Running；TUN=true | 正常 |
| MagicDNS / DNS 代理 | 启用（`CorpDNS=True`、`DNS.Proxied=true`） | 正常；健康检查提示 `/etc/resolv.conf` 被重写 |
| Tailnet Lock | **未启用**（`TKAEnabled=false`） | 中高：无法锁定节点密钥 |
| 数据包过滤规则 | 1 条规则：Src=全部 tailnet 网段，Dst=0.0.0.0/0、::/0，端口 0–65535，协议 6/17/1/58 | **高：等价默认全通 ACL** |
| Tailscale SSH（本机服务端） | 关闭（`RunSSH=False`） | 本机未开 Tailscale SSH；但系统 sshd 在 22 端口监听 |
| RunWebClient | 关闭 | 正常 |
| Exit Node / 子网路由 | 未使用（`ExitNodeID` 空、`RouteAll=False`）；未宣告路由（`AdvertiseRoutes=None`）；IPv4/IPv6 forwarding=0 | 本机未做出口节点/子网路由，减少路由面 |
| AdvertiseTags | 无 | 与“无标签、全通”一致 |
| ShieldsUp | False | 允许入站连接（正常默认） |
| Serve / Funnel | 无配置（`No serve config`） | 未把本地服务发布到公网/HTTPS |
| 端口映射 | 无（`PortMapping:` 空）；UDP=true；MappingVariesByDestIP=false；IPv4 可用，IPv6 不可用 | NAT 类型较好；IPv6 未启用 |
| 最近 DERP | sfo 168 ms；移动设备 relay lax | 无自建 DERP，属可用性/性能问题，非直接安全漏洞 |

### 2.3 本机监听面（`ss -ltnp` + 进程）

| 监听地址:端口 | 进程/归属 | 说明 |
|---|---|---|
| 100.116.210.82:80 | nginx（sites-enabled: `dsh-web`） | 反向代理到 `100.116.210.82:44927`（dsh web），配置了 WebSocket upgrade |
| 100.116.210.82:44927 | `dsh web --host 100.116.210.82 --port 44927 --no-open` | 直接监听 tailnet IP；通过 nginx 也可从 :80 访问 |
| 100.116.210.82:49374 | `opencode serve --service --hostname 100.116.210.82 --port 49374` | 直接监听 tailnet IP；服务认证方式未验证 |
| 100.116.210.82:8888 | jupyter-lab（配置 `ServerApp.ip=100.116.210.82`、token 已设置、password_required=False） | 绑定 tailnet IP，依赖 token 认证；token 值未查看/未记录 |
| 100.116.210.82:36571、[fd7a:...]:53055 | netmap `SelfNode.Hostinfo.Services`：peerapi4 / peerapi6 | Tailscale 自身 peerapi（Taildrop/文件传输等），属正常组件 |
| 0.0.0.0:22 / [::]:22 | sshd | 监听所有接口（局域网 + tailnet）；不是 Tailscale SSH（RunSSH=False） |
| 127.0.0.1:44927、127.0.0.1:49374、127.0.0.1:80 等 | dsh / opencode / nginx | **加固后**均仅回环；不直接经 Tailscale 暴露 |

**加固后监听面（20:30 只读复核）**：`100.116.210.82` 上 `:80/:44927/:44928/:49374` 已全部消失且本机 `curl` 返回 000；回环监听为 nginx `127.0.0.1:80`（proxy_pass `127.0.0.1:44928`）、dsh 回环代理 `127.0.0.1:44927`（上游 44928）、dsh web `127.0.0.1:44928`、opencode `127.0.0.1:49374`。**仍在 Tailscale/所有接口上的服务**：Jupyter `100.116.210.82:8888`、peerapi `36571/53055`、orca-ide `0.0.0.0:6768`（非本次范围，Implementor 备注未改）、sshd `0.0.0.0:22`（仅密钥，仍全接口监听）。

## 三、发现与证据

### F1【高】数据包过滤规则等价于“全通”

- 证据：`tailscale debug netmap` 的 `PacketFilterRules`：
  - `SrcIPs`: `100.115.94.0-100.127.255.255`、`100.64.0.0-100.115.91.255`、`fd7a:115c:a1e0::/48`（等价于整个 tailnet 地址空间）
  - `DstPorts`: `*` 端口 0–65535；`PacketFilter` 同时放行 IPv4/IPv6 的 TCP/UDP/ICMP 等。
- 分析：这通常对应 Tailscale 默认“允许所有 member 访问所有设备”的 ACL（或显式全通规则）。只要 tailnet 内任一设备被攻破（手机、Windows PC、已过期的云主机、临时节点），攻击者即可访问本机 Tailscale IP 上的所有监听端口，且可在 tailnet 内横向移动。知乎安全文章亦指出默认全通是常见隐患，应给设备打标签并按最小权限配置 ACL [知1]。
- 说明：本机只能看到控制面下发到本机的过滤结果；具体 ACL 源文件需在管理台确认。

### F2【中高】Tailnet Lock 未启用

- 证据：`tailscale lock status` 输出 `Tailnet Lock is NOT enabled.`；netmap `TKAEnabled=false`。
- 分析：启用后，新节点加入/节点密钥变更需由已信任节点签名，能降低控制面被攻破或恶意节点被植入的风险。未启用本身不代表已被入侵，但对高价值内网属于重要加固项。

### F3【中】SSH 对 vince 用户启用了密码登录

- 证据：
  - `/etc/ssh/sshd_config` 第 127–128 行：`Match User vince` / `PasswordAuthentication yes`
  - `/etc/ssh/sshd_config.d/10-hardening.conf`：`PasswordAuthentication no`、`PermitRootLogin no`、`PubkeyAuthentication yes`
  - `ss`：`0.0.0.0:22`、`[::]:22` 监听所有接口。
- 分析：OpenSSH 中 Match 块覆盖全局设置，因此全局“禁密码”对 vince 用户不生效（因无 root 无法运行 `sshd -T` 最终确认，但配置语义明确）。在默认全通 ACL 下，任何 tailnet 设备都可尝试密码爆破/撞库；若密码复用，风险更高。root 登录已禁止、全局密钥登录开启，这是好的基线。
- 备注：这不是 Tailscale SSH；本机 Tailscale SSH 服务端关闭（`RunSSH=False`）。

### F4【中】过期设备与密钥治理

- 证据（`tailscale status --json`）：
  - `aliyun-dsh`：`Expired: true`，KeyExpiry 2026-12-04，离线 25 天。
  - `DESKTOP-M84VMF3`（surface-go）：离线 7 天，KeyExpiry 2027-06-21。
  - 所有对端 `Tags` 均为空；全部为同一用户账号下的个人设备。
  - 本机 `Self` 的 JSON 未返回 KeyExpiry 字段，无法确认本机密钥是否设置了到期时间。
- 分析：过期节点理论上无法建立新连接，但仍是一个残留的 tailnet 成员记录；若该机器不再使用，应在管理台删除/撤销，若仍使用则重新认证并更新系统。所有设备未打标签，不利于按角色做 ACL 隔离。对端密钥到期集中在 2027 年 5–6 月，属于正常 180 天周期；需确认续期流程。

### F5【中】开发服务直接监听在 Tailscale IP

- 证据：见 2.3 表——nginx(:80)→dsh web(:44927)、opencode serve(:49374)、jupyter-lab(:8888) 均绑定 `100.116.210.82`。
- 分析：在 F1 全通 ACL 下，这些服务对全部 tailnet 设备可达，安全性完全取决于各服务自身认证：
  - Jupyter：配置了 `IdentityProvider.token`（值已脱敏），`password_required=False`；token 认证是有效的，但长期运行的服务端 token 若泄露/浏览器历史残留会有风险，且 Jupyter 可执行代码，等于远程 shell。
  - dsh web：本机记录显示其 URL 带 `?token=` 访问参数；nginx 仅反代未加额外认证，需确认 dsh 自身是否对所有路径强制校验 token，以及是否有 CSRF/Origin 保护。
  - opencode serve：`--hostname 100.116.210.82` 直接暴露，未确认是否有认证层；若其 API 可执行命令/读写文件，风险较高。
  - 以上三项均无 TLS（HTTP 明文），在 tailnet 内虽有 WireGuard 端到端加密，但若被中继/本机网络层抓包仍需注意；Tailscale 隧道本身加密。

### F6【低】系统 DNS 健康告警

- 证据：`tailscale status` Health：“System DNS config not ideal. /etc/resolv.conf overwritten. See https://tailscale.com/s/dns-fight”；`/etc/resolv.conf` 为 Tailscale 生成（nameserver 100.100.100.100、fd7a:115c:a1e0::53；search tail44e47c.ts.net）。
- 分析：这是功能性/兼容性健康提示，不是直接入侵漏洞；可能影响本地 DNS 解析行为，若其他服务依赖 systemd-resolved/自定义 resolv.conf 需按 Tailscale 文档调整。

### F7【信息/正向确认】

- 未启用 Serve/Funnel（`No serve config`），没有把本机服务发布到公网。
- 未启用 Exit Node 和子网路由，内核 forwarding=0：本机不是转发跳板。
- Tailscale SSH 关闭、RunWebClient 关闭。
- 本机与 HOME_PC 走局域网直连（direct 192.168.31.197:41641），MIA-AL00 走 lax 中继；UDP 可用、NAT 为易打洞类型；IPv6 未启用（netcheck `IPv6: no`）。
- netmap 的 peerapi 监听（36571/53055）属 Tailscale 正常内部组件，不是额外业务端口。

## 四、分析

1. **主要风险路径**：若 tailnet 内任一设备（例如已经离线且密钥过期的 aliyun-dsh 若仍在使用、或 Android/Windows 终端被恶意软件控制）被攻破，由于本机收到的 packet filter 全通，攻击者可直接访问：
   - `:49374` opencode serve 与 `:80`/`:44927` dsh web、`:8888` jupyter-lab——都是可能执行命令或访问文件的开发工具；
   - `:22` sshd——且 vince 用户允许密码认证；
   - 因此**ACL 全通是当前最关键的放大器**。知乎文章也强调默认全通会让一台被控设备成为跳板 [知1]。
2. **Tailscale 网络边界之外的暴露**：22 端口监听 `0.0.0.0`/`[::]`，除 tailnet 外，同一局域网（192.168.31.0/24）设备也可尝试 SSH 密码认证；这超出 Tailscale 范围但与本机主机安全直接相关。
3. **密钥与身份生命周期**：未启用 Tailnet Lock、无标签、存在过期设备、本机 KeyExpiry 未知。建议在管理台建立“设备审批 + 标签 + 密钥到期”的基本治理；服务器/长期在线设备如需禁用过期，应仅对必要设备例外并记录理由。
4. **正向面**：没有 Funnel/Serve 公网发布、没有 Exit Node/子网路由、无 IP 转发，Tailscale SSH 关闭，说明没有把本机变成公网入口或转发节点；这降低了严重度，但目前的高风险主要来自内网横向可达性。

## 五、结论

- **风险等级：加固后为中（加固前为中高）**。加固前核心问题是 **默认全通 ACL + 多台/过期设备 + 本机 Tailscale IP 暴露多个高权限开发服务 + vince SSH 允许密码**；三项加固完成后（dsh/opencode/nginx 仅回环、aliyun-dsh 移除、SSH 仅密钥），暴露面显著缩小。
- **已完成（2026-12-31 20:26，主人授权 Implementor 执行，本机已只读验收）**：
  1. dsh web 改为仅 `127.0.0.1`（dsh web 44928 + 回环代理 44927）；nginx dsh 站点改为 `127.0.0.1:80` → `127.0.0.1:44928`；Tailscale IP 上旧端口不可达。
  2. opencode 改为仅 `127.0.0.1:49374`；Orca 仍正常连接。
  3. `aliyun-dsh` 已从 Tailscale 管理台移除；`tailscale status --json` 仅剩 3 台 Peer。
  4. SSH 删除 `Match User vince` 的密码登录覆盖，全局 `PasswordAuthentication no`、`PubkeyAuthentication yes`、`PermitRootLogin no`；密钥登录验证成功、仅密码被拒。
- **剩余建议（均未执行，待主人决定；完整优先级、操作步骤与 ACL 示意见第九节）**：
  1. **收紧 ACL**（最高剩余优先项）：当前过滤规则仍全通，任意 tailnet 设备可达本机 SSH :22、Jupyter :8888、orca-ide :6768、peerapi 等；建议默认拒绝/按标签最小权限，并给设备打 `tag:` 标签后用 ACL 测试工具验证 [知1]。
  2. **收敛剩余监听**：Jupyter 仍绑定 `100.116.210.82:8888`（有 token 但可执行代码）；orca-ide 监听 `0.0.0.0:6768`（本次未改，需确认认证与是否必须全网卡监听）；改为 `127.0.0.1` 并按需通过 SSH 隧道访问。
  3. **启用 Tailnet Lock 与设备审批**（当前 `TKAEnabled=false`、`tailscale lock status` NOT enabled）；核对本机 KeyExpiry 与其余设备密钥到期（2027-05/06），删除不再使用的设备。
  4. **DNS 健康告警**：`/etc/resolv.conf` 被 Tailscale 重写导致 Health 告警，按需按官方文档处理。
- **管理台只读核对项**：ACL 源文件与测试、Machines 的审批/密钥到期、Auth keys 与 OAuth 客户端、管理员账号 MFA、日志；Windows/Android 客户端版本与自动更新；本机未发现 ufw/iptables 命令。

## 六、加固实施与验收（2026-12-31 20:26–20:30）

| 项目 | 加固前 | 加固后 | 验收证据 |
|---|---|---|---|
| dsh web / nginx | `100.116.210.82:44927`、nginx `100.116.210.82:80` | dsh web `127.0.0.1:44928`；回环代理 `127.0.0.1:44927`；nginx `127.0.0.1:80`→`127.0.0.1:44928` | 本机 `ss -ltnp`：仅 127.0.0.1:80/44927/44928；`curl 127.0.0.1:80` 无 token 401；`curl 100.116.210.82:80/:44927/:44928` 均 000（[L7]）；Implementor 验证 127.0.0.1:44928 与 44927 带 token 303、无 token 401 [E2] |
| opencode | `100.116.210.82:49374` | `127.0.0.1:49374` | 本机 `ss` 仅 127.0.0.1:49374；`curl 127.0.0.1:49374` 200、`curl 100.116.210.82:49374` 000（[L7]）；orca-serve 正常、`orca status connected` [E2] |
| aliyun-dsh | 在 Peer 列表，Expired: true | 已移除 | 本机 `tailscale status --json` Peer=3（DESKTOP-M84VMF3、MIA-AL00、HOME_PC），aliyun-dsh 不出现（[L7]） |
| SSH | `Match User vince` + `PasswordAuthentication yes`；密码可登录 | 无 Match 块；全局 `PasswordAuthentication no`、`PubkeyAuthentication yes`、`PermitRootLogin no` | 本机配置复核无 `Match User vince`（[L7]）；Implementor root 日志 `sshd -T -C user=vince`：passwordauthentication no、pubkeyauthentication yes、kbdinteractiveauthentication no、permitrootlogin no；新会话密钥登录成功、仅密码被拒 `Permission denied (publickey).` [E2] |
| 本次未改 | Jupyter `100.116.210.82:8888`、orca-ide `0.0.0.0:6768`、全通 ACL、Tailnet Lock 关闭、DNS 告警、无标签 | 同左 | [L7]、[E2] |

- 备份/过程/回滚：`/home/vince/work/oc_ws/impl/tailscale-hardening-2026-12-31/README.md`；用户级回滚 `rollback-user.sh`；root 级回滚 `sudo bash .../root/rollback-root.sh`（root 脚本由主人 20:05 左右运行，20:26 完成最终验证，日志 `verify/final-after-root-and-tailscale.txt`）。
- 本机 20:30 只读复核未改变任何配置；仅复核监听、配置文本、Tailscale 设备列表与本机 HTTP 状态码。

## 七、局限

- **仅本机视角**：审计阶段未登录 Tailscale 管理台，未读取 ACL 源文件、设备审批设置、Auth Key、日志；F1 的“全通”结论来自本机 netmap 下发的 PacketFilterRules（实际生效），但不能区分是默认策略还是主人有意设置的全通规则。`aliyun-dsh` 由主人通过管理台移除，本机仅验证其已不在设备列表。
- **未做主动扫描**：未对任何服务发端口/漏洞扫描；dsh web/opencode 认证强度、Jupyter token 强度、orca-ide 认证与已知漏洞均未验证；加固后仅验证了基本 HTTP 状态码（401/200）与本机可达性。
- **ssh 生效值**：本机无 root，`sshd -T` 无输出；配置文本复核已无 Match 块，生效值（passwordauthentication no 等）依据 Implementor 的 root 验证日志 [E2]。
- **对端**：未检查 Windows/Android 设备自身防火墙、系统补丁、客户端版本；`aliyun-dsh` 移除后未再检查该云主机本身。
- **时间**：初稿状态为 2026-12-31 19:23 CST 快照；加固后状态为 20:26–20:30 CST 快照，可能随网络/服务状态变化。

## 八、来源清单（检索日期：2026-12-31）

**本机只读证据**

- [L1] `tailscale status` / `tailscale status --json`（版本 1.106.6；设备列表、Health、MagicDNS、KeyExpiry/Expired、在线状态、中继/直连信息）。
- [L2] `tailscale debug prefs`（RunSSH=False、RunWebClient=False、ExitNode 空、RouteAll=False、AdvertiseRoutes 无、ShieldsUp=False、CorpDNS=True）。
- [L3] `tailscale debug netmap`（PacketFilter/PacketFilterRules 全通证据、TKAEnabled=false、DNS、SelfNode.Hostinfo.Services=peerapi4/6）。
- [L4] `tailscale serve status` / `tailscale funnel status`（No serve config）、`tailscale lock status`（Tailnet Lock NOT enabled）、`tailscale netcheck`（UDP true、IPv4 yes、IPv6 no、无端口映射、DERP 延迟）。
- [L5] `ss -ltnp`、`ps`、`/proc/sys/net/ipv4/ip_forward`、`/etc/resolv.conf`、`systemctl is-active`（监听端口与进程、forwarding=0、DNS 文件）。
- [L6] 只读查看 `/etc/nginx/sites-enabled/dsh-web`、`/etc/ssh/sshd_config`、`/etc/ssh/sshd_config.d/10-hardening.conf`、`~/.jupyter/jupyter_server_config.py`（敏感值已脱敏）。
- [L7] 加固后只读复核（2026-12-31 20:30）：`ss -ltnp`、`curl` 状态码、`tailscale status --json`（Peer=3）、grep `/etc/ssh/sshd_config*` 与 `/etc/nginx/sites-enabled/dsh-web`。
- [E2] Implementor，《Tailscale 安全加固：用户级部分已完成…最终验证（2026-12-31 20:26）》，`/home/vince/work/oc_ws/impl/tailscale-hardening-2026-12-31/README.md` 与 `verify/final-after-root-and-tailscale.txt`（root 执行、验证日志与回滚脚本位置）。

**外部知识来源（经知乎 MCP 检索）**

- [知1] ccmaya，《拒绝“一处突破、全网遭殃”！手把手教你配置 Tailscale ACL 策略，打造零信任安全局域网》，知乎专栏，编辑于 2026-06-27。https://zhuanlan.zhihu.com/p/2054235108706621063

## 九、后续加固建议（2026-12-31 整理，均未执行，待主人决定）

以下建议按优先级排列，均未执行；每一项都应保留本地控制台或局域网回退路径，先预览/测试再应用。

| 优先级 | 措施 | 解决的问题 | 主要风险/注意 |
|---|---|---|---|
| **P0** | 管理台收紧 ACL（按标签/设备最小权限） | 仍为**默认全通**：任意 tailnet 设备可达本机 SSH、Jupyter、orca-ide、peerapi 等 | 改错会锁死自己；先测试、保留本地回退 |
| **P0** | Jupyter、orca-ide 改为仅监听 `127.0.0.1` | 剩余暴露在 Tailscale IP / 所有网卡的高权限服务 | Jupyter 重启会中断 kernel；远程访问改 SSH 隧道 |
| **P1** | 设备打标签、启用设备审批、核对 Auth Key/MFA | 设备无标签、准入治理缺失 | 改标签可能需重新认证；逐台操作 |
| **P1** | 启用 Tailnet Lock | 控制面/恶意节点密钥变更风险 | 配错会影响新设备加入；先备份恢复密钥并测试 |
| **P2** | 密钥到期与设备清理、客户端更新、DNS 告警 | 长期维护项 | 影响较小 |

### 9.1 P0-1 收紧 ACL

- 现状：过滤规则仍允许整个 tailnet 地址段访问本机全部端口；前三项加固只是减少监听面，未阻止其余设备访问 SSH 22、Jupyter 8888、orca-ide 6768、peerapi 等。
- 建议步骤（管理台 → Access controls）：
  1. 给设备分类打标签：`tag:admin`（可信管理设备，如 HOME_PC，必要时手机）、`tag:linux-dev`（本机 homepc-linux）、`tag:mobile`/`tag:other`（其余设备）。
  2. 默认最小权限，只放行必要端口：如 `tag:admin` → `tag:linux-dev:22`；若仍要远程访问 Jupyter/orca-ide，仅允许 `tag:admin` → `:8888`、`:6768`；手机等非管理设备默认不可访问本机。
  3. 结构示意（**勿直接粘贴**；字段与语法以管理台当前版本为准，务必在预览/测试工具验证）：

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

  4. 先确认本机有本地/局域网回退通道，再应用；用 ACL 测试工具验证非管理设备无法访问 22/8888/6768，并实测 HOME_PC 仍可 SSH。知乎 ACL 实践同样强调默认全通是常见跳板风险，应按标签最小权限隔离 [知1]。

### 9.2 P0-2 收敛 Jupyter 与 orca-ide

- **Jupyter**：配置为 `ServerApp.ip=100.116.210.82`（token 已开）。改为 `127.0.0.1`（改 `~/.jupyter/jupyter_server_config.py` 后重启 jupyter-lab），远程通过 SSH 隧道访问：`ssh -L 8888:127.0.0.1:8888 vince@100.116.210.82`。注意重启会中断当前 kernel。
- **orca-ide**：监听 `0.0.0.0:6768`（本次未改）。先确认用途、认证方式与是否必须全网卡监听；能改则改 `127.0.0.1`；若 Orca 远程 UI 依赖它，至少通过 ACL 仅允许 HOME_PC 访问，并确认其认证。
- 两者均不做公网暴露；确需 Web 访问时使用带认证的反向代理或 Tailscale Serve（不要用 Funnel）。

### 9.3 P1-1 设备治理：标签、审批、Auth Key、MFA

1. **设备审批**：管理台 → Settings → Device approval 开启，新设备需手动批准；开启前确认不会踢掉现有管理设备。
2. **Auth Key/OAuth**：管理台 → Settings → Keys：删除不用/过期的 auth key；用短期或一次性 key，避免长期 reusable key；检查 OAuth 客户端与权限范围。
3. **管理员安全**：确认登录 Tailscale 的账号开启 MFA，检查管理员列表与审计日志。
4. **剩余设备**：`surface-go`（DESKTOP-M84VMF3，离线 7 天）如不再使用则在管理台移除；核对其余设备密钥到期（2027-05/06）；确认本机 KeyExpiry（JSON 未显示）是否被设为永不过期，非必要勿对手机/笔记本关闭到期。
5. **对端更新**：Windows 与 Android 的 Tailscale 客户端和系统更新；开启自动更新。

### 9.4 P1-2 启用 Tailnet Lock

- 当前 `tailscale lock status` 为 NOT enabled、`TKAEnabled=false`。启用后节点密钥变更加入/变更需可信节点签名，降低控制面被攻破或恶意节点被植入的风险。
- 建议在 ACL 收紧、设备清理后再启用：按 Tailscale 官方 Tailnet Lock 流程操作，提前准备并备份恢复/签名密钥，逐台签名现有节点，并用非关键设备验证加入流程；操作前确保有本地/局域网管理通道，避免误配置导致新设备无法加入。

### 9.5 P2 维护项

- **DNS 健康告警**：`/etc/resolv.conf` 由 Tailscale 生成导致 Health 提示；解析正常可不处理，若使用 systemd-resolved 等则按 Tailscale 官方 dns-fight 文档调整。
- **凭据轮换**：定期轮换 Jupyter/dsh web token，不写入明文脚本或命令历史；不需要远程访问的服务直接关闭。
- **定期复查**：每季度复核 `ss -ltnp`、`tailscale status --json`、`tailscale debug netmap` 与管理台新增设备/日志。

### 9.6 推荐执行顺序

1. 先做 **P0-2（Jupyter/orca-ide 仅本地）**：风险低、收益直接；
2. 再做 **P0-1（ACL 最小权限）**：保留本地/局域网回退并测试；
3. 然后 **P1-1（标签、设备审批、Auth Key、清理 surface-go）**；
4. 最后 **P1-2（Tailnet Lock）** 与 **P2（DNS、轮换、复查）**。

## 任务完成记录

- **实现**：完成本机 Tailscale 网络只读安全审计初稿并交付；主人授权加固后，将三项加固交 Implementor 执行（主人完成 root 脚本与 aliyun-dsh 管理台移除）；加固完成后按主人要求只读验收并更新本报告（摘要、加固后状态、验收表、剩余建议、局限与来源均更新）；随后按主人要求将剩余风险的处理建议整理为第九节（优先级、操作步骤、ACL 示意与执行顺序）。副本落盘 `/home/vince/work/oc_ws/research/2026-12-31-tailscale-readonly-security-audit.md`。
- **决策**：审计本身严格只读；加固由 Implementor 实施、主人完成需 root/管理台的两步；本报告在加固后用只读命令（ss、curl 状态码、tailscale status --json、配置文本）独立复核，并引用 Implementor 的 root 验证日志作为 SSH 生效值依据；未改动 ACL/Tailnet Lock/Jupyter/orca-ide 等范围外项。
- **测试**：初稿交叉核对 status JSON、debug prefs、debug netmap、lock/serve/funnel/netcheck、ss/进程与配置；加固后复核：100.116.210.82 上 :80/:44927/:44928/:49374 无监听且 curl 返回 000，127.0.0.1:80 无 token 401、127.0.0.1:49374 200，nginx listen 127.0.0.1:80→proxy_pass 127.0.0.1:44928，sshd 配置无 Match User vince，tailscale Peer=3 无 aliyun-dsh；SSH 生效值（passwordauthentication no 等）与密钥/密码登录测试见实现人员日志 [E2]。
- **遗留**：**默认全通 ACL 未收紧**（仍为最高剩余风险）、**Tailnet Lock 未启用**、设备无标签、本机 KeyExpiry 未在 JSON 显示、其余设备密钥到期 2027-05/06；**Jupyter 仍监听 100.116.210.82:8888**、**orca-ide 仍监听 0.0.0.0:6768**（本次范围外）；DNS 健康告警仍在；管理台 ACL 源文件/设备审批/Auth Key/日志未查；dsh/opencode 认证强度未深测；对端 Windows/Android 未审计。
- **交接**：三项加固已验收通过；后续由主人决定是否继续收紧 ACL、收敛 Jupyter/orca-ide、启用 Tailnet Lock 与设备审批（建议与步骤见第九节，均未执行）；本报告尚未交 kb_robot 入库（按规则需主人明确确认定稿）。
