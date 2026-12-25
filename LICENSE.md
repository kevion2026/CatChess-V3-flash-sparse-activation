# CatChess V3-flash-sparse-activation 权重与可执行文件许可 / Weight & Binary Terms

Copyright (c) 2026 kevion2026

## 1. 模型权重与内嵌权重的二进制（Pikafish NNUE-License）

本发布中的模型权重文件 `v64_weights.h`、`v6_compact_weights_v3plus.h`、`sparse_tree_v3plus_weights.h`、`v3flash_weights.bin` 及其衍生版本，以及内嵌上述权重的 `CatChess-V3-flash.exe`、`CatChess-V3-flash-windows-x64.zip`，沿用 **Pikafish 权重条款（NNUE-License）**：

1. **仅限合法用途**；任何超出合法范围的使用（例如网络对弈作弊）后果由使用者自行承担。
2. **未经许可，不得用于商业用途**（Pikafish 官方列明的个人与机构除外，见 <https://pikafish.org/list.html>）。

The model weights `v64_weights.h`, `v6_compact_weights_v3plus.h`, `sparse_tree_v3plus_weights.h`, `v3flash_weights.bin`, their derivatives, and the executable / ZIP package that embeds them (`CatChess-V3-flash.exe` / `CatChess-V3-flash-windows-x64.zip`) are subject to the Pikafish weight terms (NNUE-License):

1. **For lawful use only**; any consequences of use beyond the legal scope (e.g. online cheating) shall be borne by the user.
2. **No commercial use without permission** (except for the individuals and organizations listed by Pikafish at <https://pikafish.org/list.html>).

在有权授权的范围内，允许为合法、非商业用途下载、使用、复制、修改和再分发上述权重及其衍生版本。再分发时须保留本说明、来源声明及适用的上游条款。商业用途须事先取得相关权利人的许可。

To the extent the publisher holds the relevant rights, you may download, use, copy, modify and redistribute the weights and their derivatives for lawful, non-commercial purposes. Redistribution must retain these terms, the provenance statement and any applicable upstream terms. Commercial use requires prior permission from the relevant rights holders.

上游权重条款原文 / Upstream weight terms: [PIKAFISH-NNUE-LICENSE.md](PIKAFISH-NNUE-LICENSE.md)

## 2. 引擎搜索代码（GNU GPL v3）

`CatChess-V3-flash.exe` 的搜索、走法生成与规则核心衍生自 CatChess V6.2 C++ 引擎代码；其上游包含 Pikafish / Stockfish 系 GPL-3.0 代码。该可执行文件中的程序代码部分按 **GNU General Public License version 3** 分发，完整条款见 [GPL-3.0.txt](GPL-3.0.txt)。该 GPL-3.0 授权不改变也不扩展第 1 节所述模型权重所适用的 Pikafish NNUE-License 条款（尤其是不含商业用途许可）。

The search / move-generation portions of `CatChess-V3-flash.exe` are derived from CatChess V6.2 C++ engine code, whose upstream includes GPL-3.0 code from the Pikafish / Stockfish family. The program code in the executable is distributed under the **GNU General Public License version 3**; see [GPL-3.0.txt](GPL-3.0.txt). This GPL-3.0 grant does not alter or expand the Pikafish NNUE-License that governs the model weights in Section 1 (in particular, it grants no commercial-use permission for the weights).

## 3. 数据来源声明 / Training data provenance

本模型的部分训练标签来自对 **Pikafish（皮卡鱼）** 的蒸馏与对弈采样：

- Pikafish 引擎：`Pikafish-Windows-x86-64-universal.exe`，SHA-256 `0d57d64c212e78f96cba9e5e4f140d8872f8faa42ea631a27ab6c5db08509da3`
- Pikafish 权重：`pikafish.nnue`，SHA-256 `7d13d73569a9b571ba0eb20cf1596247bc2a42738967e61afef6482b231e900e`
- 标注/对弈设置：静态标签使用 Pikafish 50,000 / 100,000 节点搜索；平衡对弈与 CCPD 对弈使用 Pikafish 4,000 节点搜索；同时使用公开棋谱 CCPD（CC BY 4.0）局面。
- 上游仓库：<https://github.com/official-pikafish/Pikafish>
- 公开棋谱：Chinese Chess Practical Dataset (CCPD), <https://github.com/Yvonne761/Chinese-Chess-Practical-Dataset>, License CC BY 4.0, Copyright (c) 2026 Yu-Han Tseng；详见 [CCPD-ATTRIBUTION.txt](CCPD-ATTRIBUTION.txt)。

A portion of the training labels was distilled from Pikafish evaluations and self-play games against Pikafish. Public opening/middlegame/endgame positions also come from CCPD under CC BY 4.0. Redistribution of this model and its weights must retain this provenance statement and the applicable upstream terms.