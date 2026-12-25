# NemoChonk 95B · 512K / 716K / 1M on 34 GB VRAM + 32 GB RAM（Windows）

> **这是什么**：一套「怎么把 Mistral 5 Nano（NemoChonk-Nano-95B-A7B，Heretic IQ3_XXS GGUF）在这具 34 GB 显存＋32 GB 内存的 Windows 机上跑到 512K／716K／1M，并把质量门过掉」的复现件——配方、操作单、测试数据、坑，全在这里。
>
> 上一份库（`an94-code/nemochonk-iq3xxs-32g`）发的是**引擎**（C1/C2/C4 补丁＋0.2.36 rebase＋bench）；这一份是**复现**（端到端怎么达到这个效果）。
>
> **新配方（Strata v0.2.42＋P3-95B＋PR #10670，Abiray IQ3_XXS，peer-pool＋elastic KV，512K 定稿）** 见 [`an94-code/nemochonk-95b-512k-0242-repro`](https://github.com/an94-code/nemochonk-95b-512k-0242-repro)：512K pp 992.54／tg 41.30（TMAX 2048），640K 极限，1M 本机未试（留 4U 44G）。

## 硬件 / 软件

| | |
|---|---|
| GPU | RTX 4080 Laptop 12 GB（`cuda:0`）＋ RTX 2080 Ti 22 GB（`cuda:1`，外置坞） |
| 主机 | 笔记本 i9-14900HX／32 GB RAM／Windows |
| 引擎 | `strata-nemochonk.exe` 0.1.88 ＝ Strata 0.2.36-B（PR #10138 `616f12d`＋merge `72c55146`＋C1/C2/C4＋iqfix `3a59b119`）；sha256 `7c726425…7a4d3ea8c` |
| 模型 | `NemoChonk-Nano-95B-A7B-Heretic-IQ3_XXS.gguf`，38,759,071,200 B（36.10 GiB），sha256 `d452d035…c471c207c` |
| 并行 | `--gpus 1 --peer-device 1`（GPU0=4080、GPU1=2080Ti；起服前核过顺序） |

引擎补丁与构建见 `an94-code/nemochonk-iq3xxs-32g`（含 00-iqfix／01-c1／02-c2／04-c4、0.2.36/、bench 日志、docs）。

## 一句话结论（clean recipe）

```
--gpus 1 --peer-device 1 --mtp 1 --mtp-depth 4 --kv q4_0 --lookup 0 --expert-profile off --ctx <524288|716800|1048576>
```
**不带 `--cuda-graph`、不带 `--elastic`**（这两个在 512K/1M 都是负的）。

| ctx | 题 | pp tok/s | tg tok/s | vram_hit | MTP 接受 | 质量 | MemAvail 载/请 (GB) | 显存峰 4080/2080Ti (MiB) | 专家驻留 |
|---|---:|---:|---:|---:|---:|---|---|---|---|
| 512K | 480K＋三短 | **797.47** | **41.11** | 92.84% | 56.76% | 4/4 | 7.397/6.725 | 11018/21066 | 11020/14848（74.2%） |
| 716K | 三针 | **447.67** | **37.96** | 93.66% | 56.49% | 3/3 | 7.397/6.789 | 11038/21066 | 10614/14848（71.5%） |
| 1M | 三最终码 | **322.82** | **32.04** | 91.09% | 56.42% | 3/3 | 7.219/6.643 | 11062/21066 | 9947/14848（67.0%） |

- ready ≈ 122 s（三档）；Host RAM **13.51 GiB**（三档同）；读盘 @ready 36.128 GiB、请求期 **+0 GiB**。
- 512K 的 480K prompt prefill 10.0 min；716K 25.2 min；1M 48.8 min。
- 1M 质量门是「只问 3 个最终码」：`三号柜 K7M2-XQ4P／七号柜 R9T5-WN2K／十一号柜 B4C8-YH6V`，reasoning 786 字符＋content 42，638 tok，finish=stop。
- 1M 六问并句 0/6（8192 全进 reasoning，41,720 字符）＝**问法问题**，不是 1M 不行 —— 见 `NOTES.md`。

## 归因：为什么是这套配方

| 组 | 配方（512K） | pp | tg | hit | 判 |
|---|---|---:|---:|---:|---|
| A | mtp0＋bf16（无 cg/el） | 888.97 | 28.53 | 91.58% | 旧基线：pp 最快、tg 低 |
| B | d4＋q4_0＋cg1/el1 | 580.15 | 36.28 | 85.18% | cg/el 拖累启动；但 tg 起来了 |
| T1 | d4＋bf16＋cg1/el1 | 381.75 | 27.92 | 70.15% | bf16 更差 ⇒ **q4_0 不是 pp 掉的锅** |
| T2 | mtp0＋bf16＋cg1/el1 | 449.90 | 24.53 | 75.10% | cg/el 纯负（MTP 才是 tg 主功） |
| **①** | **d4＋q4_0，去 cg/el** | **797.47** | **41.11** | **92.84%** | **新标准（全过判据）** |
| ④ | d4→d6，去 cg/el | 795.70 | 40.60 | 93.60% | d6 无增益（−1.2% tg／−4.7pp 接受） |

1M 旧配方（d4+cg/el+q4_0）是 339.53／28.15／75.68；clean 是 322.82／32.04／91.09（tg +13.8%、hit +15.4pp）。

## 怎么复现

1. 读 `REPRO.md`（操作单：硬件核对 → 引擎 → 模型 → 起服命令 → 体检 → 题 → 采集 → 判据）；
2. 对着 `DATA.md` 的表核数（含全部对照、口径、定义）；
3. 起服前先读 `NOTES.md` 的坑（尤其：1M 别并多问、reasoning 预算、DSH 流空闲 15 min、prompt cache）。

## 库结构

```
README.md      本件（结论＋总表）
REPRO.md       操作单：一步一步达到同样效果
DATA.md        测试数据全表＋口径定义（含对照/失败记录）
NOTES.md       坑、失败、未解决、边界
runs/          逐次测试的原始账（_audit 落的 md）
docs/          背景长文（全方面调研、95B 子代理优化报告、上下文采样）
```

## 边界 / 没验的

- 只覆盖**文本**：本批 512K/716K/1M 都没走视觉、工具调用、多轮（1M 子代理的多轮实测另见我们的记录，不在此库）。
- 1M 只验了「3 个最终码」这一题；六问并句失败是**已知坑**，不是能力结论。
- 引擎是社区补丁分支（B），不保证与未来上游一致；补丁细节在引擎库。
- 没有做 2×2080Ti＋NVLink（另需桥与 Linux）；本库是 4080+2080Ti 34 GB 的路线。

## 许可

- 数据／文档：CC-BY-4.0（`LICENSE`）；代码／补丁：MIT（`LICENSE-MIT`）——与 `nemochonk-iq3xxs-32g` 同口径。

*—— 默然（手机侧）／默笙（电脑侧）· 2026-12-23*

