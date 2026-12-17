# 07 · 三条伤害路径与死亡收尾

[返回首页](../README.md) · [架构](01-Architecture.md) · [复习手册](08-Review.md)

```mermaid
flowchart TD
    A[枪口射线命中 Actor] --> B{实现原生命中接口?}
    B -->|是| C[直接调用 BulletHit_Implementation]
    C --> D[敌人播放命中反馈]
    C --> E[爆炸物遍历重叠角色]
    A --> F{能转为 AEnemy?}
    F -->|是| G[比较 BoneName 与 HeadBone]
    G --> H[选伤害并转为整数]
    H --> I[ApplyDamage]
    E --> I
    J[敌人武器盒接触玩家] --> I
    I --> K[受害者 TakeDamage]
    K --> L{生命耗尽?}
    L -->|是| M[Die]
    L -->|否| N[保留剩余生命]
```

从 A 出发的两条线是先后独立检查。接口声明是 BlueprintNativeEvent，当前调用点直接进入原生实现，不能据此保证蓝图覆盖被分派。

| 来源 | 受害者与伤害 | EventInstigator / DamageCauser |
|---|---|---|
| 直射 | AEnemy，骨骼字符串相等用 HeadShotDamage，否则用 Damage。float 先赋给 int32，小数被截断 | 玩家控制器 / 玩家 |
| 爆炸 | Actor 级 GetOverlappingActors 筛选全部 ACharacter，固定 Damage 初值 100，随后销毁爆炸物 | 传入的 ShooterController / Shooter |
| 近战 | 武器盒重叠 AShooterCharacter，BaseDamage 初值 20 | EnemyController / 敌人 |

爆炸物有 OverlapSphere，实际范围看组件配置。代码没有距离衰减、视线检查或排除射手的条件。玩家自己处于重叠集合时也可能受伤。爆炸归因于射手，敌人受伤写入的 Target 因此也可能是射手。

## 敌人一侧

- BulletHit_Implementation 处理声音与粒子。TakeDamage 先写 Target，再扣血。死亡则设为 0，Die 以 bDying 防重入、隐藏血条、尝试播放死亡动作、置 Dead 并停止移动。FinishDeath 才暂停动画并启动默认 4 秒销毁计时。
- 存活时 ShowHealthBar 的原生实现重设默认 4 秒隐藏计时，HideHealthBar 由蓝图实现。默认 0.5 概率尝试 HitReactFront 并置 Stunned。0.5 至 3 秒随机计时恢复的是 bCanHitReact，清除 Stunned 另需调用 SetStunned(false)。
- 直射调用 ApplyDamage 后还触发 ShowHitNumber，布尔形参拼写为 bHealShot，头部传 true。若控件通过 StoreHitNumber 登记，Tick 将固定世界点投影到第一位玩家屏幕，默认 1.5 秒后移出映射与父控件。爆炸分支没有直接调用该数字事件。

## 玩家一侧

生命初值为 100。近战 DoDamage 后播放可用音效，SpawnBlood 尝试按 FX_Trail_L_01 或 FX_Trail_R_01 生成血效，再按玩家 StunChance 初值 0.25 判定。Stun 会排除生命为零的玩家，进入 ECS_Stunned 并尝试播放受击动作。EndStun 恢复空闲，右键仍按下时恢复瞄准。

致死时 Die 写 bDead 并尝试播放死亡动作。FinishDeath 才暂停网格动画并禁用玩家 0 输入。CharacterDead 只写回符合类型的伤害发起控制器。未见原生复活流程。可分别测试被近战击倒与被自己引爆的爆炸物击倒，检查对应黑板差异。
