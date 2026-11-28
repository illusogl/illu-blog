---
title: ManagerOfManagers架构
date: 2026-11-16 10:29:00
categories:
  - 架构
tags:
  - 架构
  - Unity
---

> ManagerOfManagers架构

<!-- more -->

## 什么是ManagerOfManagers架构

在一个大型的游戏框架中 我们可能需要一大堆的单例管理器 例如`UIMgr`，`AudioMgr` ………… 为了管理这么多的管理器我们就需要引用一个更大的中央管理器`ManagerHub`来管理这些小管理器 这就是所谓的`ManagerOfManagers(MOM)`架构
这个`ManagerHub`可以负责决定哪个manager先做 哪个manager先被删

## 架构

![类图](/img/mom/01-class.png)

| 角色 | 描述 |
|---|---|
| `IManager` | 统一C#单例 和Mono单例 |
| `Singleton<T>` | 纯 C# 单例 |
| `MonoSingleton<T>` | 场景单例 | 
| `ManagerHub` | 注册表  执行Update和LateUpdate入口|

![时序图](/img/mom/02-sequence.png)
`ManagerHub`需要早于一切先被创建 所以它要用上`[DefaultExecutionOrder(-1000)]`
之后它会依据`Order`顺序调用`Start` `Update` `LateUpdate` 逆序调用`Destory`

在调用的过程中 失活的Manager会被跳过 这样既能保证Manager之间的引用没有问题 还能在尽可能少写代码的情况下完成管理器灵活调用的能力

## 适用与不适用

| 适合 | 不适合 |
|---|---|
| Manager 十个左右，团队小，顺序需要可读 | Manager 上百项目规模过大 |
| 希望新人不翻 Project Settings 就知道顺序 | 需要运行期增删系统 |
| 单例可以接受静态入口 | 需要依赖注入、同接口多实例 |

Mom的代价是 
1. 静态单例不可注入，测试替换实例要绕一圈
2. 初始化集中在开局，首帧成本高

完整实现与设计记录在仓库里：[illuFramework](https://github.com/illusogl/illuFramework)。