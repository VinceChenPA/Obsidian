---
created: 2026-12-27
updated: 2026-12-27
tags:
  - type/note
  - ai
  - local-inference
  - small-language-models
  - qwen
  - resource-estimation
status: done
source: 98.Raw/2026-12-27-qwen3.5-0.8b-系统资源占用.md
---

# Qwen3.5 0.8B 本地部署资源占用

> 一句话：**Qwen3.5-0.8B 非常轻量，本机（i5-3570K 4 核 / 仅 AVX、15 GiB 内存、无独显、49 GB 可用磁盘）内存与磁盘完全够用，唯一需要实测的是速度。** 日常 4K–8K 上下文、非 Thinking、常驻约 1.5–2.5 GB 内存；纯文本 Q4_K_M 约 1.0–1.8 GB；即便开满 256K 上下文估算也约 4.7–5.5 GB。
>
> 来源：研究型学者定稿报告《本地部署和运行 Qwen3.5 0.8B 的系统资源占用》（2026-12-27，主人已确认定稿，未安装/未实测）。原文见 [[98.Raw/2026-12-27-qwen3.5-0.8b-系统资源占用|报告原文 raw]]。本页“本机”均指个人主机 `vince` 2026-12-27 只读观测，不代表其他副本/机器。相关：[[03.Engineering/Common_Area/AI/小模型-本地运行与选型|小模型本地运行与选型]]。

## 1. 结论速览

| 资源 | 估算（纯 CPU，本机） |
|---|---|
| **磁盘（一次性）** | Ollama `qwen3.5:0.8b` **1.2–1.3 GB**（Q8_0 主模型 812 MB + BF16 视觉投影器 207 MB + Q8_0 草稿 303 MB；MLX 1.2 GB / llamacpp 1.3 GB）；纯文本 GGUF Q4_K_M **约 0.53 GB**，Q8_0 约 0.83 GB，BF16 约 1.5 GB；看图另加约 0.2 GB 视觉投影器 |
| **内存（短上下文 4K–8K）** | llama.cpp 纯文本 Q4_K_M **约 1.0–1.8 GB**；Ollama 默认 Q8_0 含视觉/草稿 **约 1.6–2.5 GB** |
| **内存（长上下文）** | 128K 约 3.2–4.1 GB；256K 约 4.7–5.5 GB（Ollama 默认包估算）；KV cache FP16 128K≈1.5 GiB、256K≈3 GiB，KV 用 q8_0 可减半 |
| **显存（本机无 GPU）** | 若有 GPU：Q4_K_M 8K 约 1.2–1.9 GiB；Q8_0 8K 约 2.1 GiB；BF16 8K 约 2.8 GiB；≥4 GB 显存可轻松容纳 |
| **CPU** | 生成/预填充时占满 4 线程（约 300–400% CPU）；空闲不占。速度推断 Q4_K_M 约 5–15 t/s（未实测），长提示预填充需数十秒到数分钟 |
| **释放时机** | Ollama `/bye` 后约 5 分钟自动停止并释放；`ollama stop qwen3.5:0.8b` 立即释放 |

## 2. 模型结构与 KV Cache 公式

- Qwen3.5-0.8B config：24 层，hidden_size 1024，词表 248,320，`tie_word_embeddings=true`；`num_attention_heads=8`、`num_key_value_heads=2`、`head_dim=256`；`full_attention_interval=4`，**18 层 linear_attention（Gated DeltaNet）+ 6 层 full_attention**；`max_position_embeddings=262144`；状态精度 float32。
- 视觉编码器 ViT：12 层、宽 768，含投影器约 101M 参数（Ollama 视觉 blob 约 207 MB）；权重发布 BF16。
- **KV Cache 公式**（batch=1，FP16）：6 个全注意力层 × K/V 2 × 2 KV 头 × 256 维 × 2 字节 × T = **12,288×T 字节 = 12 KiB/token**；18 个 DeltaNet 层递归状态固定约 **18 MiB**，不随上下文增长。

| 上下文长度 | 4K | 8K | 16K | 32K | 64K | 128K | 256K |
|---|---|---|---|---|---|---|---|
| KV Cache（FP16） | 48 MiB | 96 MiB | 192 MiB | 384 MiB | 768 MiB | 1.5 GiB | 3 GiB |
| KV Cache（q8_0，约减半） | 24 MiB | 48 MiB | 96 MiB | 192 MiB | 384 MiB | 0.75 GiB | 1.5 GiB |

## 3. 内存占用综合估算（含权重+KV+约 0.3–0.8 GB 运行时，非实测）

| 运行方式 | 磁盘 | 4K | 8K | 32K | 128K | 256K |
|---|---|---|---|---|---|---|
| llama.cpp 纯文本 Q4_K_M | ≈0.53 GB | 1.0–1.6 GB | 1.0–1.7 GB | 1.3–2.0 GB | 2.4–3.1 GB | 3.9–4.6 GB |
| llama.cpp 纯文本 Q8_0 | ≈0.83 GB | 1.3–1.9 GB | 1.4–2.0 GB | 1.7–2.3 GB | 2.8–3.5 GB | 4.3–5.0 GB |
| Ollama 默认 Q8_0+视觉+草稿 | 1.2–1.3 GB | 1.6–2.5 GB | 1.6–2.6 GB | 2.0–2.9 GB | 3.2–4.1 GB | 4.7–5.6 GB |
| 原始 BF16（text） | ≈1.5 GB | 2.2–2.9 GB | 2.2–2.9 GB | 2.5–3.2 GB | 3.7–4.4 GB | 5.2–6.0 GB |

> 草稿模型（303 MB）未启用可少约 0.3 GB；KV 用 q8_0 时 128K/256K 再减约 0.75/1.5 GiB；实际以 `ps`/`ollama ps` 为准。

## 4. 本机分析与设置建议

- 内存大头是**权重**，短上下文时 KV 几乎可忽略；只有拉到 128K/256K 才成为主要增量。
- 本机 15 GiB/约 12 GiB 可用，即使 Ollama 默认包 + 256K 也仅约 5 GB；日常 8K 约 2 GB，开浏览器等日常软件无压力。
- 49 GB 磁盘足够放多种量化版本；Ollama 安装/日志只占少量。
- CPU 是唯一瓶颈：4 核 Ivy Bridge、仅 AVX、DDR3、无 GPU；0.8B 参数小、带宽压力低，但预计速度处于“可用但偏慢”区间，需实测。
- 推荐：
  1. 日常上下文限 **4K–8K**（内存约 1.5–2.5 GB，速度最佳），不建议开满 256K；
  2. 最轻最快用 **llama.cpp Q4_K_M**（约 1 GB 内存、0.53 GB 磁盘）；要开箱即用/多模态用 **Ollama 默认包**（1.3 GB 磁盘、约 1.6–2.5 GB 内存）；
  3. 保持 **非 Thinking** 模式（开启会更慢、输出更多 token；可用 `--chat-template-kwargs '{"enable_thinking":true}'` 显式开启）；
  4. 限制线程 3–4（`-t 4`），避免超额分配；
  5. 不用时 `ollama stop qwen3.5:0.8b` 立即释放内存。
- 模型加载后常驻内存/文件缓存，运行中基本不再大量读盘；SSD 可缩短加载时间。图片输入会增加视觉编码器计算与图像 token KV，CPU 更慢，内存增幅通常数百 MB。

## 5. 资料冲突与差异

1. **下载体积 600 MB vs 1.2–1.3 GB**：知乎“米酱”称约 600 MB（接近纯文本 Q4_K_M GGUF 532.5 MB，可能是不含多模态/旧版口径）；Ollama 官方 tag 页为 1.2–1.3 GB（文本 812 MB + 视觉 207 MB + 草稿 303 MB），以官方分项为准。
2. **KV 数量级**：知乎“虞大胆”称 Qwen3.5 32K KV 约 1 GB、256K 约 8 GB，那是大型 MoE 架构（8 个全注意力层）的数值；0.8B 是 6 个全注意力层、2 KV 头×256 维，公式为 32K=384 MiB、256K=3 GiB，不可套用。
3. **“3 GB 内存就够” vs 4.7–5.5 GB（256K）**：前者是短上下文/低量化（UD-Q2_K_XL）口径，与开满 256K 不是同一场景。
4. **Q4_K_M@8K 0.61 GiB vs 1.85 GiB**：StudioTV 只算权重+KV+状态，MLHive 已含约 0.74 GiB 运行时缓冲；本页用区间。
5. **Ollama 1.2 GB vs 1.3 GB**：MLX 1.2 GB / llamacpp 1.3 GB（含 303 MB 草稿），同一 tag 不同后端构建。

## 6. 局限（未实测）

- 遵照“先不用做实验”，未安装 Ollama/llama.cpp，未实测 RSS/CPU/token/s；内存总量为基于官方 blob、架构公式与第三方计算器的估算（误差主要来自运行时 0.2–0.8 GB）。
- 速度区间 5–15 t/s 是外推，可能偏离实际。
- 未覆盖多并发内存倍增、图片/视频 token 开销、微调显存、LM Studio/vLLM 等其他运行时。

## 7. 来源

- 完整 17 项来源清单与任务记录见 [[98.Raw/2026-12-27-qwen3.5-0.8b-系统资源占用|报告原文 raw]]
- 报告落盘位置：`~/work/oc_ws/research/2026-12-27-qwen35-08b-resources.md`
- 本报告无内嵌配图（按入库规则无需补抓图）。
