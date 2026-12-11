---
title: Cinemachine Inspector 属性中英对照
date: 2026-11-29 20:00:00
categories:
  - Unity
tags:
  - Unity
  - Camera
  - Cinemachine
---

> 本篇是ai生成的UnityCineMachine向Inspector提供的面板属性名称速览表

<!-- more -->

截图和字段都来自 Unity **6000.6.0f1** 加 Cinemachine **6.6.0** 的真实 Inspector 面板（银河城工程同版本）。表格三列：**英文原名、中文名、设置效果**。旧版组件（Transposer、Framing Transposer、POV 这些）在 6.x 已经弃用，面板会直接提示换用新组件，这里不展开。

## 1. 先对应银河城项目

银河城工程里的相机就三件事：主相机挂 **Cinemachine Brain** 负责输出；Follow Player 挂 **Cinemachine Camera** 加 **Position Composer** 负责跟随和构图；**Confiner 2D** 引用 Camera Bound 把镜头关在房间内。先看这三个。

### 1.1 Cinemachine Brain：主相机上的调度器

官方文档：[Cinemachine Brain](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineBrain.html)

Brain 挂在真正的 Unity Camera 上，决定场景里哪台虚拟相机接管画面、以及怎么切换。

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Show Debug Text` | 显示调试文字 | 在 Game 视图左上角显示当前生效的机位和混合状态，调切镜时开着很省事。 |
| `Show Camera Frustum` | 显示相机视锥 | 在 Scene 视图画出输出相机的可见范围。 |
| `Ignore Time Scale` | 忽略时间缩放 | 游戏慢放（timeScale 调小）时，相机输入和阻尼仍按真实时间计算，相机手感不跟着变慢。 |
| `World Up Override` | 覆盖世界上方向 | 指定一个对象，拿它的局部 Y 轴当相机的“上”。留空就用世界 Y 轴；做重力会变的场景时用。 |
| `Channel Mask` | 通道遮罩 | 只接收输出通道与遮罩相交的虚拟相机。多台主相机各管各的机位时靠它分开。 |
| `Update Method` | 更新方式 | 何时计算虚拟相机。`Fixed Update` 跟物理步走，`Late Update` 在帧末算，`Smart Update` 按目标的更新时机自动选，`Manual Update` 等脚本调用。 |
| `Blend Update Method` | 混合更新方式 | 何时解析切镜混合并写进 Unity Camera，一般用 `Late Update`，只有 Update Method 也是 Fixed 时才考虑 `Fixed Update`。 |
| `Lens Mode Override` | 覆盖镜头模式 | 开启后允许虚拟相机把输出相机切成透视、正交或物理模式。不开的话机位改镜头模式不生效。 |
| `Default Mode` | 默认模式 | 开了模式覆盖后，机位自己没指定覆盖模式时用的默认镜头模式。 |
| `Default Blend` | 默认混合 | 两个机位之间没写专门转场时用的混合规则，这里改的是全局兜底。 |
| `Custom Blends` | 自定义混合列表 | 引用一份 Blender Settings 资源，按“从哪台切到哪台”单独配转场，见 3.8。 |

{% img /img/cineMachine/inspector-6-6/CinemachineBrain.png "Cinemachine Brain Inspector" %}

### 1.2 Cinemachine Camera：虚拟相机本体

官方文档：[Cinemachine Camera](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineCamera.html)

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Priority` | 优先级 | 数值越高越容易被 Brain 选中。几台机位同时激活时就是它在排队。 |
| `Output Channel` | 输出通道 | 这台机位走哪个通道被 Brain 接收，要和 Brain 的通道遮罩对得上。 |
| `Standby Update` | 待机更新 | 机位没生效时的计算频率。`Never` 完全暂停，`Always` 照常更新，`Round Robin` 在待机机位间轮流更新。想要切过来瞬间就绪就选 Always。 |
| `Blend Hint` | 混合提示 | 混合时位置怎么走：沿围绕目标的球面或圆柱面过渡、按屏幕空间对齐目标朝向，或干脆继承上一机位的位置。 |
| `Tracking Target` | 跟踪目标 | 位置控制跟随的 Transform，同时默认当注视目标。银河城里就是 Player。 |
| `Custom Look At Target` / `Look At Target` | 自定义注视目标／注视目标 | 打开后可以单独指定旋转控制要看谁，不和跟随目标绑死。 |
| `Position Control` | 位置控制 | 选跟随、轨道或构图方式，参数在所选组件自己的面板里，见第 2 节。 |
| `Rotation Control` | 旋转控制 | 选构图、固定注视、输入转动或随目标旋转。 |
| `Noise` | 噪声 | 给这台机位挂持续晃动的组件，见 3.3。 |
| `Add Extension` | 添加扩展 | 追加边界、避障、震动监听等扩展，见第 3 节。 |
| `Game View Guides` | 游戏视图辅助线 | 在 Game 视图显示构图参考区域，调死区时开着。 |
| `Save During Play` | 保存播放期间的修改 | 退出 Play Mode 时把运行时调的参数存回场景，不用退出后凭记忆重调。 |

{% img /img/cineMachine/inspector-6-6/CinemachineCamera.png "Cinemachine Camera Inspector" %}

Lens（镜头）区在面板里展开成一整块，单独列：

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Mode Override` | 覆盖相机模式 | 配合 Brain 的模式覆盖，把这台机位指定为 `Orthographic`、`Perspective`、`Physical` 或不覆盖。2D 机位固定 Orthographic 就靠它。 |
| `Field Of View` | 视野角 | 透视镜头能看到多大角度。值越大看得越广、目标越小。 |
| `Orthographic Size` | 正交大小 | 正交画面在世界空间的垂直半高。银河城缩放镜头就是改它：变大等于拉远，变小等于推近。 |
| `Near Clip Plane` / `Far Clip Plane` | 近／远裁剪面 | 比近值更近、比远值更远的物体直接被裁掉。 |
| `Dutch` | 镜头倾角 | 沿镜头朝向把画面转个角度，0 是端正。 |
| `Presets` | 镜头预设 | 从预设资源一键套用保存好的镜头参数。 |
| `Focal Length` | 焦距 | 物理模式按毫米设焦距。传感器不变时，焦距越长视野越窄。 |
| `Gate Fit` | 画幅适配 | 传感器画幅和最终输出宽高比不一致时怎么裁切。 |
| `Sensor Size` | 传感器尺寸 | 物理传感器的宽高，参与物理视野计算。 |
| `Lens Shift` | 镜头偏移 | 水平竖直挪画面中心，相机位置和朝向都不动。 |
| `Focus Distance` | 对焦距离 | 景深对焦在哪，实际效果由渲染管线处理，Cinemachine 只负责写值。 |
| `Iso` / `Shutter Speed` / `Aperture` | 感光度／快门速度／光圈 | 提供给管线的物理曝光参数，光圈还影响景深。 |
| `Blade Count` / `Curvature` / `Barrel Clipping` / `Anamorphism` | 光圈叶片数／曲率／镜筒裁切／变形系数 | 都是散景形状的微调：多边形边数、变圆范围、边缘遮挡、横竖拉伸。 |

### 1.3 Position Composer：跟随 + 屏幕构图

官方文档：[Cinemachine Position Composer](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachinePositionComposer.html)

位置控制选它，相机会一边保持到目标的距离，一边把目标维持在画面指定区域。银河城 Follow Player 用的就是它。

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Camera Distance` | 相机距离 | 沿镜头前向保持到跟踪点的距离，直接决定站多远看。 |
| `Dead Zone Depth` | 死区深度 | 目标沿镜头方向在这段距离带内前后移动时，相机不跟着推进拉出。 |
| `Target Offset` | 目标偏移 | 把构图点从目标原点挪开，用目标局部坐标。角色重心不在原点时靠它修正。 |
| `Damping` | 阻尼 | 按相机坐标轴平滑位置修正，值越大追得越慢、越“糯”。 |
| `Center On Activate` | 激活时居中 | 机位刚激活时把目标摆到构图设定的屏幕位置，哪怕目标本来就在死区内。 |

`Composition`（画面构图）是它的核心，展开后：

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Screen Position` | 屏幕位置 | 目标应该待在画面的哪里，零点是画面中央。想让角色偏下留出头顶空间就调它。 |
| `Dead Zone` / `Size` | 死区／大小 | 开启后目标在中心区域内随便动，相机不修正。宽高按屏幕比例。 |
| `Hard Limits` / `Size` / `Offset` | 构图硬限制／大小／偏移 | 目标最多能被挤出画面多远。越出这条外框相机立刻硬拉回来，比死区外、软区内的修正快得多。 |
| `Lookahead` / `Time` | 预判／时间 | 按目标当前速度提前预测它的位置，相机提前跟。值大跟得“有预感”，但也容易放大抖动。 |
| `Lookahead` / `Smoothing` | 预判平滑 | 平滑对目标运动的估计，减少预测点抖动。 |
| `Lookahead` / `Ignore Y` | 预判忽略 Y 轴 | 预测不算上下移动。跳跃时不希望镜头跟着蹦就勾上，2D 常用。 |

{% img /img/cineMachine/inspector-6-6/CinemachinePositionComposer.png "Cinemachine Position Composer Inspector" %}

死区、硬限制、预判这套子设置在 Rotation Composer 里是同一套，下面不重复。

### 1.4 Confiner 2D：把镜头关在房间里

官方文档：[Cinemachine Confiner 2D](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineConfiner2D.html)

挂在虚拟相机上（Add Extension 里加），引用 Camera Bound 的碰撞体，让镜头永远不出房间。

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Bounding Shape 2D` | 二维取景边界 | 指定一个 Collider 2D 当允许区域，支持 Polygon Collider 2D、Box Collider 2D 或 Composite Collider 2D（复合体几何类型须设为多边形）。银河城里就是 Camera Bound。 |
| `Damping` | 阻尼 | 相机沿边界拐弯或被顶回来时的平滑程度，值大镜头贴边更柔和。 |
| `Slowing Distance` | 减速距离 | 离边界还有多远就开始放慢相机，避免撞墙式急停。 |
| `Oversize Window` | 超大取景窗口 | 画面比局部窄区域还宽时，为这些区域预先计算一条可放相机的骨架，让相机在窄缝里也有合法位置。 |
| `Max Window Size` | 最大取景大小 | 只为不超过这个尺寸的窗口算缓存，省内存和计算。正交相机直接填 Orthographic Size；填 0 就是给所有可能的窗口尺寸都算。 |
| `Padding` | 边缘留距 | 超大窗口骨架计算时，给算出来的近零面积多边形补一点面积，防止骨架碎成一串离散点。只影响超尺寸视窗的骨架计算，不是给画面加黑边。 |

{% img /img/cineMachine/inspector-6-6/CinemachineConfiner2D.png "Cinemachine Confiner 2D Inspector" %}

这张截图是默认示例对象，还没绑定边界碰撞体，所以 `Bounding Shape 2D` 是空的 `None (Collider 2D)`。

## 2. 跟随和构图

这一节挑实际会调的：`Follow`、`Rotation Composer`、`Orbital Follow`、`Pan Tilt`、`Third Person Follow`、`Input Axis Controller`、`Target Group`、`Group Framing`。绑定模式和阻尼这类共通字段集中在 Follow 里讲，后面只引用。

### 2.1 Follow：位置跟随

位置控制里最朴素的一个：相机保持在目标附近一个固定偏移上。`Orbital Follow` 用的也是这同一套跟踪设置。

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Follow Offset` | 跟随偏移 | 相机相对跟踪目标保持的三轴偏移，具体方向由绑定模式决定。 |
| `Binding Mode` | 绑定模式 | 偏移和阻尼在哪套坐标轴上算。`World Space` 用世界轴；`Lock To Target` 完全跟着目标转；带 `With World Up` 的保留水平朝向；`No Roll` 去掉目标横滚的影响；`On Assign` 用分配目标那一刻的朝向；`Lazy Follow` 尽量少动。 |
| `Position Damping` | 位置阻尼 | 分轴设置位置跟随的滞后，值越大追得越慢。 |
| `Angular Damping Mode` | 角度阻尼模式 | `Euler` 可以给三个转动轴各设一个阻尼，`Quaternion` 只对整体旋转设一个阻尼。 |
| `Rotation Damping` / `Quaternion Damping` | 旋转阻尼／四元数阻尼 | 分别对应上面两种模式下，相机追随目标转身的平滑程度。 |

{% img /img/cineMachine/inspector-6-6/CinemachineFollow.png "Cinemachine Follow Inspector" %}

### 2.2 Rotation Composer：旋转构图

Rotation Control 选它，相机不挪位置，只转头把目标拉回画面指定区域。

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Target Offset` | 目标偏移 | 以目标局部坐标挪动注视点。 |
| `Damping` | 阻尼 | 分别平滑水平和竖直方向的转头修正。 |
| `Composition` / `Lookahead` | 画面构图／预判 | 屏幕位置、死区、硬限制、预判这套和 1.3 的 Position Composer 完全一样，区别只是它靠转头而不是挪位置实现。 |
| `Center On Activate` | 激活时居中 | 机位激活时直接对准构图设定好的屏幕位置。 |

{% img /img/cineMachine/inspector-6-6/CinemachineRotationComposer.png "Cinemachine Rotation Composer Inspector" %}

### 2.3 Orbital Follow：环绕跟随

FreeLook 相机的新形态：相机绕着目标转。绑定模式和位置、角度阻尼就是 2.1 那套跟踪设置，不重复。

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Target Offset` | 目标偏移 | 挪动环绕中心，比如从脚底挪到胸口。 |
| `Orbit Style` | 环绕方式 | `Sphere` 是一个球面轨道；`Three Ring` 让机位在上、中、下三条环之间连续移动，就是经典 FreeLook 的手感。 |
| `Radius` | 半径 | 球形轨道的基准距离，径向轴还能在上面乘缩放。 |
| `Top` / `Center` / `Bottom` | 上环／中环／下环 | 三环模式下分别设每条环的高度和半径，做成俯视拉远、平视居中、仰视贴近都行。 |
| `Spline Curvature` | 样条曲率 | 调三条环之间的过渡弯度，影响俯仰时路线的弧线。 |
| `Recentering Target` | 回中目标 | 回正时参照谁的前方：轴中心、跟踪目标前方或注视目标前方。 |
| `Horizontal Axis` / `Vertical Axis` / `Radial Axis` | 水平轴／垂直轴／径向轴 | 分别控制绕转、俯仰，以及到目标的距离倍率。子项见下面的输入轴与回正。 |

轴的公用子设置（`Pan Tilt` 的两根轴也是这一套）：

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Value` | 数值 | 当前轴值，可以直接看也可以直接改。 |
| `Range` / `Center` | 范围／中心 | 轴的最小最大值，以及默认回正位置。 |
| `Wrap` | 循环取值 | 到头后从另一端继续，水平轴想转满一圈就勾它。 |
| `Recentering` / `Enabled` | 回中／启用 | 松手后自动把轴值拉回参考位置。 |
| `Wait` | 等待 | 停止输入多久后才开始回正。 |
| `Time` | 时间 | 开始回正后用多久回到参考值。 |

{% img /img/cineMachine/inspector-6-6/CinemachineOrbitalFollow.png "Cinemachine Orbital Follow Inspector 上半部分" %}
{% img /img/cineMachine/inspector-6-6/CinemachineOrbitalFollow-2.png "Cinemachine Orbital Follow Inspector 下半部分" %}

### 2.4 Pan Tilt：水平俯仰转动

Rotation Control 选它，就是老 POV 的替代品：左右是 Pan，上下是 Tilt。

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Reference Frame` | 参考坐标系 | 转动基准取谁：相机父对象、跟踪目标、注视目标或世界轴。 |
| `Pan Axis` / `Tilt Axis` | 水平转轴／俯仰轴 | 分别控制左右和上下角度，子项就是上面那张输入轴与回正表。 |
| `Recenter Target` | 回中目标 | 回正对齐谁的前方：轴中心、跟踪目标或注视目标。 |

{% img /img/cineMachine/inspector-6-6/CinemachinePanTilt.png "Cinemachine Pan Tilt Inspector" %}

### 2.5 Third Person Follow：第三人称越肩

TPS 标配：一根从肩膀到手部的虚拟支臂，相机吊在手部枢轴后面。

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Damping` | 阻尼 | 三轴平滑相机相对目标的移动，值大镜头飘、值小跟得硬。 |
| `Shoulder Offset` | 肩部偏移 | 从目标原点挪到肩部枢轴的局部偏移，决定越肩偏向哪边。 |
| `Vertical Arm Length` | 竖直支臂长度 | 肩部到手部枢轴的竖直距离，抬高出手位置能让镜头略俯视。 |
| `Camera Side` | 相机所在侧 | 0 是左侧越肩，1 是右侧，中间值在两肩之间过渡。 |
| `Camera Distance` | 相机距离 | 相机沿后方离手部枢轴多远。 |
| `Avoid Obstacles` / `Enabled` | 避开障碍物／启用 | 打开后镜头被墙挡住时会往目标方向收。 |
| `Collision Filter` | 碰撞筛选 | 哪些物理层算“会挡镜头的墙”。 |
| `Ignore Tag` | 忽略标签 | 碰撞检测跳过带这个标签的物体，比如目标自己。 |
| `Camera Radius` | 相机半径 | 检测时给相机留的一圈安全空间，防止镜头贴到墙里。 |
| `Damping Into Collision` | 接近障碍时的阻尼 | 被挡住往里收的速度，别太快免得抽搐。 |
| `Damping From Collision` | 离开障碍时的阻尼 | 障碍消失后回到原距离的速度。 |

{% img /img/cineMachine/inspector-6-6/CinemachineThirdPersonFollow.png "Cinemachine Third Person Follow Inspector" %}

### 2.6 Input Axis Controller：把玩家输入接到相机轴

Orbital Follow 和 Pan Tilt 的轴值谁来写？默认就是它：读 Input System 或旧 Input Manager，往轴上灌值。

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Player Index` | 玩家编号 | 本地多玩家时决定读哪个玩家的输入。 |
| `Auto Enable Inputs` | 自动启用输入 | 自动启用引用到的 Input Action，不用手动挨个开。 |
| `Scan Recursively` | 递归扫描 | 连子对象上的 Cinemachine 组件一起找轴，一般开着。 |
| `Suppress Input While Blending` | 镜头混合时暂停输入 | 切镜混合进行中暂停写轴，防止半截混合时镜头被输入拽跑。 |
| `Ignore Time Scale` | 忽略时间缩放 | 按未缩放的时间处理输入和平滑。 |
| `Driven Axes` | 受控轴 | 逐轴决定是否由这个控制器写入，每行绑定一个输入。 |
| `Input Action` / `Gain` | 输入动作／倍率 | 指定 Input System 动作和读值倍率，负值反转方向。 |
| `Legacy Input` / `Legacy Gain` | 旧版输入轴／倍率 | 用旧 Input Manager 时填轴名和倍率。 |
| `Input Value` | 输入值 | 当前读到的轴值，也能反过来当输入来源由脚本写。 |
| `Accel Time` / `Decel Time` | 加速／减速时间 | 输入从零起响应、松手后回落的速度。 |
| `Cancel Delta Time` | 抵消帧时长 | 鼠标位移这类已带本帧增量的输入勾上，避免再被 deltaTime 缩一次。 |

{% img /img/cineMachine/inspector-6-6/CinemachineInputAxisController.png "Cinemachine Input Axis Controller Inspector" %}

截图是默认示例对象，还没挂可驱动的轴，所以 `Driven Axes` 列表是空的；实际使用时列表里会出现上面这些逐轴设置。

### 2.7 Target Group：目标组

把多个目标打包成一个“目标”，给 Group Framing 之类一起构图用。

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Position Mode` | 位置模式 | 组位置取包围盒中心，还是按权重求成员平均。 |
| `Rotation Mode` | 旋转模式 | 组朝向用对象自己的，还是成员朝向加权平均。 |
| `Update Method` | 更新方式 | 组在 Update、Fixed Update 还是 Late Update 刷新。 |
| `Targets` / `Object` / `Weight` / `Radius` | 目标列表／对象／权重／半径 | 每个成员是谁、说话有多大分量，以及构图时要在它周围保留多大空间。Boss 战把 Boss 权重调低、玩家调高，画面就偏着玩家。 |

{% img /img/cineMachine/inspector-6-6/CinemachineTargetGroup.png "Cinemachine Target Group Inspector" %}

### 2.8 Group Framing：框住整个目标组

挂在虚拟相机上的扩展，跟踪目标是 Target Group 时用它把全组塞进画面。

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Framing Mode` | 取景模式 | 按横向、纵向还是两者一起算“包住全组需要多大画面”。 |
| `Framing Size` | 取景大小 | 组的包围范围应该占画面的比例，越小等于拉得越远。 |
| `Center Offset` | 中心偏移 | 把算出来的组中心在画面里挪个相对位置。 |
| `Damping` | 阻尼 | 为包住全组做拉近拉远时的平滑。 |
| `Size Adjustment` | 尺寸调整 | 透视镜头下选择靠变焦、靠移动镜头，还是先移再变焦。 |
| `Lateral Adjustment` | 横向调整 | 组偏到一边时，靠移相机还是靠转头修正。 |
| `Fov Range` | 视野角范围 | 为组变焦时视野角被夹在这个区间里，防止怼脸或拉成蚂蚁。 |
| `Dolly Range` | 沿轨移动范围 | 允许沿相机前后方向做多远的构图修正。 |
| `Ortho Size Range` | 正交大小范围 | 正交镜头版本的距离限制，正交尺寸被夹在这个区间。 |

顺带一提老的 Follow Zoom 扩展：6.6 里它的最小、最大视野角合并成了一个 `Fov Range` 字段，文档里可能还写 Min FOV / Max FOV，面板为准。

{% img /img/cineMachine/inspector-6-6/CinemachineGroupFraming.png "Cinemachine Group Framing Inspector" %}

## 3. 扩展与切镜

按需选读：避障的两个（Deoccluder、Decollider）、晃动（Basic Multi Channel Perlin）、震动（Impulse Source / Listener）、轨道（Spline Dolly / Cart）、自动择机（Clear Shot）、混权重（Mixing Camera），最后是 Blend 转场本身。

### 3.1 Deoccluder：遮挡时收镜头

目标被墙挡住时，把镜头沿视线往目标方向收，绕开遮挡。它同时内置一套镜头质量评估，是 Clear Shot 打分的来源之一。

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Collide Against` | 碰撞检测层 | 哪些物理层参与“挡视线”判定。 |
| `Transparent Layers` | 透明层 | 这些层虽然参与检测，但允许视线穿过，比如半透明窗帘。 |
| `Ignore Tag` | 忽略标签 | 直接跳过带此标签的物体。 |
| `Minimum Distance From Target` | 距目标的最小距离 | 靠目标太近的碰撞体不算障碍，免得目标自己挡自己。 |
| `Avoid Obstacles` / `Enabled` | 避开障碍物／启用 | 总开关，关掉就只剩打分功能。 |
| `Distance Limit` | 距离限制 | 朝目标探测多远，0 就按镜头到目标的实际距离算。 |
| `Minimum Occlusion Time` | 最短遮挡时间 | 遮挡持续够久才开始避让，路人走过不触发。 |
| `Camera Radius` | 相机半径 | 给相机留的离障碍的安全外沿。 |
| `Use Follow Target` / `Y Offset` | 使用跟随目标／Y 偏移 | 用跟踪目标（可竖直挪一点）当避障参考点。 |
| `Strategy` | 处理策略 | 被挡时怎么收：`Pull Camera Forward` 沿视线前收，`Preserve Camera Height` 尽量保高度，`Preserve Camera Distance` 尽量保距离。 |
| `Maximum Effort` | 最大避障次数 | 一次修正最多分析几个障碍，防卡顿。 |
| `Smoothing Time` | 平滑时间 | 这段时间里保持收得最靠前的位置，抑制障碍换来换去时镜头抽动。 |
| `Damping` / `Damping When Occluded` | 阻尼／遮挡时阻尼 | 无遮挡后回位的速度，和出现遮挡时往避障位置挪的速度。 |
| `Shot Quality Evaluation` | 镜头评分设置 | 按距离和视线给当前机位打分，供 Clear Shot 选机位。 |
| `Optimal Distance` | 最佳距离 | 镜头离目标这个远时距离分最高。 |
| `Near Limit` / `Far Limit` | 近端／远端限制 | 距离优待从近端和远端淡出的范围。 |
| `Max Quality Boost` | 最大评分加成 | 距离分最多能给总分加多少。 |

{% img /img/cineMachine/inspector-6-6/CinemachineDeoccluder.png "Cinemachine Deoccluder Inspector" %}

### 3.2 Decollider：防止镜头穿墙

和 Deoccluder 方向相反：它管的是相机自己别进墙里，被顶出来之后平滑回位。

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Camera Radius` | 相机半径 | 以相机为中心考虑一圈半径，减少镜头怼进障碍物。 |
| `Decollision` / `Enabled` | 脱离碰撞／启用 | 一般障碍脱碰的开关。 |
| `Obstacle Layers` | 障碍物层 | 哪些层算障碍。 |
| `Use Follow Target` / `Y Offset` | 使用跟随目标／Y 偏移 | 以跟踪目标（可上下挪）作为脱碰参考点。 |
| `Damping` | 阻尼 | 脱碰后往回平滑的速度。 |
| `Smoothing Time` | 平滑时间 | 这段时间内保留较强的修正，连续遇到不同障碍时不跳。 |
| `Terrain Resolution` / `Enabled` | 地形检测精度／启用 | 专门处理镜头钻进地形的修正，开关在此。 |
| `Terrain Layers` | 地形层 | 向下探测时哪些层算地面。 |
| `Maximum Raycast` | 最大射线检测距离 | 向下找地面的最大范围。 |

{% img /img/cineMachine/inspector-6-6/CinemachineDecollider.png "Cinemachine Decollider Inspector" %}

### 3.3 Basic Multi Channel Perlin：镜头持续晃动

挂在虚拟相机 Noise 槽上的默认组件，用一份 Noise Settings 资源让镜头呼吸。

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Noise Profile` | 噪声配置 | 引一份多通道噪声资源，手抖的“剧本”。 |
| `Amplitude Gain` | 振幅倍率 | 抖多大幅度，0 就是不抖。 |
| `Frequency Gain` | 频率倍率 | 抖多快，1 是原速。 |
| `Pivot Offset` | 枢轴偏移 | 晃动的旋转支点设在相机局部坐标哪里，支点偏离会让晃动带上位置位移。 |

Noise Settings 资源自己可调每个轴每层噪声的 `Frequency`（频率）、`Amplitude`（振幅）和 `Constant`（固定波形：开是规律周期，关是柏林噪声），直到调出想要的手感。

{% img /img/cineMachine/inspector-6-6/CinemachineBasicMultiChannelPerlin.png "Cinemachine Basic Multi Channel Perlin Inspector" %}

### 3.4 Impulse Source / Listener：一次性的震动

Source 广播一次震动，Listener 收到后叠加到镜头上。爆炸、落地震屏就走这套。

Source 侧（`Impulse Definition`）：

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Impulse Channel` | 脉冲通道 | 这次震动允许哪些监听器收到，配合 Listener 的通道遮罩用。 |
| `Impulse Type` | 脉冲类型 | `Uniform` 处处同强度；`Dissipating` 随距离衰减；`Propagating` 还按速度往外扩散，近的先震；`Legacy` 用旧信号和包络那套。 |
| `Impulse Shape` / `Custom Impulse Shape` | 脉冲波形／自定义波形 | 选内置震动曲线，或自己画一条随时间变化的。 |
| `Impulse Duration` | 脉冲时长 | 这一下震多久。 |
| `Dissipation Distance` / `Dissipation Rate` | 衰减距离／衰减速率 | 传多远算到头，以及在范围内怎么衰减。传播型才有。 |
| `Propagation Speed` | 传播速度 | 传播型脉冲传到不同距离的时间由它决定。 |
| `Default Velocity` | 默认速度 | 脚本触发没给力度时，用这个方向和强度。 |
| `Test With Force` | 按力度测试 | 按给定倍数当场放一发预览。 |

选了 `Legacy` 会多出旧信号那组：`Raw Signal`（选信号源）、`Amplitude Gain` / `Frequency Gain`（缩放幅度和播放速率）、`Repeat Mode` / `Randomize`（长脉冲怎么重复、是否随机相位）、`Attack / Sustain / Decay Time` 和两条 Shape（起振、保持、衰减三段包络）、`Scale With Impact` / `Hold Forever`、`Impact Radius` / `Dissipation Distance`、`Direction Mode` / `Dissipation Mode`。按模式显示，日常用新脉冲类型基本碰不到。

Listener 侧：

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Apply After` | 在此阶段之后生效 | 震动叠加在位置、朝向、噪声还是最终结果之后。 |
| `Channel Mask` | 通道掩码 | 只响应选定通道发出的脉冲。 |
| `Gain` | 增益 | 放大或缩小收到的震动，0 等于这个监听器失聪。 |
| `Use 2D Distance` | 使用二维距离 | 距离按 XY 算、忽略 Z，2D 项目用。 |
| `Use Camera Space` | 使用相机坐标 | 按相机本地轴解释震动方向。 |
| `Signal Combination Mode` | 信号组合方式 | 同时收到多个脉冲怎么合并。 |
| `Reaction Settings` | 响应设置 | 在主脉冲之上叠一层随时间减弱的二次震动：`Secondary Noise` 选二次波形，`Amplitude Gain` / `Frequency Gain` / `Duration` 调它的强度、快慢和时长。 |

{% img /img/cineMachine/inspector-6-6/CinemachineImpulseSource.png "Cinemachine Impulse Source Inspector" %}
{% img /img/cineMachine/inspector-6-6/CinemachineImpulseListener.png "Cinemachine Impulse Listener Inspector" %}

另有 External Impulse Listener 直接震任意 Transform（不一定是相机），字段几乎同上，但坐标选项叫 `Use Local Space`（使用局部坐标），指宿主对象的局部轴而不是相机空间，别和 `Use Camera Space` 记混。

### 3.5 Spline Dolly / Spline Cart：轨道镜头

官方文档：[Cinemachine 镜头混合](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineBlending.html) 见 3.8，组件目录见[官方参考](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/Reference.html)。

Spline Dolly 是位置控制的一种：相机贴着一条 Spline 跑。

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Spline` | 样条 | 指定相机沿哪条 Spline 走。 |
| `Position` / `Units` | 位置／位置单位 | 相机在曲线的哪里，可以用距离、归一化进度或控制点索引表示。 |
| `Spline Offset` | 样条偏移 | 在轨道局部的侧向、上方、切线方向再加一段偏移。 |
| `Camera Rotation` | 相机旋转 | 朝向取谁：样条切线、样条上方向、跟踪目标或默认。 |
| `Automatic Dolly` / `Method` | 自动沿轨移动／方式 | 轨道位置自动推进的算法：固定速度前进，或找离跟踪目标最近的轨道点。 |
| `Speed` | 速度 | 固定速度策略下每秒沿轨道推进多少。 |
| `Search Resolution` / `Search Iterations` | 搜索分辨率／搜索迭代 | 最近点策略下取样的细度和继续细化的次数，越大越准越慢。 |
| `Position Offset` | 位置偏移 | 在自动找到的轨道位置上再前后挪一段。 |
| `Damping` / `Position` / `Angular` | 阻尼／位置／角度 | 分别平滑轨道位置变化，以及样条带来的朝向变化。 |

{% img /img/cineMachine/inspector-6-6/CinemachineSplineDolly.png "Cinemachine Spline Dolly Inspector" %}

Spline Cart 是独立物体：一辆沿 Spline 跑的小车，把别的相机挂在它身上带走。

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Spline` | 样条 | 小车沿哪条 Spline 走。 |
| `Update Method` | 更新方式 | 在 Update、Fixed Update 还是 Late Update 设定小车位置。 |
| `Position` / `Units` | 位置／位置单位 | 小车放在曲线的哪里，同样支持距离、进度或控制点索引。 |
| `Automatic Dolly` / `Method` / `Speed` | 自动沿轨移动／方式／速度 | 自动算轨道位置的策略，固定速度时每秒推进多少。 |

{% img /img/cineMachine/inspector-6-6/CinemachineSplineCart.png "Cinemachine Spline Cart Inspector" %}

### 3.6 Clear Shot：自动挑没被挡的机位

容器型组件，管一群子机位，谁的视野好切谁。它需要一个镜头质量评估器（Deoccluder 或 Shot Quality Evaluator）来打分，可以挂在 Clear Shot 自己或每个子机位上。

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Default Target` | 默认目标 | 没单独设目标的子机位统一用这个。 |
| `Show Debug Text` | 显示调试文字 | Game 视图显示当前选中的子机位。 |
| `Activate After` | 延后激活 | 候选机位保持更优达到这个时长才真切过去，防止镜头来回打摆。 |
| `Min Duration` | 最短持续时间 | 子机位接管后至少待多久才允许被切走。 |
| `Randomize Choice` | 随机选择 | 质量和优先级打平时随机挑一个，画面更有变化。 |
| `Default Blend` / `Custom Blends` | 默认混合／自定义混合 | 子机位之间切换的通用转场和指定机位对的转场。 |
| `Child Cameras` | 子镜头列表 | 显示参与的直接子机位和各自优先级。 |

管理器外壳上的 `Priority`、`Output Channel`、`Standby Update` 和单台 Cinemachine Camera 含义相同，由 Brain 按通道筛选、按优先级整组接管。

{% img /img/cineMachine/inspector-6-6/CinemachineClearShot.png "Cinemachine Clear Shot Inspector" %}

### 3.7 Mixing Camera：按权重混合多个机位

也是容器：不给子机位排队，而是把最多八台子机位的状态按权重搅在一起——位置、旋转、镜头参数都在权重间插值，混出来的是一台“中间机位”。

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `Child Camera Weights` / `Weight 0` … `Weight 7` | 子镜头权重 | 每台子机位的相对贡献，0 的那台不参与。按玩家状态在脚本里改权重，就能做“受伤时视角慢慢倾斜”这类效果。 |
| `Mix Result` | 混合结果 | 各子机位在当前结果里占多少比例，只读。 |
| `Default Target` / `Show Debug Text` | 默认目标／显示调试文字 | 子机位的备用目标，以及 Game 视图的实时混合信息。 |

{% img /img/cineMachine/inspector-6-6/CinemachineMixingCamera.png "Cinemachine Mixing Camera Inspector" %}

### 3.8 Blend：默认混合与自定义混合

官方文档：[Cinemachine 镜头混合](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/CinemachineBlending.html)

Brain 的 `Default Blend` 是全局兜底；想给特定两台机位单独配，就建一份 Cinemachine Blender Settings 资源挂到 `Custom Blends` 上：

| 英文原名 | 中文名 | 设置效果 |
| --- | --- | --- |
| `From` / `To` | 起始镜头／目标镜头 | 从哪台切到哪台时应用本行规则。`ANY CAMERA` 匹配任意机位，方向由两列顺序决定。 |
| `Blend` / `Style` | 混合／曲线样式 | `Cut` 直接切；`Linear` 匀速；`Ease In Out` 两端柔；`Ease In` 入镜柔；`Ease Out` 离镜柔；`Hard In`、`Hard Out` 反着硬；`Custom` 自己画。 |
| `Time` | 时长 | 混合持续多少秒，Cut 不需要。 |
| `Custom Curve` | 自定义曲线 | 选了 Custom 后，混合进度随时间怎么走的曲线。 |

{% img /img/cineMachine/inspector-6-6/CinemachineBlenderSettings.png "Cinemachine Blender Settings Inspector" %}

## 4. 收尾

- 英文原名以 Unity 6000.6.0f1 + Cinemachine 6.6.0 的实际面板为准；个别字段按模式显示（物理镜头、构图的 Hard Limits、脉冲传播参数），表格里已注明出现在哪个条件下。
- 文档可能沿用旧名：Follow Zoom 的最小最大视野角在面板上合并为 `Fov Range`，External Impulse Listener 的坐标选项是 `Use Local Space`。
- 其他组件和完整枚举值见[官方组件参考目录](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/Reference.html)，内部 C# API 不在此列。
