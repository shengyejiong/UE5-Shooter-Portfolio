# 04 · 物品状态与六槽背包

[返回首页](../README.md) · [架构](01-Architecture.md) · [复习手册](08-Review.md)

```mermaid
flowchart TD
    A[进入 AreaSphere] --> B[开启准星检测]
    B --> C[显示提示与自定义深度]
    C -->|空闲且按 E 且可拾取| D[StartItemCurve]
    E[弹药球接触玩家] --> D
    D --> F[EquipInterping 并启动计时]
    F --> G[FinishInterping 回调 GetPickupItem]
    G -->|弹药| H[增加对应备弹并销毁拾取物]
    G -->|武器有空位| I[追加到 Inventory 并隐藏]
    G -->|武器满仓| J[替换当前槽并装备新枪]
    J --> K[旧枪抛出]
    K --> L[StopFalling 恢复 Pickup]
    I -->|选择槽位| M[换枪并播放装备动作]
```

## 检测与表现

AreaSphere 的进出更新 OverlappedItemCount。只要计数为正，Tick 就调用 TraceForItems，准星查 Visibility，可拾取物的 CollisionBox 阻挡此通道。角色按目标变化隐藏上一件物品的 Widget、关闭描边，瞄到武器时通过 HighlightIconDelegate 提示空位。无阻挡时需复测旧引用是否及时清空。E 触发后主动清除 TraceHitItem。AAmmo 另用半径初值 50 的 AmmoCollisionSphere，接触玩家后启动插值并禁用该球。

AItem::OnConstruction 读取 `/Game/_Game/DataTable/ItemRarityDataTable` 中 Damaged、Common、Uncommon、Rare、Legendary 行，提取颜色、星数、底图和模板值。SetActiveStars 另按枚举启用 1 至 5 颗星，数组下标 0 留空。动态材质按 PulseCurve 或 InterpPulseCurve 更新 GlowAmount 和两项 Fresnel 参数，最终描边需检查后处理材质。

| EItemState 后缀 | AItem 的主要表现 |
|---|---|
| Pickup | 可见，开启范围球与射线盒，网格不模拟物理 |
| EquipInterping | 可见，隐藏提示，关闭球和盒 |
| PickedUp | 收纳隐藏，关闭碰撞 |
| Equipped | 手持可见，关闭碰撞 |
| Falling | 开重力与物理，网格阻挡 WorldStatic，关闭拾取检测 |

## 插值与入账

1. InitializeInterpLocations 建立 7 个相机子组件。StartItemCurve 统一从 1 至 6 选占用最少的点并递增计数。实际 GetInterpLocation 对武器固定取 0，弹药才使用分配点。ItemType 构造为 EIT_Max，要核对资产赋值。
2. ItemInterp 按 Tick 平滑 X、Y，Z 为起点加高度差绝对值乘曲线值，保留相对镜头偏航，可按曲线缩放。计时默认 0.7 秒。缺少 ItemZCurve 时仍有结束计时，收进背包和看到飞行动画可以分开排查。
3. FinishInterping 减计数，回调角色，取消槽位高亮，恢复缩放并关闭发光和自定义深度。PickupAmmo 只给已存在的弹种加 ItemCount，同弹种且当前空匣则尝试换弹，最后销毁弹药 Actor。

## 切换与替换是两条路径

**切换已有枪。** 默认枪占 0，F 返回该槽，数字键对应 1 至 5。ExchangeInventoryItems 要求不同槽、目标小于数组长度，允许空闲或正在装备。暂停瞄准，挂新枪，旧枪隐藏，置 Equipping，跳到 Equip 段。FinishEquipping 在未眩晕时恢复空闲和按住的瞄准。

**拾取新枪。** 容量为 6，未满时按 Num 追加，不自动换到新枪。满仓时 SwapWeapon 覆写当前槽，保留槽号，旧枪脱离并施加冲量，约 0.7 秒后恢复可拾取。新枪以 bSwapping=true 装备，跳过普通槽位变化广播。GetEmptyInventorySlot 会扫描空指针再考虑追加，满时返回 -1；实际入包只判断 Num。以后若增加删除槽位功能，应同步这两套规则。
