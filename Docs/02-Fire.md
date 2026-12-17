# 02 · 从按键到命中

[返回首页](../README.md) · [架构](01-Architecture.md) · [复习手册](08-Review.md)

## 一发子弹经过哪些判断

```mermaid
flowchart TD
    A[FireButtonPressed 记录按住] --> B{有枪且空闲且有弹?}
    B -->|否| C[本次返回]
    B -->|是| D[播放声音并调用 SendBullet]
    D --> E{存在 BarrelSocket?}
    E -->|是| F[枪口特效与屏幕中心射线]
    F --> G[从枪口向目标延长检测]
    G --> H{存在阻挡?}
    H -->|是| I[处理命中与光束]
    H -->|否| J[返回 FireWeapon]
    E -->|否| J
    I --> J
    J --> K[开火蒙太奇 扣弹 启动计时]
    K --> L{AutoFireReset 时眩晕?}
    L -->|是| M[保留眩晕]
    L -->|否| N{恢复空闲后还有弹?}
    N -->|无| O[尝试换弹]
    N -->|有且仍按住自动枪| B
    N -->|其他| P[等待下次输入]
```

**视差处理。** TraceUnderCrosshairs 用玩家 0 将屏幕中心反投影到世界，沿方向查 50,000 单位。命中取 Location，未阻挡取远端。GetBeamEndLocation 再从枪口 M 指向该点 T，终点为 `M + 1.25 × (T − M)`。两次都用 ECC_Visibility。第二次结果决定实际命中，延长部分让目标表面更容易被检测到。若反投影本身失败，输出点没有在该路径赋值，需单独防护。

**命中与表现。** 第二次无阻挡会写回目标位置并返回 false，当前 SendBullet 在 true 分支才处理光束 Target。默认 ImpactParticles 的 else 对应 GetActor() 为空，普通有 Actor 的墙面未必触发默认粒子。缺枪口时仍会回到外层播放开火动作、扣弹和计时，可据此排查“有声音、少一发、无命中”。

**射速。** StartFireTimer 置 ECS_FireTimerInprogress，按当前枪 AutoFireRate 秒等待。松开左键清除按住标志。最后一发计时结束才尝试自动换弹，空弹匣直接按左键没有同样的入口。手枪另起滑套计时。bShouldFire 未参与这个判断。

## 瞄准与准星

右键记录 bAimingButtonPressed，换弹、装备和眩晕时延迟进入 Aim。瞄准把移速设为 300，鼠标系数从 1 降到 0.6，Tick 以速度 20 插值到 35°，松开回到 BeginPlay 缓存的 FOV。数值均取 C++ 初值。

CalculateCrosshairSpread 输出 `0.5 + 水平移动 + 腾空 − 瞄准 + 射击`。速度 0 至 600 映射到 0 至 1，空中项趋向 2.25，瞄准项趋向 0.6。开火链未见调用 StartCrosshairBulletFire，射击项后还有无条件归零插值。射线方向没有使用这个倍率，不能宣称实现了随机散布。

**验证方法。** 让相机从掩体上方看到目标，枪口贴墙，分别观察 CrosshairHitResult 和 OutHitResult 的 Actor。退后再射，比较两个结果。随后仅余一发时松开左键，观察 AutoFireReset 是否进入 ReloadWeapon。
