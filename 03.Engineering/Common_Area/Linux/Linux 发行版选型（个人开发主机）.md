---
tags:
  - type/note
  - Linux
  - Debian
  - 发行版选型
  - Agent宿主
created: 2026-11-29
updated: 2026-11-29
status: done
source: 98.Raw/2026-11-29-linux主机选型与迁移.md
---
# Linux 发行版选型（个人开发主机）

面向「一个人维护、本地主机、要同时跑桌面与 coding agent、无独立显卡」的选型决策。结论先行：**Debian 13 (trixie)**。

## 决策表

| 条件 | 选择 | 理由 |
|---|---|---|
| **默认：本地主机 + 桌面 + agent，无独显** | **Debian 13** | 稳定、无 snap、无驱动地狱、与已有服务器环境一致 |
| 有 NVIDIA/AMD 独显、要跑本地模型 | Ubuntu 26.04 LTS | 原生 CUDA/ROCm、`ubuntu-drivers autoinstall`、内核 7.0 |
| 追新工具链、愿每年升级两次 | Fedora 44 | 半年一发，编译器/内核/systemd 最新 |
| 重度 Docker/K8s、要上游对齐 | Fedora / CachyOS | Podman、cgroup v2、SELinux 原生 |
| 装了就不动、跑服务器/旧机 | Debian stable | 最少折腾 |
| 永远最新、完全掌控 | Arch | **不是「友好」**，会为发行版 debug |

## 关键判断

- **agent 需要的「新」不来自发行版**：dsh 0.2.2+ 要 Node ≥ 24.9，系统 node 是 22.x，一律用用户级 Node（`~/.local/node-vXX` 或 nvm/fnm/volta）。Python 同理用 uv。
- **Playwright/Chromium 依赖是 agent 宿主的第一硬需求**：`npx playwright install-deps chromium`。Ubuntu 的 apt 源最全，Debian 13 可直接用。
- **landlock 沙箱**（dsh 用）要求内核 ≥ 6.2：Debian 13 是 6.12，满足。
- **无独显 = 没有 DKMS 风险**：核显在 mesa 上开箱即用，内核随便升。
- **别把 agent 塞 Docker**：dsh 自带 landlock + systemd-run，已做文件级隔离；放容器反而要解决本地 MCP（127.0.0.1）、浏览器登录态、systemd 集成，维护成本高于收益。策略是 **agent 裸跑 + landlock，媒体/服务类才用 Docker**。

## 桌面选择

| 桌面 | 内存 | 建议 |
|---|---|---|
| **KDE Plasma** | ~800MB–1G | ✅ 首选，比 GNOME 轻，核显流畅 |
| GNOME | ~1.2–1.5G | agent 宿主不必要，吃内存 |
| XFCE | ~400–500MB | 极致省内存可选 |

## 不选 Fedora 做 agent 宿主的三个理由

1. SELinux 默认 enforcing，挡 dsh 在 workspace 外读写，要逐条放行。
2. Playwright 系统依赖偶有缺包，要手动补。
3. 半年一次大版本升级，每次都要重验服务；NVIDIA 走 akmod，内核更新可能编译失败。

## 相关

- [[03.Engineering/Common_Area/Linux/Linux 主机落地清单（分区·固件·NTFS·迁移）|Linux 主机落地清单]]
- [[03.Engineering/Common_Area/AI/DeepSeek Harness 最佳实践|DeepSeek Harness 最佳实践]]
- [[03.Engineering/Common_Area/Linux/opencode-web-setup|opencode web 部署]]
