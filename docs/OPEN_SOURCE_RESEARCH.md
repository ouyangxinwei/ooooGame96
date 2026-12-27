# 开源项目与资料参考

本页记录研究候选，不代表已经审计、采用或集成。**正式项目使用 Godot，不采用 Unity。** 其他引擎项目如有价值，只能作为算法、架构或机制阅读材料，不作为项目运行依赖。

## 1. 研究优先级
1. Godot 原生三消/棋盘/关卡项目：优先调查是否能直接运行、改造或复用。
2. Godot 通用插件和工具：关卡数据编辑、状态机、动画、UI、自动测试等。
3. 引擎无关的算法项目：棋盘匹配、求解、搜索、程序化生成。
4. Unity 等其他引擎项目：仅在其机制或算法有独特参考价值时阅读，不迁移其运行环境。

## 2. 已有候选（仅供算法/结构研究）
| 仓库 | 初步研究方向 | 使用边界 |
|---|---|---|
| [iamehmetozdemir/match3-unity](https://github.com/iamehmetozdemir/match3-unity) | 三消核心、特殊元素、障碍 | Unity 项目，仅阅读规则/架构思路 |
| [AlperenGarip/Match3](https://github.com/AlperenGarip/Match3) | 商业风格关卡、强化道具、组合效果 | Unity 项目，仅阅读机制设计 |
| [dgkanatsios/MatchThreeGame](https://github.com/dgkanatsios/MatchThreeGame) | 匹配、交换、消除基础流程 | Unity 项目，仅作为基础原理参考 |
| [bakasladjan/Match-3](https://github.com/bakasladjan/Match-3) | 特殊棋子与强化道具 | Unity 项目，仅阅读玩法实现思路 |
| [Meirshomron/Match-3](https://github.com/Meirshomron/Match-3) | Powerups、Tiles、LevelData 组织 | Unity 项目，仅阅读模块划分 |
| [carodak/puzzlegen](https://github.com/carodak/puzzlegen) | Python 谜题生成/求解、BFS | 可研究算法，需核验规则适配 |
| [Ghamza-Jd/Match-3](https://github.com/Ghamza-Jd/Match-3) | 无可用移动检测与棋盘状态 | Unity 项目，仅阅读算法思路 |

## 3. 仓库审查标准
逐个记录仓库可访问性、默认分支、最近提交、License 类型和商业使用限制、引擎/语言/版本/依赖、构建运行结果、不规则棋盘支持、匹配规则、特殊棋子与组合、障碍层级和交互、关卡数据与编辑器、测试/模拟/求解/生成能力、代码耦合和已知问题。

最终分为：可直接复用（Godot 兼容、运行验证通过且许可证兼容）、可移植/借鉴设计（只参考架构或算法）、不采用（维护差、耦合高、许可证不适合或功能不匹配）。

## 4. 商业游戏资料研究
以 Gardenscapes 一类游戏作为观察对象，记录棋子种类与匹配规则、特殊棋子生成条件、组合效果、主动道具和限制、障碍层数/耐久/受击方式、关卡目标和步数、棋盘布局与补充行为、难度变化和章节节奏。记录游戏名称、平台、版本/日期、来源和证据等级（实机观察/官方资料/第三方资料/推测）。不同版本可能变化，单张截图不能代表完整规则。

## 5. 原创边界
研究通用玩法机制和技术实现，不复制商业游戏代码、图像、音效、文字、角色、品牌、关卡布局或其他受保护内容。正式发布前独立检查名称、美术、音效、素材和第三方代码权利。
