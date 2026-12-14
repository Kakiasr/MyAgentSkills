# MyAgentSkills

本仓库保存 [rea-local](plugins/rea-local/README.md) 插件和 [独立技能](skills)。本机通过 `.agents/skills` 到 `skills/` 的目录链接发现独立技能。

## 从体验出发设计与评估游戏

| 想解决的问题 | 独立技能 | 推演示例 |
| --- | --- | --- |
| 同一手牌为什么值得换个位置或顺序？ | [行动策略](skills/game-action-strategy/SKILL.md) | [即时得分、提前布局与反馈](skills/game-action-strategy/references/decision.md) |
| 一次改造如何让玩家创造并验证自己的解法？ | [构筑](skills/game-buildcraft/SKILL.md) | [成线、计分与流派扩展](skills/game-buildcraft/references/routes.md) |
| 哪些资源值得规划，何时应该减少管理？ | [资源管理](skills/game-resource-management/SKILL.md) | [四行表、跨期收支与体验取舍](skills/game-resource-management/references/ledger.md) |

同一机制可以用三种角度分析。以一次购买为例，追问“买完后下一手牌怎么打”用行动策略，追问“为什么把这两个零件装在一起”用构筑，追问“为什么现在花这笔钱”用资源管理。综合评估时固定同一初始局面，沿着“支出改变可装配的零件，零件改变打法，对局表现改变下次预算与改造需求”追踪实际规则。

## minigame项目生产技能

项目内入口由 `Assets/Skills/README.md` 维护。对象内容遵循项目配置总表，已有资源覆盖遵循项目工单。

| 名称 | 技能 | 功能 |
| --- | --- | --- |
| 内容设计 | [minigame-design-config](skills/minigame-design-config/SKILL.md) | 设计卡牌、贴纸和标签的效果、数值及配方，从配置总表同步实现 |
| 静态美术 | [minigame-art-production](skills/minigame-art-production/SKILL.md) | 按资产类别制作图像，核对原生像素、导入参数和实际资源引用 |
| 动效与特效 | [minigame-motion-vfx](skills/minigame-motion-vfx/SKILL.md) | 设计并实现动效与特效，明确触发、打断、重入和生命周期清理 |
| 音频制作与接入 | [minigame-audio-production](skills/minigame-audio-production/SKILL.md) | 制作音效、音乐与语音，核对来源、听感及真实播放和停止链路 |
| 文案与内联 | [minigame-copy-localization](skills/minigame-copy-localization/SKILL.md) | 保持配置总表原文，处理必要内联、成长数值绑定和指定语言映射 |
| 标签美术 | [tag-asset-production](skills/tag-asset-production/SKILL.md) | 以电影或专辑为参考制作标签，支持多语言艺术字、局部改稿及交付 |
