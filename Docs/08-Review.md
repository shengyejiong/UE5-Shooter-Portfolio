# 08 · 半小时找回项目思路

[首页](../README.md) · [架构](01-Architecture.md)

阅读时先画三栏，分别记录“谁持有数据”“谁改变它”“什么事件让操作结束”。下面按一次试玩的顺序走，断点只需观察，不必修改代码。

| 时间 | 操作与断点 | 应能解释 |
|---|---|---|
| 0–4 分钟 | 查看 [启动配置](01-Architecture.md)，在角色 BeginPlay 和控制器 BeginPlay 停下 | 哪个地图实际加载，默认枪如何进入第 0 槽，谁创建 HUD |
| 4–9 分钟 | 按住右键，单击左键，跟到 SendBullet、GetBeamEndLocation、AutoFireReset | 两次命中对象是否相同，弹匣在哪一步减少，松开按键影响哪次判断 |
| 9–14 分钟 | R 换弹，观察 ReloadWeapon、GrabClip、FinishReloading | 谁管视觉弹匣，谁保存备弹，何时允许再次开火 |
| 14–19 分钟 | E 捡枪，再按 1、F，随后接触弹药 | 比较 StartItemCurve、FinishInterping、ExchangeInventoryItems 和 PickupAmmo |
| 19–23 分钟 | 静止转身、横移、蹲起 | 对照 RootYawOffset、YawDelta、OffsetState、bShouldUseFABRIK |
| 23–30 分钟 | 观察黑板、武器盒回调、双方 TakeDamage 与 FinishDeath | 区分攻击许可、碰撞窗口、扣血、死亡动作、延迟清理 |

## 用状态反推故障

```mermaid
stateDiagram-v2
    [*] --> Unoccupied
    Unoccupied --> FireTimerInprogress : 开火
    FireTimerInprogress --> Unoccupied : 冷却结束
    Unoccupied --> Reloading : 满足换弹条件
    Reloading --> Unoccupied : FinishReloading
    Unoccupied --> Equipping : 切槽
    Equipping --> Equipping : 再切槽
    Equipping --> Unoccupied : FinishEquipping
    Unoccupied --> Stunned : 受击眩晕
    FireTimerInprogress --> Stunned : 受击眩晕
    Reloading --> Stunned : 受击眩晕
    Equipping --> Stunned : 受击眩晕
    Stunned --> Unoccupied : EndStun
```

图省略 ECS_ 前缀。死亡另用 bDead，瞄准意图另用 bAimingButtonPressed。冷却在眩晕时直接返回。FinishReloading 与 FinishEquipping 也会检查眩晕。注意结束回调若迟到，需观察到达时的真实状态。

| 现象 | 最短检查路径 |
|---|---|
| 开局异常 | DefaultWeaponClass → SpawnDefaultWeapon 返回值 → EquippedWeapon 首次访问 |
| 开火掉弹却没有打中 | BarrelSocket → 两次 Visibility → Mesh 对射线响应 → HeadBone |
| 换完弹无法再开枪 | CombatState → 蒙太奇分段 → FinishReloading 是否触发 → 是否被眩晕打断 |
| 靠近枪没有提示 | AreaSphere → 计数 → CollisionBox → TraceHitItem → PickupWidget |
| 弹药飞入但计数没变 | AmmoType → AmmoMap → ItemCount → 是否进入空匣换弹 → HUD 绑定 |
| 敌人受击后不再行动 | Stunned 和 bCanHitReact 分开看，再查清除眩晕的调用 |
| 敌人死后一直留场 | FinishDeath → DeathTimer → DestroyEnemy |

## 合上代码自测

1. 满仓手持第 3 槽时再拾枪，哪把会掉落？**第 3 槽旧枪。** 新枪继承槽号，其他槽不变。
2. 同一把枪换弹前后总量有何关系？**弹匣增加量等于该弹种备弹减少量。** 拾取与开火应分开记录。
3. 敌人处于攻击距离是否必然扣血？**还要检查对应武器碰撞盒与玩家重叠。**
4. 只实现命中接口就会按爆头规则扣血吗？**还需要通过 AEnemy 类型判断。**
5. 怎样证明新功能由个人完成？**保存课程版本、差异、动机和实测记录。** 仅凭代码差异无法确认原创归属。

建议每次复测记录地图、枪械、初始弹量、操作、断点值、画面和结果。以上是预期与排查步骤，未作本轮实测记录。
