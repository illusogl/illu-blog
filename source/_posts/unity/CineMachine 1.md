---
title: CineMachine组件详解 1
date: 2026-11-28 21:10:00
categories:
  - Unity
tags:
  - Unity
  - Camera
---

> 这是CineMachine智能相机系统介绍的第一篇 关于CineMachine的使用章。

<!-- more -->

## 1.如何导入

在Unity6.6版本以下 如果想使用CineMachine 需要导入包 `com.unity.cinemachine`.

## 2.创建相机

在你导入CineMachine包之后你可以直接在Hierarchy窗口右键创建CineMachine
![](img/cineMachine/1.png)
这张图右侧菜单栏对应的是
1. Targeted Cameras（目标相机）：一个分类目录，包含针对特定目标或特定功能优化的相机预设
2. Cinemachine Camera：最基础、最核心的虚拟相机本体。所有其他相机本质上都是基于它预设了不同参数。
3. ClearShot Camera：智能择机相机。你可以给它挂载多个子相机，它会自动评估哪个子相机目前的视野最好（没被遮挡），然后自动切换到那个相机。
4. Dolly Camera with Spline：轨道相机。你需要画一条样条曲线（Spline）作为轨道，相机会沿着这条轨道移动，常用于过场动画或固定路线的跟随。
5. Dolly Cart with Spline：轨道推车。和上面类似，但它是像推车一样在轨道上移动的实体，你可以把普通的 Cinemachine Camera 挂在这个推车上，让推车带着相机跑。
6. Mixing Camera：混合相机。它可以同时混合多个子相机的画面，比如根据玩家的血量，混合“正常视角”和“受伤倾斜视角”。
7. Sequencer Camera：序列相机。通常用于配合 Timeline 制作过场动画，可以按顺序播放不同的机位。
8. State-Driven Camera：状态驱动相机。它会根据目标（比如角色）的 Animator 动画状态，自动切换对应的子相机（比如跑步时切到跑步机位，跳跃时切到跳跃机位）。

左侧菜单栏对应的是
1. 2D Camera（2D 相机）：专门用于 2D 游戏的虚拟相机，自带正交视角、边界限制和 2D 跟随逻辑。
2. Follow Camera（跟随相机）：最常用的基础虚拟相机，用于第三人称或背后视角，跟随并注视着某个目标。
3. FreeLook Camera（自由视角相机）：通常用于第三人称动作游戏，围绕目标旋转，带三个轨道环，可以控制上下俯仰角度。
4. Target Group Camera（目标组相机）：用于同时框住多个目标（比如双人合作游戏，或者赛车游戏同时看两辆车），会根据目标的移动自动拉远拉近。
5. Third Person Aim Camera（第三人称瞄准相机）：专为 TPS 射击游戏设计的相机，带有肩膀偏移（越肩视角）和瞄准时的镜头拉近效果。

## 3.介绍

CineMachine相机创建的多相机本质上虚拟相机 用于调度场景中挂在CineMachineBrain组件的主摄像机

CineMachineBrain组件会自动把最后一个激活的虚拟相机当作观看视角 通过插值计算的方式完成丝滑转场 因此
CineMachine创建多个相机时 我们可以通过激活和失活这些相机来控制视角的切换
利用这一点我们可以制作一个 自定义相机系统（以后会做）

## 4.额外内容
值得注意的是 在第三人称视角`FreeLook Camera`中有一个默认失活的组件 FreeLook Modifier 它可以在控制摄像机在头顶和脚底时候的 屏幕中心偏移位置等 使得第三人称视角更加灵活

### 对于多个摄像机同时连接多个CineMachine
我们可以通过层级来控制 在CineMachineBrain中 Unity额外为摄像机添加了一个新的层级`Channel Mask` 我们可以让不同的摄像机属于不同层级 不同CineMachine属于不同层级，这样就可以实现多个摄像机分开管理
