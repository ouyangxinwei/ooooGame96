# 关卡数据 Schema 设计（Level Schema V1）

> 状态：SPECIFIED（概念规格；尚未实现 JSON Schema 或 Godot Loader）。目标是让关卡内容与场景、脚本和 AutoPlayer 解耦。

## 1. 设计原则
- 稳定 level_id 与显示序号分离，排序变化不改变 ID。
- 文件只描述关卡数据，不保存运行时 Node 路径或资源实例引用。
- Schema 版本化；未知必需字段/枚举值报错。
- seed、初始棋盘和生成规则共同决定可复现性。
- 静态校验通过不等于关卡可解；必须另做模拟和抽查。
- 1,000 关按章节分文件、按需加载；扩展到 10,000 关不改变格式。

## 2. 推荐目录
levels/manifest.json
levels/chapter_01/L000001.json
levels/chapter_01/L000002.json
levels/chapter_02/L000101.json

manifest 保存目录元数据与索引，不复制关卡主体。关卡 ID 示例 L000001；显示序号可独立调整。

## 3. 顶层字段

| 字段 | 类型 | 必需 | 说明 |
|---|---|---:|---|
| schema_version | string | 是 | 当前建议 1.0 |
| level_id | string | 是 | 稳定唯一 ID |
| display_order | integer | 是 | UI 显示序号 |
| chapter_id | string | 是 | 章节归属 |
| title | string | 否 | 内部名称 |
| status | enum | 是 | DRAFT / REVIEW / VERIFIED / RELEASED |
| seed | integer | 是 | 逻辑随机种子 |
| board | object | 是 | 拓扑、格子、下落和生成点 |
| pieces | array | 是 | 初始棋子 |
| blockers | array | 否 | 初始障碍 |
| objectives | array | 是 | 目标列表 |
| move_limit | integer | 是 | 最大动作步数 |
| rules | object | 是 | 关卡规则覆盖 |
| boosters | object | 否 | 道具库存与可用列表 |
| difficulty | object | 否 | 难度标签和评估数据 |
| provenance | object | 是 | 来源、生成方式和审查记录 |

## 4. 棋盘表示

V1 显式列出有效格，不仅依赖矩形宽高推断。board 包含 width、height、cells、gravity_lanes、spawn_points 和可选 exits。

每个有效格由 x/y 唯一标识；不存在的坐标是洞，不是空格。gravity_lanes 按上游到下游顺序列出坐标。V1 不自动推断跨洞、传送或分叉路径。SpawnPoint 必须连接至少一个可填充格，并定义非空生成池。

## 5. Piece / Blocker / Objective

Piece：piece_id、坐标、基础类型、特殊类型和参数。初始棋子坐标唯一且属于有效格。

Blocker：blocker_id、坐标、类型、层数/耐久和能力字段。阻挡交换、下落、生成等行为必须与 Core Rules 一致。

V1 Objective 类型建议：
- COLLECT_PIECE：收集指定基础类型棋子。
- REMOVE_BLOCKER：清除指定障碍类型或层数。
- DELIVER_OBJECT：目标物送至出口（需专用移动规则）。
- ACTIVATE_TARGET：达到指定对象触发次数。

每个目标包含唯一 objective_id、type、required、mandatory 和类型参数。目标必须映射到规则事件，禁止 UI 直接增加进度。

## 6. 示例结构（仅字段示意，不是可玩关卡）

{
  "schema_version": "1.0",
  "level_id": "L000001",
  "display_order": 1,
  "chapter_id": "CH01",
  "title": "基础匹配教学",
  "status": "DRAFT",
  "seed": 20261227,
  "board": {
    "width": 6,
    "height": 6,
    "cells": [{"x": 0, "y": 0}, {"x": 1, "y": 0}, {"x": 2, "y": 0}],
    "gravity_lanes": [],
    "spawn_points": []
  },
  "pieces": [],
  "blockers": [],
  "objectives": [
    {"objective_id": "OBJ_RED", "type": "COLLECT_PIECE", "piece_kind": "RED", "required": 10, "mandatory": true}
  ],
  "move_limit": 20,
  "rules": {
    "piece_kinds": ["RED", "BLUE", "GREEN", "YELLOW"],
    "allow_special_swap": true,
    "allow_initial_matches": false,
    "shuffle_attempt_limit": 3
  },
  "boosters": {"available": [], "inventory": {}},
  "difficulty": {"tier": "INTRO", "tags": ["tutorial"]},
  "provenance": {"origin": "original", "reference_urls": [], "license_review": "NOT_APPLICABLE"}
}

示例只有三个有效格且棋子、通道为空，不能加载为可玩关卡。

## 7. 静态校验

加载前校验：
1. schema_version 受支持。
2. level_id 唯一且格式合法；display_order 合法。
3. 坐标为整数且位于边界内；有效格无重复。
4. pieces、blockers、objectives 的 ID 唯一。
5. 初始棋子坐标不重复且属于有效格。
6. 障碍坐标有效，叠层符合 V1 限制。
7. 重力通道引用有效格、顺序合法且不重复。
8. SpawnPoint 连接可填充格，生成池非空。
9. move_limit 为正整数；required 为非负整数。
10. 目标参数、棋子/特殊棋子/障碍/道具类型在注册表中。
11. seed 在实现支持的整数范围内。
12. 初始匹配、无合法移动、无法生成和不可达目标按规则策略检查。
13. provenance 完整；引用第三方来源时许可证审查状态明确。

错误返回 level_id、JSON 路径、错误码和可读说明，不能只报“加载失败”。

## 8. 关卡生命周期

DRAFT → REVIEW → VERIFIED → RELEASED。
- DRAFT：初稿，允许不完整。
- REVIEW：静态校验通过，等待模拟和人工检查。
- VERIFIED：静态校验、求解/多策略模拟和指定人工验收通过，有报告与版本。
- RELEASED：纳入正式内容包。

求解状态必须区分 SOLVED、PROVEN_UNSOLVABLE、BUDGET_EXHAUSTED、INVALID_LEVEL。预算耗尽不等于无解。

## 9. manifest 建议

manifest 包含 manifest_version 和 levels 数组；每项记录 level_id、display_order、chapter_id、相对文件路径、状态和标签。加载器校验 ID 唯一与路径存在，关卡主体按需加载。

## 10. 后续实现拆分
1. 将字段定义转成正式 JSON Schema。
2. 编写纯逻辑 LevelValidator。
3. 编写 LevelRepository 和错误报告。
4. 建立 5 个覆盖不同机制的样例关卡。
5. 加入批量校验、求解报告和 manifest 生成。
