# Worked Examples

## Example A: Farming Game

**One-Sentence Concept**  
一款轻松的俯视角种田小游戏，玩家在一块小土地上完成开垦、播种和收获。

**Core Experience**  
看着一块空地逐渐长出作物的满足感。

**Minimum Play Loop**  
`移动 → 开垦 → 播种 → 浇水 → 成长 → 收获`

**First Version Only**
- 一张固定大小的小地图；
- 一个可移动的占位角色；
- 几块可开垦土地；
- 一种种子；
- 三阶段作物成长；
- 成熟后可以收获并增加数量。

**Not Now**  
NPC、商店、天气、昼夜、复杂背包、剧情和正式美术。

**Graybox Plan**  
角色先用圆形，土地用色块，作物用三种大小不同的绿色图形，收获数量用文字显示。

**First 30-Minute Task**  
只让占位角色可以八方向移动。

**Completion Check**
- WASD 和方向键都能移动；
- 斜向速度不会更快；
- 松开按键后角色停止；
- 运行时没有新增红色报错。

**Save Point**  
`种田Demo-01-玩家可以移动`

---

## Example B: Top-Down Roguelike Demo

**One-Sentence Concept**  
一款俯视角生存肉鸽 Demo，玩家一边移动躲避敌人，一边自动攻击并通过升级坚持更久。

**Core Experience**  
从弱小到逐渐变强，同时承受越来越大的生存压力。

**Minimum Play Loop**  
`移动 → 敌人靠近 → 自动攻击 → 拾取经验 → 三选一升级 → 压力增加 → 死亡重开`

**First Version Only**
- 一个固定场景；
- 一名可移动玩家；
- 一种追踪敌人；
- 一种自动攻击；
- 经验和三选一升级；
- 存活时间、死亡结算和重新开始。

**Not Now**  
Boss、宝箱、多地图、角色选择、联网、商城、复杂存档和大量武器。

**Graybox Plan**  
玩家、敌人和子弹使用简单图形；升级界面只用文字按钮；暂不制作正式特效。

**First 30-Minute Task**  
先建立空项目并让 Codex 只读检查入口场景、运行方式和玩家移动所需的最小文件。

**Completion Check**
- Codex 识别了正确的项目和引擎；
- 空项目可以正常运行；
- Codex 没有提前添加敌人或攻击；
- 下一步任务可以在30分钟内完成并验证。

**Save Point**  
`肉鸽Demo-00-空项目可运行`
