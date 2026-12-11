---
title: unity性能优化工具：Profiler
date: 2026-11-16 17:10:00
categories:
  - Unity
tags:
  - Unity
  - 性能优化
---

> 介绍UnityProfiler

<!-- more -->

## 性能优化到底是干嘛的

性能优化 本质是一个头痛医头脚痛医脚的过程 翻来覆去的说主要的优化方向有且只有 CPU，GPU，内存，渲染四大块

这个图就是一个糟糕的性能优化例子 CPU永远无法保持住60帧
![](![](/img/profiler/1.png))

## UnityProfiler
在学性能优化之前 因优先来看一下UnityProfiler这是一个帮助你快速定位性能问题的Unity内置功能 相当于医生的职位
在实际工作中 这玩意可以帮你找到大部分问题


![](![](/img/profiler/2.png))
可以看到有 CPU GPU 渲染 内存 音频 视频 物理 2D物理 UI等一堆

在检查一帧中谁的调用高的时候 我推荐把模式改为Hierarchy这样可以看到消耗的调用情况
![](![](/img/profiler/3.png))

就拿我的项目举例
![](![](/img/profiler/4.png))
在图中可以看到我的AdditionalLightsShadow占了每帧6.7ms 原因是地图中有几百个光源且都是实时（Realtime）渲染 尝试烘焙把光源变成预制（Baked）的在加上光照探针效果明显有了优化
![](![](/img/profiler/5.png))