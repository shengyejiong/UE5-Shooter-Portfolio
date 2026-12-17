# 03 · 武器数据与弹药账本

[返回首页](../README.md) · [架构](01-Architecture.md) · [复习手册](08-Review.md)

## 从构造到装备

AWeapon::OnConstruction 先调用父类读取稀有度，再用 StaticLoadObject 加载 `/Game/_Game/DataTable/WeaponDataTable`。类型映射为 EWT_SubmachineGUN → SubmachineGun、EWT_AssaultRifle → AssaultRifle、EWT_Pistol → Pistol。路径由代码写定，查看同名成员变量不足以判断加载来源。

| FWeaponDataTable 字段组 | 用于 |
|---|---|
| AmmoType、WeaponAmmo、MagazineCapacity | 选择备用弹种，设置当前弹量与容量 |
| AutoFireRate、bAutomatic、Damage、HeadShotDamage | 控制连发间隔、自动开火和两档伤害 |
| ItemMesh、AnimBP、MaterialInstance、MaterialIndex、BoneToHide | 换网格与动画类，清旧材质槽并创建动态材质，BeginPlay 按名隐藏骨骼 |
| ClipBoneName、ReloadMontageSection | 左手弹匣变换与换弹分段 |
| ItemName、InventoryIcon、AmmoIcon、五张 Crosshairs 贴图 | 名称、图标与准星素材 |
| PickupSound、EquipSound、FireSound、MuzzleFlash | 拾取、切换、开火的音画资源 |

构造初值是冲锋枪类型、9mm、30/30、自动，表行可覆盖。未解析二进制表行，不能由此推断三把枪的实际参数。BeginPlay 生成 DefaultWeaponClass，EquipWeapon 尝试挂到 RightHandSocket。手枪开火调用 StartSlideTimer，默认 0.2 秒内用 SlideDisplacementCurve 同时计算位移和旋转，系数分别为 4、20。实际骨骼应用需核对武器动画蓝图。

## 换弹何时生效

```mermaid
sequenceDiagram
    participant P as 玩家角色
    participant W as 当前武器
    participant A as 动画或外部调用方
    P->>P: R 或最后一发冷却结束或同类弹药入账
    P->>W: 检查弹种与弹匣
    alt 空闲且有备弹且未满
        P->>P: 暂停瞄准并置 Reloading
        P->>A: 尝试播放 ReloadMontage 指定分段
        opt 外部调用时序待核验
            A->>P: GrabClip 与 ReleaseClip
            A->>P: FinishReloading
            alt 当前未眩晕且武器有效
                P->>W: ReloadAmmo 转入量
                P->>P: 更新 AmmoMap
            else 已眩晕
                P->>P: 提前返回
            end
        end
    else 条件不足
        P->>P: 不启动换弹
    end
```

- 角色的 AmmoMap 按 EAT_9mm、EAT_AR 分组，初始分别为 85、120。每把枪独立保存 Ammo。相同弹种共享备弹。
- GrabClip 读取 ClipBoneName 的世界变换，将 HandSceneComponent 挂到 Hand_l，再写回变换并设 bMovingClip。ReleaseClip 清标志，两者不增减弹量。
- FinishReloading 跳过眩晕，恢复空闲，若右键仍按下则恢复瞄准。转入量等于缺口与备弹的较小者。ReloadAmmo 用 checkf 检查容量。例题使用假设值，容量 30、现有 23、备弹 4，结果为 27 和 0。若备弹为 12，结果为 30 和 5。
- 排查时先看 CombatState、CarryingAmmo 和 ClipIsFull，再检查段名以及 FinishReloading 是否到达。缺动画也可能已经写入 Reloading。上述外部调用顺序是核验清单，源码未展示通知连线。
