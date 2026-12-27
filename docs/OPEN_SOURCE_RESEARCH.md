# 开源项目与资料参考

本页记录研究候选，不代表已经审计、采用或集成。仓库功能描述来自初步检索线索；正式采用前必须检查源码、最近提交、Issue、依赖、许可证和实际运行结果。

## 1. 候选仓库
| 仓库 | 初步研究方向 | 研究重点 | 当前判断 |
|---|---|---|---|
| [iamehmetozdemir/match3-unity](https://github.com/iamehmetozdemir/match3-unity) | Unity 三消核心 | 规则与表现分离、特殊元素、障碍、测试 | 优先检查源码与许可证 |
| [AlperenGarip/Match3](https://github.com/AlperenGarip/Match3) | Royal Match 风格三消 | 关卡、障碍、强化道具、组合效果 | 优先检查道具组合实现 |
| [dgkanatsios/MatchThreeGame](https://github.com/dgkanatsios/MatchThreeGame) | 经典 Unity 三消示例 | 匹配、交换、消除基础流程 | 适合基础原理，不预设可作底座 |
| [bakasladjan/Match-3](https://github.com/bakasladjan/Match-3) | 特殊棋子与强化道具 | 火箭、炸弹、彩球、纸飞机及组合 | 检查规则覆盖和维护情况 |
| [Meirshomron/Match-3](https://github.com/Meirshomron/Match-3) | 模块划分参考 | Powerups、Tiles、LevelData 等组织方式 | 检查数据结构与扩展性 |
| [carodak/puzzlegen](https://github.com/carodak/puzzlegen) | Python 谜题生成/求解 | BFS、棋盘生成、可解性筛选 | 求解方向优先研究 |
| [Ghamza-Jd/Match-3](https://github.com/Ghamza-Jd/Match-3) | 无可用移动与棋盘状态处理 | 检测可行动作、避免死盘 | 核验实现完整度 |

## 2. 统一审查清单
逐个记录：仓库可访问性、默认分支、最近提交、License 类型和商业使用限制、引擎/语言/版本/依赖、构建运行结果、不规则棋盘支持、匹配规则、特殊棋子与组合、障碍层级和交互、关卡数据与编辑器、测试/模拟/求解/生成能力、代码耦合和已知问题。

## 3. 复用策略
不以 Star 数或 README 功能列表作为唯一依据。最终分为三类：
- 可直接复用：运行验证通过且许可证兼容；
- 可借鉴设计：只参考架构、算法或数据模型；
- 不采用：维护差、耦合高、许可证不适合或功能不匹配。

## 4. 商业游戏资料研究
以 Gardenscapes 一类游戏作为观察对象，记录棋子种类与匹配规则、特殊棋子生成条件、组合效果、主动道具和限制、障碍层数/耐久/受击方式、关卡目标和步数、棋盘布局与补充行为、难度变化和章节节奏。记录游戏名称、平台、版本/日期、来源和证据等级（实机观察/官方资料/第三方资料/推测）。不同版本可能变化，单张截图不能代表完整规则。

## 5. 原创边界
研究通用玩法机制和技术实现，不复制商业游戏代码、图像、音效、文字、角色、品牌、关卡布局或其他受保护内容。正式发布前独立检查名称、美术、音效、素材和第三方代码权利。
