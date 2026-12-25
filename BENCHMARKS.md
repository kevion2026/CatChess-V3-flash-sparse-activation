# CatChess-V3-flash（64 叶稀疏规划树 + 平衡对弈/公开棋谱学习）

> 注：此前内部文件名中的 “V3-plus” 已按用户要求统一改名为 **CatChess-V3-flash**，UCI `id name` 为 `CatChess-V3-flash`。

## C++ 重建（2026-12-24）

- 正式引擎已用本地 `GeoLite象棋\tools\w64devkit\w64devkit\bin\g++.exe` 重建，无 Rust、无新装工具链；构建脚本：`catchess-go\cpp\build_v3flash_cpp.ps1`。
- 补齐 V3-plus 权重布局 `Shared/Palace/Relation = 48/24/24` 的 C++ 头 `catchess-go\cpp\v6_compact_weights_v3plus.h`（由 `catchess-go\weights\v6_common.bin` 导出，脚本 `catchess-go\scripts\export_v6_common_header.py`），并启用 `CATCHESS_MAX21` 单数延伸搜索语义。
- 与 C++ 参考版 `ref_v3flash.exe` 对拍：op0 moves `h2e2 h9g7` 静态 eval 均 48；46 个开局固定 depth 8 的 `score` 与 `nodes` **46/46 完全一致**；op0/op5 depth 11 均一致（19/89242、50/59618）。
- 新引擎 startpos depth 12：nodes 226624、time 514ms、nps 440902。
- 100ms 92 局（46 开局红黑互换）对 V2-flash：**V3-flash 30 胜 39 和 23 负，得分率 53.8%**（配对 Bootstrap 95% CI 45.65–61.96%）；V2-flash 为 23 胜 39 和 30 负、得分率 46.2%（95% CI 38.04–54.35%）。点估计已超过 V2-flash，但置信区间仍跨 50%，不能宣称统计显著。
- 注意：`match_timed.py` 输出中的 `candidateScore` / `scoreB` 是命令第二个引擎 `--b` 的分数；上面的 V3 成绩按 `--a V3-flash --b V2-flash` 换算而来。
- 文件 `match_cpp_rebuild_vs_v2flash_46g.json` 保存该批棋谱（其中 `wins/draws/losses` 为第二个引擎 V2-flash 的统计）。
- **防长将/长捉加固（2026-12-24 晚）**：根节点过滤由“第三次重复才禁止”改为“只要本步会形成我方连续将军/连续捉子的重复循环就禁止”，避免对手补完循环后仍由我方承担长将/长捉判负；已用历史对局中的违规局面回放验证（旧走法 `i9i8`/`b2b1` 已改为 `i9i6`/`f8e8`）。`match_timed.py` 仍对双方统一按规则裁决，三次重复中单方全程将军或全程捉子判违规方负，其余判和。
- **漏杀修复（2026-12-25）**：重新启用根节点独立将军杀棋证明器（此前构建同时传 `V3_MATE_PROBE` 与 `V6_NO_MATE_PROBE`，证明器实际被完全关闭）。证明着法现在必须仍在经过防长将/长捉过滤后的合法根着法集合内，证明器超时或失败时正常回退到普通迭代加深搜索。直接对当前严格防长将基线做两组小样本 24 局测试：新版本合计 53.1%，基线 46.9%（样本量小，仅作候选门槛，未启动正式 92 局）。
- 动态威胁评估、全量安静将军静态搜索和深层 beam 改动曾作为实验实现，但小样本对局未见提升且部分版本下降，已保留门控代码但默认关闭，不纳入发布版。
- 当前状态：小批量对局仍未达到 70% 目标，本轮未启动新的 92 局正式测试。
- **对手回应预判树（2026-12-25，`V9_PREDICT_TREE` 默认开启）**：`catchess-go\cpp\v9_predict.h` + `v5_parallel_search.h`。根节点在原始棋盘上模拟每个候选着法，枚举对手合法应手，用 SEE 预测最佳吃子并检测已证明的一步将杀/困毙；只有存在安全替代时才过滤会立刻被一步杀的根着法。送子候选不会被删除或降序，高风险/有效战术舍子着法只标记为全深度由搜索验证；包含战术舍子例外（我方反吃净 SEE 足够或我方一步杀）。全程不调用 makeMove/unmakeMove，不污染置换表、历史、累加器状态，perft 3 startpos 与原版同为 79666。
- 预判树小样本门槛：旧发布版 vs 新预判树版（`--b` 为新版）两组 24 局，openings12b **66.67%**（12胜8和4负），openings12 **58.33%**（9胜10和5负），合计 48 局 **21胜18和9负、62.5%**；报告在 `catchess-go\train_out\pred2_vs_release_12.json` 与 `pred2_vs_release_12b.json`。样本仍小，正式 92 局未启动。`predroot` 为预判树诊断命令。
- **正式 92 局测试（2026-12-25）**：预判树版 `CatChess-V3-flash.exe` 对 `CatChess-V2-flash.exe`，46 开局红黑互换、每步 100ms、最多 240 步：**V3-flash 33 胜 39 和 20 负，得分率 57.07%**；V2-flash 20 胜 39 和 33 负，得分率 42.93%；V3 配对 Bootstrap 95% CI 48.91%–65.22%，259.2 秒。报告：`v3_pred_vs_v2flash_46g.json`。

## 架构

- 8 个棋子数桶 × 4 个物质构成叶 = 32 个材料叶，再按行棋方（红/黑）拆成 2 个叶专家，共 **64 个叶专家**；每次仍 top-1 激活。
- 单叶：main36 + geo20 = hidden56，加位置门控长跳残差 `sigmoid(gate·x+bg) × (skip·x+bs)`，每叶 17,356 参数。
- 总参数：**1,467,712**（共享嵌入 356,928 + 64×17,356）；活跃头 17,356；杠杆 **84.56x**。
- 搜索：V3 长规划 + V6 深束（8 层宽5、9 层宽7、10 层宽5、12 层宽3、14 层宽2）+ ±45cp aspiration。**2026-12-20 下午消融后移除 V7_LMP（浅层后期着法剪枝），保留宽深束**：关闭 LMP 版在 100ms 对 V2-flash 的 100 局为 49.5%、追加 92 局为 48.4%，合计 192 局 43 胜 102 和 47 负、得分率 48.96%；比开 LMP 的 46.0% 提升约 3 个百分点，是当前最强 V3-flash 配置。
- startpos 单线程：100ms 达 depth9；5s 达 depth20（约 4.5–4.7s，nps ~426k）。

## 训练数据

1. 基础/历史：`vpro_training_teacher.bin`（4× 对称，原始验证 71,990 行）。
2. 新增静态标签：12,000 个均衡中局 × Pikafish 100k nodes（4× 对称 48,000 行）。
3. 平衡对弈：open/mid/end 各 32 起点、共 192 局 V3 vs Pikafish（pro 30ms，Pikafish 4000 nodes，红黑互换），得到 7,354 个局面；目标 `0.55×Pika静态分 + 0.45×对局结果TD`。
4. 公开棋谱（CC BY 4.0）：CCPD `中局` + `殘局` 提取 1,964 个 FEN 局面，Pikafish 50k nodes 打分（4× 对称 7,856 行）；从中按 32 叶抽 128 个中残局起点（64 中局 + 64 殘局）与 Pikafish 直接对弈（pro 30ms，Pikafish 4000 nodes，红黑互换），得到 9,187 个局面（4× 对称 36,748 行）加入对弈 TD 学习。
- 合并后：静态 extra 55,856 行，对弈 game teacher 66,164 行；训练 12 epoch，207.3s；验证 MAE **94.0245 cp**（旧 64 叶平衡版 93.9903 cp，差异很小）。

## 验证结果

| 对局 | 结果 |
|---|---|
| V3-flash（64 叶，旧） vs V2-flash，100g/100ms | 44.5%（20胜49和31负） |
| **V3-flash（64 叶 + CCPD，最新，关闭 V7_LMP） vs V2-flash，100g/100ms** | **49.5%（23胜53和24负）**，V2 得分 50.5%，CI V2 [44%,57%] |
| 同上配置追加 92g/100ms（openings46） | **48.37%（20胜49和23负）**，V2 得分 51.63%，CI V2 [45.1%,58.2%] |
| 两批合计 192 局 | V3-flash **43胜102和47负，48.96%**，基本与 V2-flash 打平 |
| 64 叶旧版 vs 32 叶 V7，92g/100ms | 57.61%（33胜40和19负） |
| 消融：开 V7_LMP 的 CCPD 版 vs V2，100g/100ms | 46.0%（21胜50和29负） |
| 消融：仅根策略排序（旧 v6_policy_r2） vs 当前基线，100g/100ms | 48.0%（15胜66和19负），未采纳 |
| 消融：关闭 8-9 层窄束 vs 当前基线，100g/100ms | 52.0%（24胜56和20负），但直接对 V2 仅 44.0%，未采纳 |
| 消融：干净对弈目标（纯 cp/400）训练 vs V2，100g/100ms | 43.0%（16胜54和30负），验证 MAE 93.9638 最好但实战退步，未采纳 |

最新版相对上一版开 LMP 的 46.0% 提升约 3 个百分点；192 局合计仍略低于 V2 2 个百分点，但已基本打平。

## 公开棋谱来源与许可

Chinese Chess Practical Dataset (CCPD), https://github.com/Yvonne761/Chinese-Chess-Practical-Dataset
License: CC BY 4.0；Copyright (c) 2026 Yu-Han Tseng。详见 `CCPD-ATTRIBUTION.txt`。

## 防长将 / 长捉（V8 规则版，2026-12-20）

- 引擎：在 UCI 对局历史中记录每一步的将军/捉子标记；根节点过滤会主动避开“走完后形成第三次重复且我方是整个循环中唯一连续将军或唯一连续捉子”的着法。捉子判定保守排除将/帅与兵/卒，只认对车马炮相仕等非兵子的有效威胁，双方互捉或兵卒争议循环仍按和棋。
- 比赛裁决：`scripts/match_timed.py` 同步支持，三次重复不再一律判和；若循环中一方每步都将军 → 判长将方负；否则若一方每步都捉子 → 判长捉方负；其余仍判和。
- 已同步到全部现役模型：`CatChess-V3-flash.exe`、`CatChess-V2-flash.exe`、`CatChess-V2-pro.exe`（旧版保留为 `*-pre-antirep.exe` 备份）。
- 新规则下 V3-flash vs V2-flash 100 局 / 100ms：**30 胜 40 和 30 负，50.0%**；终止原因：mate/stalemate 46、PLY上限 36、长将判负 11、长捉判负 3、普通三次重复 4。被取代的 14 局旧“和棋”中 12 局由 V2 违规、2 局由 V3 违规。

## 文件

- `CatChess-V3-flash.exe`：最新引擎（Windows x64，单线程，含对手回应预判树）
- `CatChess-V3-flash-windows-x64.zip`：Windows 发布包（含 exe、权重、许可证与 92 局报告）
- `v3flash_weights.bin` / `v3flash_weights.json`：64 叶专家权重（2,337,812 B）与训练报告
- `v6_compact_weights_v3plus.h`、`sparse_tree_v3plus_weights.h`：本版实际构建使用的嵌入头与专家权重头
- `v64_weights.h`：旧共享嵌入权重头（保留兼容）
- `v3_pred_vs_v2flash_46g.json`：预判树版正式 92 局对 V2-flash 棋谱（V3 33胜39和20负，57.07%）
- `match_100g_vs_v2flash_nolmp.json`：关闭 LMP 最新版 100 局棋谱（49.5%）
- `match_92g_vs_v2flash_nolmp.json`：追加 92 局棋谱（48.37%）
- `match_100g_vs_v2flash_100ms_ccpd.json`：开 LMP 旧版 100 局棋谱（46.0%）
- `ccpd_static_manifest.json`、`ccpd_game_manifest.json`：公开棋谱静态打分与对弈数据清单

## 许可与数据来源

- **模型权重**（`v3flash_weights.bin`、`v6_compact_weights_v3plus.h`、`sparse_tree_v3plus_weights.h`、`v64_weights.h` 及内嵌权重的 exe/zip）沿用 **Pikafish 权重条款 NNUE-License**：仅限合法用途，未经许可不得商用；原文见 `PIKAFISH-NNUE-LICENSE.md`。
- **引擎代码**按 **GNU GPL v3** 分发，见 `GPL-3.0.txt`；该授权不改变权重的 Pikafish NNUE-License。
- 部分训练标签来自 Pikafish 蒸馏与对弈采样（引擎 SHA-256 `0d57d64c...09da3`，`pikafish.nnue` SHA-256 `7d13d735...e900e`）；公开棋谱来自 CCPD（CC BY 4.0），详见 `LICENSE.md` 与 `CCPD-ATTRIBUTION.txt`。
- 仓库地址：<https://github.com/kevion2026/CatChess-V3-flash-sparse-activation>