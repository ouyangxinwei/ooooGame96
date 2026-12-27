# Trispark 隔离评估计划

## 1. 目的与结论边界

评估 [Dragonboon/Trispark](https://github.com/Dragonboon/Trispark) 是否适合作为本项目 Godot 三消棋盘底层候选。当前仓库研究文档记录其 MIT 许可证和 Godot 4.7.2 CI 线索，但本项目尚未 clone、运行或集成它。

本计划完成之前，不得宣称 Trispark 已可用、已兼容本项目或已被正式采用。

## 2. 安全与隔离原则

- 在独立实验目录/分支 clone，不直接覆盖主项目。
- 固定记录上游 URL、commit SHA、Godot 版本、许可证文件和依赖。
- 保留 MIT 版权声明及许可证文本；逐项检查子目录、素材和依赖的独立许可。
- 不把实验性 API 暴露为正式项目不可替换的核心接口。
- 实验失败时删除/冻结实验目录即可，不影响正式项目。
- 未完成许可证核验的代码和素材不复制进正式项目。

建议目录：experiments/trispark/。如果当前仓库还没有 Godot 工程，先创建独立最小测试工程，不要提前搭建完整游戏。

## 3. 环境记录

实验开始时填写：

| 项目 | 实际值 |
|---|---|
| Trispark 上游 URL | https://github.com/Dragonboon/Trispark |
| 上游 commit SHA | 待记录 |
| Trispark License | MIT（以实验时下载的 LICENSE 文件复核） |
| Godot 版本 | 待记录 |
| 操作系统 | 待记录 |
| 测试日期 | 待记录 |
| 实验目录/分支 | 待记录 |
| 运行命令 | 待记录 |

## 4. 必测项目与通过标准

| ID | 测试项 | 操作/检查 | 通过标准 |
|---|---|---|---|
| TSP-01 | 工程导入与启动 | 按上游说明导入 Demo，运行编辑器与 headless 测试 | 无阻断性导入错误，记录版本差异 |
| TSP-02 | 基础匹配 | 覆盖横、竖、T/L 等匹配 | 匹配集合稳定且可重复 |
| TSP-03 | 合法交换 | 测试合法/非法交换及回滚 | 非法操作不会污染棋盘状态 |
| TSP-04 | 状态快照 | 读取棋盘、棋子、格子和特殊状态 | 能构建独立、可复制的纯逻辑快照 |
| TSP-05 | 不规则棋盘 | 使用缺格/禁用格布局 | 匹配、移动和补充不越过无效格 |
| TSP-06 | 障碍交互 | 测试阻挡移动、下落和受击 | 可在不侵入插件核心的前提下扩展 |
| TSP-07 | 事件顺序 | 记录交换、匹配、消除、下落、补充及连锁信号 | 事件顺序明确，无重复/丢失结算 |
| TSP-08 | 自动玩家接口 | 枚举合法动作并调用统一提交入口 | AutoPlayer 不直接修改内部棋盘 |
| TSP-09 | 确定性 | 固定随机种子和操作序列重复执行 | 逻辑结果可复现，或明确记录随机性限制 |
| TSP-10 | 扩展成本 | 增加一种特殊棋子和一种多层障碍 | 扩展不要求大幅 fork/修改插件内部核心 |
| TSP-11 | 性能与维护 | 批量模拟样例棋盘，检查 API/文档/依赖 | 性能满足原型需求，关键 API 可维护 |

每项记录 PASS / FAIL / BLOCKED / NOT_RUN，并附最小复现步骤、日志和证据。未执行的项目必须保持 NOT_RUN，不得推定通过。

## 5. 适配层验证

无论是否采用 Trispark，正式项目应拥有自己的稳定接口概念：

- BoardSnapshot：不可变逻辑状态快照。
- Action：交换或主动操作等玩家意图。
- submit_action(action)：统一合法性检查和提交入口。
- MatchResolver：匹配识别与消除流程。
- EffectResolver：特殊棋子、障碍和连锁结算。
- ObjectiveTracker：目标进度与胜负判定。

若 Trispark 采用后仍无法在不侵入其内部实现的情况下提供快照、事件和合法操作入口，应优先考虑自建 BoardModel，而不是把项目绑在插件上。

## 6. 决策规则

- ADOPT：关键测试通过；许可清楚；扩展成本可接受；通过薄适配层接入。
- ADOPT_WITH_LIMITS：基础匹配/动画可复用，但不规则棋盘、障碍或快照能力不足；明确隔离使用范围。
- REIMPLEMENT：核心 API 不适合自动玩家或复杂障碍，或需要大量修改上游内部代码。
- REJECT：许可/依赖风险不可接受、运行不稳定或维护成本过高。

决策必须附测试矩阵、上游 commit SHA、Godot 版本和理由。

## 7. 实验结果记录模板

| 测试 ID | 状态 | 证据/日志 | 问题 | 后续动作 |
|---|---|---|---|---|
| TSP-01 | NOT_RUN | — | 尚未运行 | 建立隔离工程并执行 |
| TSP-02 | NOT_RUN | — | 尚未运行 | 执行匹配测试 |
| TSP-03 | NOT_RUN | — | 尚未运行 | 执行合法交换测试 |
| TSP-04 | NOT_RUN | — | 尚未运行 | 验证快照接口 |
| TSP-05 | NOT_RUN | — | 尚未运行 | 构造不规则棋盘 |
| TSP-06 | NOT_RUN | — | 尚未运行 | 构造障碍测试 |
| TSP-07 | NOT_RUN | — | 尚未运行 | 记录信号顺序 |
| TSP-08 | NOT_RUN | — | 尚未运行 | 接入 AutoPlayer |
| TSP-09 | NOT_RUN | — | 尚未运行 | 固定种子复测 |
| TSP-10 | NOT_RUN | — | 尚未运行 | 扩展机制原型 |
| TSP-11 | NOT_RUN | — | 尚未运行 | 批量模拟与代码审查 |

## 8. 下一步

在具备 Godot 环境的机器上执行隔离实验。实验完成后更新本文件和 docs/ROADMAP.md，再决定 Trispark 的采用范围；在此之前，继续保持自有 BoardModel/Action/Effect 契约可替换。


## 9. 上游文档静态核验（2026-12-27；非运行测试）

已检查上游 README、LICENSE、project.godot、CUSTOMIZATION、EVENTS_AND_REACTIONS 和 RUNTIME_INTEGRATION 文档，得到以下可用于实验设计的事实：

- 上游 README 当前描述为 Godot 4.7 工具包；project.godot 的 features 标记为 4.7，版本字段为 2.1.0；README 写明 CI 目标 Godot 4.7.2。实际兼容性仍需本机导入验证。
- LICENSE 文件为 MIT，版权行是 Copyright (c) 2024 sempitern0。集成时需保留版权和许可文本；仍须检查实际复制目录及依赖的许可。
- README 提供的主要接口包括 start_board、get_cell、get_matches、can_swap_cells、get_valid_swap_targets、swap_pieces、shuffle、lock/unlock，以及 state_changed、swap_accepted、swap_rejected、consumed_sequence、drawed_pieces、finished_available_movements、event_emitted 等信号/事件。
- 可通过 Match3Piece 子类的 match_with、trigger、spawn 扩展特殊棋子；Match3MovementAdapter 可扩展交换约束；Match3Animator、Match3Highlighter 和 Match3Reaction 可扩展表现与事件响应。
- Match3BoardConfiguration.empty_cells 可标记禁用格；配置项还覆盖移动模式、补充模式、匹配形状和特殊棋子生成规则。该能力不等于已验证任意不规则棋盘都能正确工作。
- 事件时序有重要约束：SEQUENCE_CONSUMED 发生在普通匹配棋子真正移除之前；STATE_CHANGED 发生在状态变化时，不代表动画已经结束。事件回调不应保存即将销毁的棋子引用，也不应在同步回调中重入修改棋盘状态机。
- 固定 random_seed 只保证相同配置、棋子顺序和生成调用序列下的加权生成序列可复现；shuffle 和其他随机操作不在此保证范围内。因此不能把它直接视为完整对局的确定性随机流。
- 上游回归测试可用 python3 scripts/ci/run_tests.py --godot <godot executable> 执行；上游文档说明该测试集覆盖移动规则、对角/重力行为、事件/Reaction API 等，但本项目尚未实际运行。

### 对本项目的初步影响（静态分析推论）

1. Trispark 具备基础匹配、交换、生成、动画和扩展钩子，值得继续做隔离验证。
2. 尚未从文档确认它提供完整、不可变、可复制的 BoardSnapshot，也未确认能将逻辑模拟与渲染完全分离；这是 TSP-04 / TSP-08 的核心风险。
3. 事件发生时点可能影响目标计数、障碍受击和模拟器同步。必须通过运行日志确认完整结算顺序，不能仅依赖信号名称推断。
4. 固定种子不覆盖完整对局随机性；如果项目要求求解器与真实游戏逐步一致，可能需要自有随机流或自建逻辑模拟层。
5. 现阶段结论仍为 **继续隔离实验（候选，不采用）**。上述内容仅为上游文档静态检查，不是 TSP 测试通过记录。
