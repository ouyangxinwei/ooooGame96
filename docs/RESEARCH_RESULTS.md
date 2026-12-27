# Godot 三消开源项目与 AI 方案调查结果

调查日期：2026-12-27

## 一、结论

没有找到一个可直接作为 Gardenscapes 完整替代品的 Godot 开源仓库。但找到一个很值得验证的 Godot 棋盘插件、若干功能型 Demo，以及一个包含 Beam Search、复杂特殊棋子组合、障碍和 9,999 关程序生成的浏览器三消项目。

**推荐组合方案：Trispark 作为棋盘底层候选；项目自建规则/效果/障碍/目标系统；参考 justa-cai 的 AI 和关卡生成思路并用 GDScript 重写；自行建设关卡数据与演示系统。**

本次只完成公开仓库和 README/许可证的初步审查，尚未本机 clone、运行、测试或集成。因此以下均是候选判断，不代表已经验收。

## 二、优先候选

### A. Dragonboon/Trispark — 最推荐的 Godot 棋盘框架候选
仓库：https://github.com/Dragonboon/Trispark

- Godot 4.7.2 CI 目标，GDScript 插件，MIT License。
- 九种移动模式、点击/拖动/滑动输入、三种补充模式。
- 横向/纵向/T/L 匹配、可选对角匹配、最小匹配长度和特殊棋子生成规则。
- 可替换棋子/格子场景、动画器、高亮器、Movement Adapter、Godot Signals 和 Reaction Resources。
- 有 Demo、文档、headless 回归测试，无必需外部依赖。
- 提供合法交换检查、合法目标查询、匹配查询、交换、洗牌、锁定/解锁等 API。

**适合复用：** 棋盘格与棋子组织、输入/移动规则、匹配基础、动画和事件扩展接口。

**不能直接解决：** 完整关卡目标、多层障碍、主动道具库存、复杂特殊棋子组合矩阵、关卡编辑/管理、自动玩家和 1,000 关生成。

**建议：** 首选进入隔离实验分支。重点验证不规则棋盘、障碍阻挡/耐久、自动玩家状态快照、事件顺序和连锁效果。如果扩展点不合适，保留设计思路并自建 BoardModel，不要让全项目被插件内部结构绑死。

### B. justa-cai/match-three-game — AI 与复杂玩法的重点研究对象
仓库：https://github.com/justa-cai/match-three-game

这是浏览器 JavaScript 项目，不是 Godot，但与本项目的“真实自动演示 + 复杂玩法 + 大量关卡”目标高度相关。README 声明包含：
- 9,999 个由纯函数、难度曲线和每关种子生成的关卡。
- 条纹块、彩色炸弹、包裹块和多种特殊棋子组合引爆。
- 石块和两阶段冰块障碍，障碍影响下落和补充分段。
- Beam Search AI、提示、自动演示、暂停、调速和调试可视化。
- 目标意识 AI：同时考虑分数、收集目标和破坏障碍。
- 确定性随机数、状态哈希、搜索剪枝、游戏与模拟共用结算逻辑。

**适合借鉴：** Beam Search、目标价值折算、状态/随机流建模、特殊棋子组合矩阵、障碍受击和分段下落、纯逻辑核心与渲染分离、程序化关卡曲线。

**限制：** 非 Godot；规则是作者自己的简化游戏，并不等同于 Gardenscapes；仓库未找到 LICENSE 文件，当前不能复制或移植其代码。

**建议：** 作为 AI/规则设计的高优先级参考，用本项目规则模型在 GDScript 中重新实现相同类别的搜索能力。

### C. Cwjlearner/godot4-match3-demo — 特殊棋子与表现参考
仓库：https://github.com/Cwjlearner/godot4-match3-demo

- Godot 4.6 + GDScript，数据驱动、逻辑/表现分层。
- 8×9 棋盘、任务目标、交换/消除/下落/连锁。
- 四种特殊方块：大炸弹、螺旋桨、横排炸弹、竖列炸弹。
- AOE 链式引爆和特殊组合技、天气特效、任务 HUD 粒子反馈、新手引导和中英文界面。
- README 提供 headless 回归测试入口。

**适合借鉴：** 特殊棋子表现、组合引爆反馈、任务 HUD、引导、场景组织和测试流程。

**限制：** 仓库未发现 LICENSE 文件，不能假定允许商业复用；未逐个文件核验素材权利。

**建议：** 仅作功能/视觉/交互参考；如需复制代码先取得作者授权。

### D. albuquerque/match-3-game — Booster 与关卡功能参考
仓库：https://github.com/albuquerque/match-3-game

- Godot 4.5，10 个渐进关卡，JSON 关卡定义。
- 横/竖清除棋子和炸弹；9 种 Booster：Hammer、Shuffle、Swap、Chain Reaction、Bomb 3×3、Line Blast、Tile Squasher、Row Clear、Column Clear。
- 自动洗牌、目标分数、主题、金币/宝石/生命/奖励系统。
- 包含 Android AdMob 和自定义 Java 插件。

**适合借鉴：** 主动道具分类、JSON 关卡格式、UI/经济系统拆分。

**限制：** README 的 License 仍为 “Add your license here”，不能视为已授权；含本项目不需要的广告和 Android 依赖。

**建议：** 只研究功能清单和数据组织，不复制代码。

## 三、辅助候选

### E. KenneyNL/Starter-Kit-Match-3
https://github.com/KenneyNL/Starter-Kit-Match-3

Godot 4.6 基础模板，代码易读，含动画/声音/粒子和 CC0 2D 素材；代码 MIT。适合基础模板、占位素材和 Godot 结构参考，不具备复杂商业玩法。

### F. luiz734/match3_game
https://github.com/luiz734/match3_game

Godot 4 项目，MIT License；核心 match_3_core.gd 和 grid.gd 有开发说明。适合基础棋盘逻辑对照。README 以 Godot 4.1.2 为目标且文档不完整，需升级/兼容性检查。

### G. carodak/puzzlegen
https://github.com/carodak/puzzlegen

Python 程序化 Match-3 谜题生成和 BFS 求解，支持批量生成、求解、可视化和导出。GPL-3.0；规则偏简化谜题，与本项目的特殊棋子、复杂障碍和主动道具并不等价。

**建议：** 研究 BFS、批量生成和报告思路；不建议直接并入计划中的商业发行代码，除非先完成 GPL-3.0 兼容性评估。

## 四、自动玩家/AI 判断

本项目自己掌握棋盘状态，不建议使用截图识别机器人。截图识别适用于控制无法访问内部状态的第三方游戏，会引入识别错误、分辨率适配和输入同步问题。

**推荐内部状态驱动的 AutoPlayer：**
1. 从 BoardModel 获取当前逻辑状态快照。
2. 枚举合法 Action。
3. 在模拟状态副本中评估候选动作。
4. 选择一个 Action。
5. 通过和真人输入共用的 submit_action(action) 提交。
6. 等待真实规则结算完成，再读取新状态。
7. 重复到通关、失败或暂停。

AI 不能直接修改棋盘、目标计数或胜负状态。

### AI 迭代路线
- V1：合法动作枚举 + 贪心启发式，先稳定完成简单关卡。
- V2：Beam Search，考虑目标、障碍、特殊棋子和组合收益。
- V3：多策略模拟、难度估计、批量求解和关卡质量报告。

搜索设置时间/节点预算；“预算耗尽未找到解”不能报告成“无解”。

## 五、1,000 关到 10,000 关方案

不要为 1,000 关复制 1,000 个场景，也不要只用完全随机生成。

采用数据驱动关卡 + 混合生产流水线：
- 每关稳定 ID，统一 JSON/Resource Schema。
- 配置包含棋盘拓扑、初始棋子、障碍、目标、步数、特殊规则、随机种子、难度标签和 Schema 版本。
- 1,000 关由人工设计、模板变化、规则约束生成混合组成。
- 候选关卡经过 Schema 校验、初始合法移动检查、求解器验证、多策略模拟和人工抽查。
- 开发/演示选关允许输入编号、章节或范围直接进入，不受逐关解锁限制。
- 10,000 关是数据、加载、搜索和测试架构的扩展目标，不要求首期制作 10,000 个高质量关卡。

建议先做 20～30 个覆盖核心机制的代表关卡，再扩到 100，最后扩到 1,000。

## 六、许可证初步结论

| 项目 | 当前发现 | 建议 |
|---|---|---|
| Trispark | MIT | 可进入代码复用候选；保留版权/许可证并先做集成测试 |
| Kenney Starter Kit | MIT；素材 CC0 | 可作为基础模板/占位素材候选 |
| luiz734/match3_game | MIT | 可研究/候选复用，需升级和测试 |
| puzzlegen | GPL-3.0 | 只研究算法，不直接并入商业项目，除非完成许可证评估 |
| justa-cai/match-three-game | 未找到 LICENSE | 不复制代码，仅参考公开机制/算法描述 |
| Cwjlearner/godot4-match3-demo | 未找到 LICENSE | 不复制代码/素材；仅研究功能设计 |
| albuquerque/match-3-game | License 为占位文本 | 不复制代码/素材，先取得明确授权 |

正式使用前仍需检查素材、字体、音效、依赖插件和第三方子目录的独立许可证。

## 七、推荐执行方案（无需等待额外确认）

1. 以 Godot 4.7.x 为调查基线；最终锁定实际安装稳定版和插件兼容版本。
2. 在隔离实验项目验证 Trispark，不立即把整个游戏架构绑定在插件上。
3. 建立自有 BoardModel、Action、Effect、Objective 数据契约，必要时可替换棋盘插件。
4. 自研 MatchResolver、EffectResolver、ObstacleSystem、ObjectiveTracker 和 LevelRepository。
5. 真人与 AutoPlayer 共用合法 Action 提交接口。
6. 参考 justa-cai 的 Beam Search 思路，用本项目规则模拟器重写；先贪心后 Beam Search。
7. 先完成 20～30 个代表关卡、自动实时演示、任意选关和暂停/重置，再扩到 100/1,000 关。

## 八、尚未完成的核验

- 尚未本机运行 Trispark、Kenney Starter Kit 或 luiz734 项目。
- 尚未检查 Trispark 事件回调中的棋盘状态是否适合 AI 快照/模拟。
- 尚未完成多层障碍、主动道具、目标状态和特殊组合扩展原型。
- 尚未把 Beam Search 移植到 GDScript，也未做复杂关卡性能测试。
- 尚未建立真实 1,000 关数据集。
- Gardenscapes 具体版本机制仍需实机记录确认，不能将参考项目机制当成原作事实。
