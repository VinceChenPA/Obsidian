---
tags:
  - type/note
created: 2026-05-14
updated: 2026-12-26
status: done
source: 98.Raw/2026-12-16-opencode-release-notes-2.4.4-to-2.5.1.md
---
# opencode 版本记录

| 日期 | 机器 / 副本 | 版本 | 备注 |
|------|------|------|------|
| 2026-05-14 | 未标注（历史） | 1.14.50 | 从 1.14.39 升级（npm 全局安装） |
| 2026-09-25 | 未标注（历史） | **2.0.16** | 迁移到 V2（官方 curl installer）。插件 API、Server API、CLI 配置均有破坏性变化，详见 [[03.Engineering/Common_Area/Linux/opencode-v2-migration\|opencode V1→V2 迁移记录]] |
| 2026-10-20 | **阿里云副本**（用户 2026-12-17 确认；12-11 另一副本补录） | 2.1.0 | 上游发布首个 V2 稳定线（GitHub tag `v2.1.0`）；该副本曾升级并留有备份（已清理） |
| 约 2026-11-10 | **阿里云副本**（用户 2026-12-17 确认；12-11 另一副本补录） | 2.2.6 | 该副本升级（`~/.opencode/bin/opencode.2.2.6.bak` 的 mtime 为 2026-11-10）；上游 `v2.2.6` 发布于 2026-11-06 |
| 2026-12-05 | **阿里云副本**（用户 2026-12-17 确认归属） | **2.4.5** | 从 **2.2.6** 升级（`opencode upgrade` 自动走 curl 通道）。**2.4.x CLI 变化**：`run` 用位置参数传消息（无 `-p`）、`mcp list`/`plugin list` 需服务运行中（stopped 时会误报空）、`--archived` 可让脚本化会话不进列表 |
| 2026-12-16 | **个人主机**（Debian 13 trixie，hostname `vince`，15 GB，本机实测） | **2.4.3** | `opencode --version` → `opencode v2.4.3`；`~/.opencode/bin/` 仅 `opencode`（mtime 2026-12-02）、`opencode2` 包装、`opencode.2.4.2.bak`（无 2.2.6 备份、无 2.4.5 痕迹）。与阿里云副本 2.4.5 不冲突：是两处不同机器的状态（2026-12-17 按「跨副本状态校验」归因）。**已被 2026-12-16 22:03 升级至 2.5.1 取代** |
| 2026-12-16 22:03 | **个人主机**（Debian 13 trixie，hostname `vince`，15 GB，本机实测） | **2.5.1** | 当晚 `opencode upgrade` 升级：`~/.opencode/bin/` 目录与 `opencode2` mtime 2026-12-16 22:03:31，二进制 274,344,112 字节（原 275,695,792）；2026-12-17 复查 `opencode --version` → `opencode v2.5.1`（上游最新，落后 0）。**已被 2026-12-23 前后升级至 2.6.7 取代（见下行）** |
| 2026-12-26 | **个人主机**（Debian 13 trixie，hostname `vince`，15 GB，本机实测） | **2.6.7** | 2026-12-26 复查 `opencode --version` → `opencode v2.6.7`，`opencode upgrade` 提示 `2.6.7 is already installed`；`~/.opencode/bin/opencode2` 包装脚本 mtime 2026-12-23 16:35；上游 `v2.6.7` 发布于 2026-12-22（GitHub Releases 2026-12-26 查询） |

## 各副本当前版本（按机器分别记录，勿互相覆盖）

| 机器 / 副本 | 观测日期 | 版本 | 依据 |
|---|---|---|---|
| 个人主机（Debian 13 trixie，hostname `vince`，15 GB） | 2026-12-26 | **2.6.7** | 本机 `opencode --version` → `opencode v2.6.7`；`opencode upgrade` 提示 2.6.7 已安装（2026-12-23 前后由 2.5.1 升级；`opencode2` mtime 2026-12-23 16:35） |
| 阿里云副本（阿里云 Debian 13，2 核 1.6 GB） | 2026-12-05 | **2.4.5** | 另一副本 2026-12-11 补录，用户 2026-12-17 确认归属；本机无法复核 |

通用（与机器无关）：

- 路径: `~/.opencode/bin/opencode`（`opencode` 命令解析到它）
- 安装方式: 官方 curl installer（单文件 ELF 二进制）
- 升级方式: `opencode upgrade [<ver>]`（不带版本号升最新）
- 管理命令: `opencode service status|restart`、`opencode mcp list`、`opencode plugin list`、`opencode debug config|paths`、`opencode session list`、`opencode run [<message...>]`
- V2 已移除 `opencode db` 子命令（记忆表改用 node:sqlite 直连）
- npm 源: `https://registry.npmmirror.com`（淘宝镜像）
- 上游最新（2026-12-26 复查 GitHub releases）：**v2.6.7**（2026-12-22 发布）。个人主机 2.6.7 已是最新；阿里云副本记录停在 2.4.5（最后复核 2026-12-05，本机无法复核其现状）

## v2.4.4–v2.5.1 更新要点（2026-12-16 复查；原文见 [[98.Raw/2026-12-16-opencode-release-notes-2.4.4-to-2.5.1|release notes raw]]）

| 版本 | 发布日 | 要点 |
|---|---|---|
| v2.4.4 | 12-03 | HTTP 钩子可自定义模型响应（`session.http.request` 设 `event.response`）；设置面板独立窗口 + 5 色色卡主题选择器；粘贴 session ID / `opencode://session/<id>` 深链跳转；Gemini·DeepSeek 默认头超时提到 10 分钟；ripgrep 15.2.0 |
| v2.4.5 | 12-04 | **MCP 断线自愈**（服务器掉线工具列表保留、下次调用重连，`mcp_resilience` 实验开关移除）；Desktop 问题交互 UI + 自动化「Run now」；无默认模型时 `run` 自动用最近会话的模型；ripgrep 16.0.0 |
| v2.4.6 | 12-08 | Gemini native 路径**音视频读取**（15 种格式，滚动配额 60MiB/4 段 → 30MiB/2 段）；媒体/超大请求自动裁剪恢复；Desktop 粘贴图片生成 `@filename` 提及；`experimental.server.pair` 可禁远程配对 |
| v2.5.0 | 12-09 | **远程 MCP 按配置跨目录复用一条连接**（`pool: false` 关）；Copilot Auto 三档（Efficiency / Balance / Intelligence）；revert 从指令状态快照恢复并保留 prompt cache；**升级注意**：`plugin.use` 收紧——Git/URL 插件要精确来源白名单，`allow acme-*` 通配不再匹配，`deny *` 下直接拦 |
| v2.5.1 | 12-09 | Desktop 多标签性能；模型/agent 选择器跟随其他客户端；Claude Agent 配额用尽报 quota 错误不重试；MCP Apps `ui://` 资源不进模型资源列表；修 revert 位置 / OpenAI 结构化拒答 / Code Mode 子调用 |

- 旁支（与 v2 正式线分开，不用跟）：`opencode-native 0.1.0-preview.1..6`（tag 前缀 `cli-rs-`，12-08～12-11，Rust CLI 预览线）、`process-daemon v0.6.1`（12-11）
- 升级：`opencode upgrade`（或 `opencode upgrade 2.5.1`）；升级前 `opencode plugin list` 看有无非 npm registry 的 Git/URL 插件（受 2.5.0 策略收紧影响）
- 沙箱限制（个人主机 DSH 会话，2026-12-16 实测）：`~/.opencode/bin` 与 `~/.local/share/opencode` 在 DSH 写入边界外，升级须在真实终端跑

## 遗留 V1（勿用于当前数据）

- 系统级 `/usr/bin/opencode` 仍为 1.14.50（npm 全局）；V1/V2 共享 `~/.local/share/opencode/opencode.db`，旧版 `run` 会报 `Session not found` / `Unexpected server error`
- 历史 npm 全局用户级路径 `~/.npm-global/bin/opencode` 已不存在

## 历史安装信息（V1，已废弃）

- 路径: `/usr/lib/node_modules/opencode-ai/`
- 二进制: `/usr/bin/opencode` → `../lib/node_modules/opencode-ai/bin/opencode`
- 升级命令: `sudo npm install -g opencode-ai@latest`
