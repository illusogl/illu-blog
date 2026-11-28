---
title: ScriptableObject
date: 2026-11-23 21:43:00
categories:
  - Unity
tags:
  - Unity
  - Data

---

> ScriptableObject是Unity自带的一个存储配置文件的脚本

<!-- more -->

## ScriptableObject是什么

ScriptableObject(SO)是什么 我们可以看Unity官方的定义：
- ScriptableObject 是一个可独立于类实例来保存大量数据的数据容器。
简单的说SO本质是一个CSharp脚本，是一个类。在Unity中它可以用来保存数据作为配置文件

## SO 的用法

SO一般可以用来放提前配好的数据，比如移动速度、最大血量、技能冷却时间。先写一个 C# 类，规定这份配置有哪些字段。然后在 Unity 里创建一份 .asset，给这些字段填上具体的值。需要这份配置的脚本，持有这个资源的引用就能读取它。

SO最大的好处就是可以直接在Unity的窗口中拖动或修改他的值。这点和只能不停复制粘贴的JSON和XML比起来体验感明显高了一个档次

- 重点：多个对象引用同一份SO，就会读到同一份数据。如果把当前血量这种需要改变的值放到SO中 那么所有对象的当前血量会同时扣

## SO VS JSON

| 功能 | SO | JSON |
| --- | --- | --- |
| 编辑数据 | 可以直接在`Unity Inspector`里编辑 | 是文本，只能用编辑器或其他工具读写 |
| 引用 Unity 素材 | 可以直接拖入图片、音频、预制体等资源 | 通常保存名称或ID，再由代码在`Resources`中找 |
| 保存玩家数据 | 打包后不能持久化保存	 | 支持持久化 |
| 需要留意的地方| 共享资源的运行时修改会被其他引用者看到 | 需要自己处理读写、文件不存在和旧版数据等情况 |	
		
## 写一个SO

```csharp
using UnityEngine;

[CreateAssetMenu(fileName = "test", menuName = "Scriptable Objects/test")]
public class test : ScriptableObject
{
    //表示需要的数据结构
    [SerializeField] private float moveSpeed = 5f;

    public float MoveSpeed => moveSpeed;
}
```

写完后，在 Project 窗口右键，选 Create下面`Scriptable Objects/test`就能找到对应的资源。点开它，可以在 Inspector 里改 Move Speed。

使用时，在组件脚本里声明 [SerializeField] private test t;，把刚创建的 .asset 拖进去，之后通过 test.MoveSpeed 读值。如果两个组件都拖了同一份资源，那我只需要调一次速度，它们下次读取时就都会拿到新值。
