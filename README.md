# CatChess V3-flash

CatChess V3-flash 是一个面向中国象棋（Xiangqi）的 **64 叶超稀疏规划树价值网络** UCI 引擎。它在 V2 稀疏树基础上加入长跳残差、根节点对手回应预判树与长将/长捉规则防护，权重内嵌，Windows x64 解压即用。

- 总参数：**1,467,712**
- 单次激活头参数：**17,356**
- 默认线程：**1**（单线程发布版）
- UCI 名称：`CatChess-V3-flash`
- 平台：Windows x64（AVX2/FMA）

> 本项目仅用于合法的人机/引擎研究与离线分析；请勿用于在线对弈作弊或任何违反平台规则的行为。

## 特性

- **64 叶三级稀疏规划树**：32 个材料叶 × 红/黑行棋方，每次只激活 1 个叶专家。
- **位置门控长跳残差（LJSA）**：每叶增加 gate + skip 直连路径，增强长距离规划能力。
- **根节点对手回应预判树**：模拟对手最佳吃子与一步将杀/困毙，只在存在安全替代时过滤明显送杀着法；不删除战术舍子候选。
- **防长将 / 长捉**：根节点过滤主动避开会形成连续将军或连续捉子的重复循环。
- **独立杀棋证明器**：根节点在时间预算内验证直接杀棋，失败时回退普通搜索。
- **权重内嵌**：无需额外下载 NNUE 文件。

## 快速开始

### 直接运行（Windows）

```powershell
.\CatChess-V3-flash.exe
```

### UCI 调用示例

```text
uci
isready
position startpos moves h2e2 h9g7
go movetime 1000
quit
```

返回示例：

```text
id name CatChess-V3-flash
id author GeoLite / CatChess
uciok
readyok
bestmove b2e2
```

### 支持的 UCI 命令

| 命令 | 说明 |
|---|---|
| `uci` / `isready` | 握手与就绪确认 |
| `position startpos [moves ...]` | 设置初始局面 |
| `position fen <fen> [moves ...]` | 设置 FEN 局面 |
| `ucinewgame` | 开始新对局 |
| `go movetime <ms>` / `go depth <n>` / `go nodes <n>` | 搜索 |
| `perft <n>` | 走法生成正确性测试 |
| `quit` | 退出引擎 |

## 模型规格

| 项目 | 数值 |
|---|---:|
| 叶专家 | 64（32 材料叶 × 红/黑行棋方） |
| 单叶隐藏层 | main 36 + geo 20（56） |
| 长跳残差 LJSA | 每叶 +738 参数 |
| 共享表示参数 | 356,928 |
| 总参数 | 1,467,712 |
| 单次激活头参数 | 17,356 |
| 总参数 / 活跃头参数 | 84.57× |
| 默认线程 | 1 |
| 权重文件 | `v3flash_weights.bin`（2,337,812 B） |
| 可执行文件 | `CatChess-V3-flash.exe` |

## 仓库文件

| 文件 | 说明 |
|---|---|
| `CatChess-V3-flash.exe` | Windows x64 单线程引擎（权重内嵌，含预判树） |
| `CatChess-V3-flash-windows-x64.zip` | Windows 发布包（含 exe、权重、许可证与报告） |
| `v3flash_weights.bin` | 64 叶专家权重二进制 |
| `v3flash_weights.json` | 架构、训练与验证报告 |
| `v6_compact_weights_v3plus.h` / `sparse_tree_v3plus_weights.h` | 构建用嵌入权重头 |
| `v3_pred_vs_v2flash_46g.json` | 预判树版 92 局对 V2-flash 记录 |
| `BENCHMARKS.md` | 历史训练、消融与对局记录 |
| `LICENSE.md` / `PIKAFISH-NNUE-LICENSE.md` / `GPL-3.0.txt` / `CCPD-ATTRIBUTION.txt` | 许可与数据署名 |

## 评测摘要

- 基础验证集（71,990 行，混合目标 MAE）：**94.02 cp**
- 预判树版限时 100ms、92 局对 V2-flash：**57.07%**（33 胜 39 和 20 负，95% CI 48.91%–65.22%）
- 关闭浅层后着剪枝版此前 192 局对 V2-flash：48.96%

完整记录见 [BENCHMARKS.md](BENCHMARKS.md)。

## 许可协议

- **模型权重（`v3flash_weights.bin`、`v6_compact_weights_v3plus.h`、`sparse_tree_v3plus_weights.h`、`v64_weights.h` 及衍生版本）与内嵌权重的可执行文件 / ZIP 包**：沿用 **Pikafish 权重条款（NNUE-License）** —— **仅限合法用途，未经许可不得用于商业用途**。详见 [LICENSE.md](LICENSE.md) 与 [PIKAFISH-NNUE-LICENSE.md](PIKAFISH-NNUE-LICENSE.md)。
- **引擎搜索代码**：按 **GNU GPL v3** 分发，详见 [GPL-3.0.txt](GPL-3.0.txt)。该授权不改变权重的 Pikafish NNUE-License。
- 再分发时必须保留来源声明、CCPD 署名与许可证全文。

## 数据来源与致谢

- [Pikafish（皮卡鱼）](https://github.com/official-pikafish/Pikafish)：教师引擎、蒸馏标签与对弈采样来源
- [Chinese Chess Practical Dataset (CCPD)](https://github.com/Yvonne761/Chinese-Chess-Practical-Dataset)：公开棋谱数据（CC BY 4.0，Copyright (c) 2026 Yu-Han Tseng）
- CatChess / GeoLite 引擎与数据管线的前序工作

完整训练数据与署名见 [LICENSE.md](LICENSE.md) 与 [CCPD-ATTRIBUTION.txt](CCPD-ATTRIBUTION.txt)。