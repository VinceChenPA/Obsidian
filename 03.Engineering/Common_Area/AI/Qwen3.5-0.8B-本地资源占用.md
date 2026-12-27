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
  - benchmark
status: done
source: 98.Raw/2026-12-27-qwen3.5-0.8b-系统资源占用.md
---

# Qwen3.5 0.8B 本地部署资源占用

> 一句话：**Qwen3.5-0.8B 在本机（i5-3570K 4 核 / 仅 AVX、15 GiB 内存、无独显、49 GB 可用磁盘）实测可运行：内存与磁盘绰绰有余，短回复速度可用，主要等待成本是长提示词预填充。** 首选 **llama.cpp Q4_K_M**（4K/8K 生成 18.6/13.3 t/s，峰值 RSS 0.93/1.06 GB，运行时仅 63.5 MB）；Ollama 默认包更省事、可多模态，但 4K/8K 生成 9.1/9.4 t/s、运行时解压 2.76 GB、峰值 RSS 1.89/2.22 GB。
>
> 来源：研究型学者定稿报告《本地部署和运行 Qwen3.5 0.8B 的系统资源占用》**修订版**（2026-12-27，按工程实施人员本机实测校准，主人已明确确认入库）。原文见 [[98.Raw/2026-12-27-qwen3.5-0.8b-系统资源占用|报告原文 raw]]；实测原始数据见 `~/work/oc_ws/impl/qwen35-08b-bench/README.md`（[E1]）。本页“本机”均指个人主机 `vince` 2026-12-27 的实测/只读观测，不代表其他副本/机器。相关：[[03.Engineering/Common_Area/AI/小模型-本地运行与选型|小模型本地运行与选型]]。
>
> 更新说明：初稿（纯估算，速度推断 5–15 t/s、Ollama 运行时磁盘低估）已于同日入库（commit 34308f6）；本页与 raw 已按修订版替换。

## 1. 结论速览（本机实测 RSS 与速度）

| 资源 | 实测/估算 |
|---|---|
| **模型磁盘** | Ollama `qwen3.5:0.8b` blobs **1.322 GB**（文本 Q8_0 812 MB + 视觉投影器 BF16 207 MB + MTP 草稿 Q8_0 303 MB）；纯文本 GGUF Q4_K_M **532.52 MB**，Q8_0 811.84 MB，视觉投影器 207.35 MB，BF16 约 1.5 GB |
| **运行时磁盘** | llama.cpp b13731 预编译包 **63.5 MB**；**Ollama v0.40.26 官方包解压后 2.76 GB**（下载包 1.757 GB；含约 2.5 GB 本机纯 CPU 用不到的 CUDA/Vulkan 库）。Ollama 模型+运行时总计约 4.1 GB |
| **内存（4K/8K，纯 CPU）** | llama.cpp Q4_K_M 请求峰值 **0.93/1.06 GB**（空闲 0.75/0.80 GB）；Q8_0 峰值 **1.21/1.34 GB**；Ollama 默认包峰值 **1.89/2.22 GB**（空闲 1.71/1.81 GB） |
| **内存（256K）** | llama.cpp Q4_K_M 空闲总 RSS **3.92 GB**（3736 MiB）；Ollama 默认包 256K 未实测，推算约 4.7 GB |
| **KV Cache** | **12 KiB/token（FP16）** 实测逐点证实：4K/8K/32K/128K/256K = 48/96/384/1536/3072 MiB；递归状态实测 **19.27 MiB**（常数） |
| **CPU** | 生成/预填充时 4 核跑满：平均 **385–394% CPU**（采样峰值 412–435%），空闲 0% |
| **兼容性** | **llama.cpp b13731 与 Ollama v0.40.26 官方预编译包均可在本机仅 AVX 环境直接运行**，自动加载 `libggml-cpu-ivybridge.so`，无需 AVX2/FMA，也无需自编译 |
| **速度（llama.cpp Q4_K_M）** | 短上下文解码 **25.4 t/s**；4K（3972 token）预填充 110 t/s、TTFT **36.2 s**、生成 **18.6 t/s**；8K（7987 token）预填充 98.9 t/s、TTFT **80.9 s**、生成 **13.3 t/s** |
| **速度（llama.cpp Q8_0 / Ollama）** | Q8_0：短上下文 18.9 t/s，4K/8K 生成 14.9/11.0 t/s，TTFT 50.2/111.2 s；Ollama 默认包：4K/8K 生成 **9.1/9.4 t/s**，TTFT **59.4/136.7 s** |
| **显存（估算，本机无 GPU）** | Q4_K_M 8K 约 1.2–1.9 GiB；Q8_0 8K 约 2.1 GiB；BF16 8K 约 2.8 GiB；≥4 GB 显存可轻松容纳 |
| **释放时机** | Ollama `/bye` 后约 5 分钟自动卸载释放；`ollama stop qwen3.5:0.8b` 立即释放；llama.cpp 模型加载约 1.0–1.1 s |

## 2. 模型结构与 KV Cache 公式（被实测证实）

- Qwen3.5-0.8B config：24 层，hidden_size 1024，词表 248,320，`tie_word_embeddings=true`；`num_attention_heads=8`、`num_key_value_heads=2`、`head_dim=256`；`full_attention_interval=4`，**18 层 linear_attention（Gated DeltaNet）+ 6 层 full_attention**；`max_position_embeddings=262144`；状态精度 float32。
- 视觉编码器 ViT：12 层、宽 768，含投影器约 101M 参数（视觉 blob 207.35 MB）；权重发布 BF16。
- **KV Cache 公式**（batch=1，FP16）：6 个全注意力层 × K/V 2 × 2 KV 头 × 256 维 × 2 字节 × T = **12,288×T 字节 = 12 KiB/token**。
- 实测：llama.cpp KV buffer 4K/8K/32K/128K/256K = **48/96/384/1536/3072 MiB**，RSS 增量吻合；18 个 DeltaNet 层递归状态实测 **19.27 MiB**（不随上下文增长）。

| 上下文长度 | 4K | 8K | 16K | 32K | 64K | 128K | 256K |
|---|---|---|---|---|---|---|---|
| KV Cache（FP16） | 48 MiB | 96 MiB | 192 MiB | 384 MiB | 768 MiB | 1.5 GiB | 3 GiB |
| KV Cache（q8_0，约减半） | 24 MiB | 48 MiB | 96 MiB | 192 MiB | 384 MiB | 0.75 GiB | 1.5 GiB |

## 3. 磁盘/下载体积

- **模型 blobs**：Ollama 默认包分项 Q8_0 主模型 812 MB（752M 参数）＋ BF16 视觉投影器 207 MB（101M 参数）＋ Q8_0 草稿模型 303 MB（275M 参数）＋模板/许可，实测合计 **1,322,069,277 B（1.322 GB）**，与官方页一致。GGUF：Q4_K_M **532,517,120 B**、Q8_0 **811,843,840 B**、mmproj-BF16 **207,346,528 B**。MLX 变体 1.2 GB。
- **运行时**：llama.cpp 预编译包解压 **63.5 MB**（60.6 MiB）；**Ollama v0.40.26 linux-amd64 解压 2.76 GB**（压缩包 1.757 GB），其中约 2.5 GB 为 CUDA/Vulkan 库，本机纯 CPU 用不到。初稿“运行时不占额外空间/只占少量”对 Ollama 明显低估，已在修订版修正。
- 运行时本身不加载额外模型；Ollama 安装/服务日志占少量。

## 4. 内存占用（权重 + KV/递归状态 + 运行时）

**本机实测 RSS（最可靠）**：

| 运行方式 | 模型磁盘 | 4K 峰值 RSS | 8K 峰值 RSS | 256K |
|---|---|---|---|---|
| llama.cpp 纯文本 Q4_K_M | 532.52 MB（+运行时 63.5 MB） | **0.93 GB**（空闲 0.75 GB） | **1.06 GB**（空闲 0.80 GB） | 空闲总 RSS **3.92 GB**（3736 MiB） |
| llama.cpp 纯文本 Q8_0 | 811.84 MB | **1.21 GB** | **1.34 GB** | 未列（按公式估算） |
| Ollama 默认包（Q8_0+视觉+草稿） | blobs 1.322 GB（+运行时 2.76 GB） | **1.89 GB**（空闲 1.71 GB） | **2.22 GB**（空闲 1.81 GB） | 未实测，推算约 4.7 GB |
| 原始 BF16（text） | ≈1.5 GB | 估算 2.2–2.9 GB | 估算 2.2–2.9 GB | 估算 5.2–6.0 GB |

- **初稿估算表（保留供对照，纯 CPU，含约 0.3–0.8 GB 运行时；非实测）**：

| 运行方式 | 磁盘 | 4K | 8K | 32K | 128K | 256K |
|---|---|---|---|---|---|---|
| llama.cpp 纯文本 Q4_K_M | ≈0.53 GB | 1.0–1.6 GB | 1.0–1.7 GB | 1.3–2.0 GB | 2.4–3.1 GB | 3.9–4.6 GB |
| llama.cpp 纯文本 Q8_0 | ≈0.83 GB | 1.3–1.9 GB | 1.4–2.0 GB | 1.7–2.3 GB | 2.8–3.5 GB | 4.3–5.0 GB |
| Ollama 默认 Q8_0+视觉+草稿 | 1.2–1.3 GB | 1.6–2.5 GB | 1.6–2.6 GB | 2.0–2.9 GB | 3.2–4.1 GB | 4.7–5.6 GB |
| 原始 BF16（text） | ≈1.5 GB | 2.2–2.9 GB | 2.2–2.9 GB | 2.5–3.2 GB | 3.7–4.4 GB | 5.2–6.0 GB |

- **注意：`ollama ps` / `/api/ps` 的 SIZE 不是真实常驻内存**：实测 4K/8K 报 4.05/4.31 GB，而 `/proc` RSS 仅约 1.6–2.1 GiB（空闲 1.71/1.81 GB、峰值 1.89/2.22 GB）。核对内存请用 `/proc` RSS。
- 第三方计算器口径差异（MLHive Q4_K_M@8K 1.85 GiB、StudioTV 0.61 GiB 不含引擎、hwprice 1.2 GB 含约 0.6 GB 运行时）保留作参考；本页以实测 RSS 校准。

## 5. CPU 与速度（实测）

- **CPU 占用**：生成/预填充阶段 4 核跑满，平均 **385–394%**，采样峰值 412–435%，空闲 0%。llama.cpp 加载模型约 1.0–1.1 秒。多线程勿超额分配（`-t 4`）。
- **实测速度表**（单次短完成 64 token、temperature 0 与 llama-bench；非 Thinking）：

| 运行时/量化 | 短上下文解码 | 4K 生成 | 4K TTFT | 8K 生成 | 8K TTFT |
|---|---|---|---|---|---|
| **llama.cpp Q4_K_M** | **25.4 t/s** | **18.6 t/s**（预填充 110 t/s） | **36.2 s** | **13.3 t/s**（预填充 98.9 t/s） | **80.9 s** |
| llama.cpp Q8_0 | 18.9 t/s | 14.9 t/s | 50.2 s | 11.0 t/s | 111.2 s |
| Ollama 默认包 | — | **9.1 t/s** | **59.4 s** | **9.4 t/s** | **136.7 s** |

- 4K 提示词实测 3972 token、8K 实测 7987 token。
- **初稿推断 5–15 t/s 偏保守**：短上下文实测 25.4 t/s，4K 18.6 t/s，仅 8K 13.3 t/s 落在原区间内。**真正等待成本是长提示词预填充**（4K 36–59 s，8K 81–137 s），短回复本身可用。
- 参考：知乎 4C8G 容器（AMD EPYC 9K65 AVX-512，llama.cpp Q8_0）平均 47.15 / 中位 23.72 t/s；N100 估 Q4_K_M 约 21 t/s、Q8_0 约 12 t/s。本机实测已取代推断。
- 0.8B 默认关闭 Thinking；开启用 `llama-server --chat-template-kwargs '{"enable_thinking":true}'`，会更慢、输出更多 token；Thinking 模式速度未测。

## 6. 显存（VRAM，估算；本机无 GPU）

- Q4_K_M：8K 约 **1.2–1.9 GiB**；32K 约 1.5–2.1 GiB；128K 约 2.0–2.7 GiB；256K 约 3.5–4.2 GiB。
- Q8_0：8K 约 2.1 GiB；BF16：8K 约 2.8 GiB。≥4 GB 显存可轻松容纳；本机无独显，纯 CPU 推理。

## 7. 本机分析与设置建议（实测后更新）

- **内存大头是权重**，短上下文 KV 几乎可忽略；128K/256K 时 KV（1.5/3 GiB FP16）才成为主要增量。本机 15 GiB（约 12 GiB 可用）充裕：日常约 1–2 GB，相当于可用内存 8–19%；256K Q4_K_M 实测 3.92 GB。
- **49 GB 磁盘足够**同时放 llama.cpp、Ollama 与多种量化；llama.cpp 方案总占用 <1 GB，Ollama 默认方案约 4.1 GB（含 2.76 GB 运行时）。
- **推荐**：
  1. 日常上下文限 **4K–8K**；不建议开满 256K（内存虽够，但慢且无必要）；
  2. **优先 llama.cpp Q4_K_M**：实测峰值 0.93–1.06 GB、磁盘 0.53 GB + 运行时 63.5 MB，4K/8K 生成 18.6/13.3 t/s，比 Ollama 默认包快约 1.4–2 倍且磁盘小得多；
  3. 图省事或多模态/视觉用 **Ollama 默认包**：模型 blobs 1.32 GB + 运行时 2.76 GB，峰值 1.89–2.22 GB，生成约 9.1–9.4 t/s，接受更长 TTFT；
  4. 保持 **非 Thinking**，线程设 4（`-t 4`）；
  5. 核对内存用 `/proc` RSS，**不要用 `ollama ps` 的 SIZE**（实测虚高 4.05/4.31 GB）；
  6. 长时间不用执行 `ollama stop qwen3.5:0.8b` 立即释放（默认约 5 分钟自动卸载）。
- 磁盘 I/O：模型加载后常驻内存/文件缓存，运行中基本不再大量读盘；SSD 可缩短加载。图片输入会增加视觉编码器计算与图像 token KV，CPU 更慢，内存增幅通常数百 MB（未实测具体 token/耗时）。

## 8. 资料冲突与差异（保留）

1. **下载体积 600 MB vs 1.2–1.3 GB**：知乎“米酱”称约 600 MB（接近纯文本 Q4_K_M GGUF 532.5 MB，可能是不含多模态/旧版口径）；Ollama 官方 tag 页及实测 blobs 为 1.322 GB（812+207+303 MB），以官方分项为准。
2. **KV 数量级**：知乎“虞大胆”称 Qwen3.5 32K KV 约 1 GB、256K 约 8 GB，那是大型 MoE 架构数值；0.8B 为 6 个全注意力层、2 KV 头×256 维，公式 32K=384 MiB、256K=3 GiB，且被本机实测证实，不可套用。
3. **“3 GB 内存就够” vs 4.7–5.5 GB（256K）**：前者是短上下文/低量化（UD-Q2_K_XL）口径，与开满 256K 不同场景。
4. **Q4_K_M@8K 0.61 GiB vs 1.85 GiB**：StudioTV 只算权重+KV+状态，MLHive 已含约 0.74 GiB 运行时缓冲；本机实测峰值 RSS 1.06 GB、空闲 0.80 GB。
5. **Ollama 1.2 GB vs 1.3 GB**：MLX 1.2 GB / llamacpp 1.3 GB（含 303 MB 草稿），同一 tag 不同后端构建。
6. **初稿 vs 实测**：速度推断 5–15 t/s 偏保守；Ollama 运行时磁盘被低估（实测 2.76 GB）；llama.cpp Q4_K_M 4K 峰值实测 0.93 GB，低于初稿下限约 7%，数量级一致。

## 9. 局限（修订版）

- 256K 上下文的 Ollama 默认包未实测（按分项推算约 4.7 GB）；图片/视频输入的具体 token 与耗时未测；多并发请求内存放大未测；LM Studio/vLLM 未覆盖；Thinking 模式速度未测。
- 速度数据为单次短完成（64 token、temperature 0）与 llama-bench，实际任务/长输出会不同。
- 显存与 BF16 数据仍为第三方估算；本机无 GPU，未实测显存。

## 10. 来源与相关

- 完整来源清单（知乎 6 条、官方/原始 8 条、实测 [E1] 等）与任务记录见 [[98.Raw/2026-12-27-qwen3.5-0.8b-系统资源占用|报告原文 raw（修订版）]]
- 报告副本（修订版）：`~/work/oc_ws/research/2026-12-27-qwen35-08b-resources.md`
- 实测报告与原始数据：`~/work/oc_ws/impl/qwen35-08b-bench/README.md`（`results/server_results.json`、`results/ollama_results.json`、`logs/`、`scripts/`）
- 关联：[[03.Engineering/Common_Area/AI/小模型-本地运行与选型|小模型本地运行与选型]]
- 本报告无内嵌配图（按入库规则无需补抓图）。
