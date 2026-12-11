---
tags:
  - type/note
created: 2026-05-14
updated: 2026-12-11
status: done
source:
---
# opencode 版本记录

| 日期 | 版本 | 备注 |
|------|------|------|
| 2026-05-14 | 1.14.50 | 从 1.14.39 升级（npm 全局安装） |
| 2026-09-25 | **2.0.16** | 迁移到 V2（官方 curl installer）。插件 API、Server API、CLI 配置均有破坏性变化，详见 [[03.Engineering/Common_Area/Linux/opencode-v2-migration\|opencode V1→V2 迁移记录]] |
| 2026-10-20 | 2.1.0 | 上游发布首个 V2 稳定线（GitHub tag `v2.1.0`）；本机曾升级并留有备份（已清理） |
| 约 2026-11-10 | 2.2.6 | 本机升级（`~/.opencode/bin/opencode.2.2.6.bak` 的 mtime 为 2026-11-10）；上游 `v2.2.6` 发布于 2026-11-06 |
| 2026-12-05 | **2.4.5** | 从 **2.2.6** 升级（`opencode upgrade` 自动走 curl 通道）。**2.4.x CLI 变化**：`run` 用位置参数传消息（无 `-p`）、`mcp list`/`plugin list` 需服务运行中（stopped 时会误报空）、`--archived` 可让脚本化会话不进列表 |

## 当前版本（V2.4.5，2026-12-05 起）

- 路径: `~/.opencode/bin/opencode`（`opencode` 命令解析到它）
- 安装方式: 官方 curl installer（单文件 ELF 二进制）
- 升级方式: `opencode upgrade [<ver>]`（不带版本号升最新）
- 管理命令: `opencode service status|restart`、`opencode mcp list`、`opencode plugin list`、`opencode debug config|paths`、`opencode session list`、`opencode run [<message...>]`
- V2 已移除 `opencode db` 子命令（记忆表改用 node:sqlite 直连）
- npm 源: `https://registry.npmmirror.com`（淘宝镜像）
- 上游最新（2026-12-11 查 GitHub tags）：**v2.5.1**（2026-12-09 发布，另有 v2.4.6 于 2026-12-08）；本机停在 2.4.5，未升级

## 遗留 V1（勿用于当前数据）

- 系统级 `/usr/bin/opencode` 仍为 1.14.50（npm 全局）；V1/V2 共享 `~/.local/share/opencode/opencode.db`，旧版 `run` 会报 `Session not found` / `Unexpected server error`
- 历史 npm 全局用户级路径 `~/.npm-global/bin/opencode` 已不存在

## 历史安装信息（V1，已废弃）

- 路径: `/usr/lib/node_modules/opencode-ai/`
- 二进制: `/usr/bin/opencode` → `../lib/node_modules/opencode-ai/bin/opencode`
- 升级命令: `sudo npm install -g opencode-ai@latest`
