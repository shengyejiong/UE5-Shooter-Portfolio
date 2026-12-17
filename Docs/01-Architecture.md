# 01 · 项目结构与依赖

[返回首页](../README.md) · [复习手册](08-Review.md)

以下统计来自本地完整工程。Source 共 15 个头文件、13 个实现文件和 3 个构建文件，合计 4,941 行。下图的空心三角表示继承或接口实现，虚线箭头表示使用。引擎类只画直接基类。U 与 I 两个接口声明共同定义一个 Unreal 接口。

```mermaid
classDiagram
    AGameModeBase <|-- AShooterGameModeBase
    APlayerController <|-- AShooterPlayerController
    AShooterPlayerController ..> UUserWidget : HUDOverlay
    ACharacter <|-- AShooterCharacter
    ACharacter <|-- AEnemy
    AAIController <|-- AEnemyController
    AActor <|-- AItem
    AItem <|-- AWeapon
    AItem <|-- AAmmo
    AActor <|-- AExplosive
    UInterface <|-- UBulletHitInterface
    IBulletHitInterface <|.. AEnemy
    IBulletHitInterface <|.. AExplosive
    UAnimInstance <|-- UShooterAnimInstance
    UAnimInstance <|-- UGruxAnimInstance
    UShooterAnimInstance ..> AShooterCharacter
    UShooterAnimInstance ..> AWeapon
    UGruxAnimInstance ..> AEnemy
    AShooterCharacter --> AItem : Inventory
    AShooterCharacter --> AWeapon : EquippedWeapon
    AShooterCharacter ..> AAmmo : PickupAmmo
    AItem ..> AShooterCharacter : FinishInterping
    AAmmo ..> AShooterCharacter : AmmoSphereOverlap
    AShooterCharacter ..> IBulletHitInterface : BulletHit
    AShooterCharacter ..> AEnemy : HeadBone
    AShooterCharacter ..> AEnemyController : CharacterDead
    AEnemy ..> AShooterCharacter : DoDamage
    AEnemy --> AEnemyController : Blackboard
    AEnemyController ..> AEnemy : OnPossess
    AExplosive ..> ACharacter : ApplyDamage
    FTableRowBase <|-- FItemRarityTable
    FTableRowBase <|-- FWeaponDataTable
    AItem ..> FItemRarityTable
    AWeapon ..> FWeaponDataTable
    AShooterCharacter ..> FInterpLocation
```

## 谁拥有数据

| 类型 | 职责与边界 |
|---|---|
| AShooterGameModeBase | 空的原生规则基类。全局指定 BP 子类，默认 Pawn、Controller 与地图覆盖需进编辑器检查 |
| AShooterPlayerController | BeginPlay 按 HUDOverlayClass 创建 UUserWidget，加入视口并显示。未在此处绘制准星 |
| AShooterCharacter | 绑定输入，拥有相机、战斗状态、武器引用、背包、备弹、插值点和生命。对敌人做专门判定 |
| AItem | 管理可见性、碰撞、高亮、稀有度与拾取过程。通过 Character 把结果交回角色 |
| AWeapon | 在物品基础上持有弹匣、射速和表现数据，负责抛落、滑套与弹量操作 |
| AAmmo | 静态网格作为根，增加自动拾取球，沿用物品计时和回调 |
| UShooterAnimInstance / UGruxAnimInstance | 分别读取玩家及其武器、敌人 Pawn，前者计算姿态参数，后者提取平面速度 |
| AEnemyController | 创建黑板与行为树组件，接管敌人时按树的 BlackboardAsset 初始化 |
| AEnemy | 维护感知与近战碰撞、黑板写入、攻击间隔、受击数字和死亡 |
| UBulletHitInterface / IBulletHitInterface | 前者是反射声明，后者声明 BlueprintNativeEvent，传入命中、射手与控制器 |
| AExplosive | 实现命中接口，对重叠的 ACharacter 结算一次伤害后自毁 |

## 构建与配置核对

- 项目描述 关联 5.0，已有本机构建收据与日志标明 5.0.3。Shooter 是 Default 阶段加载的 Runtime 模块，附加依赖 Engine、AIModule。ModelingToolsEditorMode 只针对 Editor。
- Game 和 Editor 目标均用 V2，加入 Shooter。模块 采用显式或共享 PCH，公开依赖 Core、CoreUObject、Engine、InputCore、UMG、PhysicsCore、NavigationSystem、AIModule，无显式私有依赖。Shooter.cpp 注册主模块。
- DefaultEngine.ini 指向桌面高画质、DX12、网格距离场、动态全局光照与反射方法 1、虚拟阴影、CustomDepth 3。Recast CellHeight 为 25。保留 TP_Blank 名称和 GameMode 重定向。物理表面与 Shooter.h 宏对应见 [05](05-Animation.md)。
- DefaultInput.ini 使用 PlayerInput 和 InputComponent，12 个动作、6 个轴名共 10 条轴映射。设备轴配置不等于已经绑定手柄玩法。DefaultGame.ini 仅设项目 ID，DefaultEditor.ini 只有空白。HoloLens/HoloLensEngine.ini 有设备、SDK、能力设置，不能据此认定已移植。
- Assets 是本地导入素材，Content 包含地图及依赖，Script 当前为空。Saved 下本机配置与日志仅作辅助证据，不随展示版分发。

| 用途 | 包路径 |
|---|---|
| 编辑器启动 | `/Game/_Game/Maps/DefaultMap` |
| 游戏默认 | `/Game/ModSciInteriors/Maps/Example_2_Dynamic` |
| 全局模式 | `/Game/_Game/GameMode/ShooterGameModeBaseBP.ShooterGameModeBaseBP_C` |
| 最近 PIE 历史 | `/Game/Prototypes/ShooterPrototype`，日志记录 ShooterGameModeBaseBP_C |

## 设计得失与下一步

数据表将枪械差异集中到行结构，物品状态集中配置碰撞，委托允许 UI 订阅槽位变化。两次检测便于分别排查视角与枪口。代价是角色同时负责输入、表现、弹药、伤害分派和背包，敌人也同时维护黑板和 UI。接口已抽象命中反馈，骨骼与伤害仍直接依赖 AEnemy。

| 优先级 | 源码证据与后续建议，本轮均未改动 |
|---|---|
| 高 | BeginPlay 在 SpawnDefaultWeapon 可能返回空时继续访问 EquippedWeapon。先验证默认类与生成结果。OnPossess 也需验证 BlackboardAsset |
| 高 | GetInterpLocation、IncrementInterpLocItemCount 允许 Index 等于 Num，缺负数判断。后续统一使用 IsValidIndex，验证 -1、0、6、7 |
| 高 | 换弹与换枪先改状态再检查蒙太奇。中断或缺回调可能卡住。为正常、受击和取消各设计一次收尾测试 |
| 中 | SetLookRates 在非瞄准分支两次写 BaseTurnRate，BaseLookUpRate 可能沿用瞄准值。蹲姿跳起仅恢复速度，需核对摩擦力；用方向键和蹲起滑行复测 |
| 中 | 硬编码表路径、黑板键和骨骼名容易因资源移动失效。可增加资源校验，再按职责逐步分离背包与射击 |
| 低 | 物品逐帧更新材质，敌人逐帧投影数字，爆炸物有空 Tick。先用 Insights 测量再考虑按状态停用 |

我跟随 Stephen Ulibarri 的《Unreal Engine C++ The Ultimate Shooter Course》逐行编写课程练习代码，自行导入和配置素材，并在 Unreal Engine 5.0.3 中完成 Windows 打包与试玩。课程提供了主要玩法的设计与实现思路。对照材料见[讲师的课程项目与素材仓库](https://github.com/DruidMech/UE4-CPP-Shooter-Series)。
