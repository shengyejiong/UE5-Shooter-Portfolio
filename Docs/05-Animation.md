# 05 · 移动、动画参数与界面

[返回首页](../README.md) · [架构](01-Architecture.md) · [复习手册](08-Review.md)

角色跟随控制器 Yaw，移动方向取控制器水平旋转的 X、Y 轴。弹簧臂初长 200，偏移 (0,60,90)。站立和蹲姿速度初值为 650、300，地面摩擦力为 2、100。地面按左 Shift 切换，胶囊半高在 88 与 44 间插值，网格反向补偿高度差。蹲姿按空格先站起，普通跳跃调用父类。

```mermaid
flowchart LR
    A[TryGetPawnOwner] --> B[玩家动画实例]
    B --> C[平面速度与方向差]
    B --> D[战斗状态与武器类型]
    B --> E[TurnInPlace]
    B --> F[Lean]
    C --> G[供动画蓝图读取]
    D --> G
    E --> G
    F --> G
```

## UpdateAnimationProperties 的阅读顺序

1. NativeInitializeAnimation 缓存角色，更新时可重取。Speed 忽略 Z，bIsAccelerating 读当前加速度。MovementOffsetYaw 取速度朝向相对基础瞄准的归一化偏航差，非零速度时保存 LastMovementOffsetYaw。
2. OffsetState 优先级为换弹、空中、瞄准、腰射。bEquipping 另存。bShouldUseFABRIK 仅在空闲或射击冷却为真，表示允许使用，不能证明 IK 节点已执行。
3. TurnInPlace 读取 Pitch。移动或悬空时清根偏移，静止时扣除角色帧间偏航变化。Turning 曲线为正时用 Rotation 曲线差值补偿，并把剩余偏移限制在 ±90°。
4. RecoilWeight 在换弹或装备时为 1。其他情况下原地转身为 0，蹲姿为 0.1，站立瞄准为 1，普通站立为 0.5。Lean 把归一化偏航变化除以帧时长，以速度 6 插值，YawDelta 限制在 ±90。排查异常时注意零帧时长。
5. UGruxAnimInstance 的同名更新函数只缓存 AEnemy 并取水平速度。两类更新函数均暴露为 BlueprintCallable，调用频率及图内混合方式待查。

## 编辑器核对表

| 观察点 | C++ 入口 | 需核对的外部连接 |
|---|---|---|
| 开火、换弹、切枪 | StartFire 段、表中换弹段、Equip 段 | 插槽与段名，GrabClip、ReleaseClip、FinishReloading、FinishEquipping 的通知 |
| 眩晕与死亡 | EndStun、双方 FinishDeath、敌人 SetStunned | 蒙太奇中断和结束是否都能收尾 |
| 脚下材质 | GetSurfaceType 向下查 400 单位并请求物理材质 | SurfaceType1 至 5 依次为 Metal、Stone、Tile、Grass、Water。FootstepsNotify 资产存在，具体音效分支未知 |
| HUD | 控制器 BeginPlay 创建 HUDOverlay，角色广播 EquipItemDelegate、HighlightIconDelegate | 核对 ShooterHUDOverlay、InventoryBar、WeaponSlot 的绑定及准星倍率消费 |
| 受击数字 | ShowHitNumber 事件、StoreHitNumber | 核对创建控件后是否回传给敌人，详见 [伤害](07-Damage.md) |

本地发现 ShooterAnimBP、GruxAnimBP、KhaimeraAnimBP 等资产文件，未解析其节点、父类或实例参数。建议 PIE 中选中实际调试实例，依次观察静止转向、横移、按住右键换弹、受击中断。
