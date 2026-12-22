# 操作单：把 NemoChonk 95B 跑到 512K／716K／1M（34 GB VRAM＋32 GB RAM，Windows）

> 照这个顺序做。每一步都有「做到什么算过」。时间：起服 ≈2 min；512K 一发 ≈13 min；716K ≈28 min；1M ≈50 min。

## 0. 硬件与顺序闸（先做，别跳）

1. `nvidia-smi`：**GPU0 = RTX 4080 Laptop（12G）、GPU1 = RTX 2080 Ti（22G）**。对不上就停——
   我们的命令里 `--gpus 1 --peer-device 1` 指的是「第一张做主机、第二张做 peer」，搞反了 numbers 全变。
2. 停语音（9000/9880）和别的吃显存的东西；确认 8080 空（`curl :8080/health` 应连不上）。
3. Windows 上先看 `nvidia-smi` 有没有别的进程占显存（浏览器开大页也行）。

## 1. 引擎

- 源码：`https://github.com/Niko1221/Strata`；基线 = PR #10138 head `616f12d`（fork `RubenTorney/Strata` 分支 `feat/nemochonk-nano-95b`）＋ merge upstream/main（`72c55146`，含 0.1.88 pp-pool 热修 `5e99cab09`）。
  套上 `an94-code/nemochonk-iq3xxs-32g` 的补丁顺序：`00-iqfix → 01-c1 → 02-c2 → 04-c4`
  （该库 `0.2.36/` 目录有 rebase on `616f12d` 的 diff）。
- 构建出 `strata-nemochonk.exe`，版本应为 **0.1.88**（`--version` / health）。
  我们这件的 sha256 前 8 后 8：`7c726425…7a4d3ea8c`（整值见 `DATA.md`）。
- 用官方 0.2.36 原版（不打补丁）也能起 GGUF，但 C1/C2/C4 的 pp/tg 提升没有；复现我们的数必须打。

## 2. 模型

- `NemoChonk-Nano-95B-A7B-Heretic-IQ3_XXS.gguf`，**38,759,071,200 B**，sha256 `d452d035…c471c207c`。
- 下完先 `sha256sum`（Windows `certutil -hashfile <f> SHA256`）对前 8 位和后 8 位（或对整值）。
- 视觉 mmproj 本批复现没用（纯文本）。

## 3. 起服（干净配方；只改 `--ctx`）

```bash
strata-nemochonk.exe ^
  --model <path>\NemoChonk-Nano-95B-A7B-Heretic-IQ3_XXS.gguf ^
  --port 8080 --gpus 1 --peer-device 1 ^
  --ctx <524288 | 716800 | 1048576> ^
  --mtp 1 --mtp-depth 4 --kv q4_0 ^
  --lookup 0 --expert-profile off
```
- **不要**加 `--cuda-graph 1`、**不要**加 `--elastic 1`（512K/1M 都验过是负的）。
- `--mtp-depth 6` 也验过无增益，别用。

**体检（/health）**：`gpus=1`、`peer_device=1`、`max_ctx=<你设的>`、`mtp=true`、`mtp_depth=4`、`total_experts=14848`。
ready 约 **122 s**（三档都差不多）。

## 4. 采集什么、怎么判

一发请求要记：
- `prompt_tokens`（三档分别 ≈480,037／676,830／945,991）
- `pp`（tok/s）、`tg`（tok/s）、`vram_hit`、`mtp_accept`、`finish_reason`
- `MemAvail`（载入最低 / 请求最低，GB）、GPU 峰（4080 / 2080Ti，MiB）、`vram_experts/total`、`Host`、读盘（请求期应为 **+0 GiB**）
- 质量：答案对不对（逐字）

判据（我们用的）：
- 512K：pp > 580、tg ≥ 36、hit ≥ 90%，4/4 对；
- 716K：三针 3/3；
- 1M：**只问 3 个最终码** 3/3。

## 5. 题（照这个来）

- **512K 烟**：一段 480K 的「暗号」长文，问题「最终暗号是多少？」→ 应得 `7319`；再加三短题：`1+1`、`2532=17+25?`（→42）、`24K 长文暗号`（→7319）。max_tokens 4096，temp 0。
- **716K 三针**：676,830 tok 的多针文，问三个「最终码」（三号柜 K7M2-XQ4P／七号柜 R9T5-WN2K／十一号柜 B4C8-YH6V）；max_tokens 4096，temp 0。
- **1M 三码**：945,991 tok 的同一篇，**只问三个最终码**（不要再加「旧值/位置」问题！）；max_tokens 8192，temp 0。

> ⚠️ 1M 六问并句（三最终码＋三旧值）在我们这里是 0/6：8192 输出全进 reasoning（41,720 字符）。**不是 1M 不行，是问法**。见 `NOTES.md`。

## 6. 对照（验归因用；可选）

| 想证明 | 跑法 |
|---|---|
| q4_0 不是 pp 掉的锅 | 512K 干净配方只把 `--kv q4_0`→bf16（另加 cg1/el1 那组作对照）：pp 381.75／tg 27.92 |
| cg/el 是负的 | 512K 干净配方把 `--cuda-graph 1 --elastic 1` 加回去：pp 580.15／tg 36.28／hit 85.18 |
| MTP 是 tg 主功 | 512K clean 把 `--mtp 1` 去掉（保持 kv bf16/无 cg 不可比；用 d4 组把 mtp d4→0 验）：449.90／24.53 |
| d6 无益 | 512K clean 只把 `--mtp-depth 4`→6：pp 795.70／tg 40.60／mtp 52.04% |

全部数字＋MemAvail/专家/显存峰见 `DATA.md`。

## 7. 收尾

- 停引擎（8080 空）；恢复语音；不动生产/默认档。
- 把每发 `_audit` 账存好（命名：`0.2.36-B-gguf-heretic-peerdevice-<档>-<日期>.md`）。

