---
title: 分层状态机
date: 2026-12-11 22:10:00
categories:
  - Unity
tags:
  - 架构
  - Unity
---

> 我将详细描述分层状态机的实现和架构思想

<!-- more -->

## 状态机

在一个游戏进行过程中 玩家会进行一系列的输入 例如按下键盘 移动鼠标 
我们可以得到玩家的输出得到一个输入类然后用这个输入类和当前角色的状态来描述游戏中对象的行为 这个时候如果使用if else来判断显然是在堆屎山代码 这个时候我们就引入了状态机

### 什么是状态机 如何实现一个状态机
状态机就是一个管理角色行为的一个容器 他会记下玩家当前的状态和输入 在程序运行的过程中 他会依据状态和输入切换到不同的状态
每一个状态本质是一个类 他有三种类型的事件 `OnEnter` `Update` `OnExit` 表示进入状态，更新状态，退出状态时候需要执行的代码

恭喜你你已经理解状态机了

## 分层状态机

随着项目难度不断复杂 状态之间越来越复杂 现在假设你需要实现如下功能 1.待机 2.跑步 3.走路 4.瞄准 5.射击
你可以发现这些状态开始不是完全独立的个体 而是可以同时实现的组合行为 比如你可以在跑步时瞄准 走路时候射击
这个时候你的状态的量会随则排列组合呈O（m*n）的复杂度上升 普通的状态机已经难以应对了 你想到了分层状态机

### 什么是分层状态机
分层状态机的本质就是对状态机进行分类然后将分出来的大类当成一个更大的父状态机这样递归构建状态机 再按顺序执行逻辑 
在本例中我们可以把状态机分为全身类和上半身类
1，2，3是全身 4，5是上半身 他们直接的连接关系可以是
![移动和上半身状态的并行组合](/img/hfsm/1.png)

上图展示的是移动和上半身动作的并行组合，不是父子层级。下面的 `Grounded / Run` 才是一条分层状态路径。

用 Grounded / Run（在地面 / 跑步） 来讲激活链
- 从空中落地，直接进入跑步：OnEnter(Grounded) → OnEnter(Run)
- 维持地面跑步：Update(Grounded) → Update(Run)
- 跑步时改成走路：只执行 OnExit(Run) → OnEnter(Walk)，不重新进入 Grounded
- 跑步时跳起来：OnExit(Run) → OnExit(Grounded) → OnEnter(Airborne)

### 数据驱动及输入优化
我们在进一步思考如果多个状态机之间有限制呢 例如在瞄准的时候静止跑步 这些属于业务层面的需求没法用一个通用的方法解决 如果写在状态机内部又会让状态机架构过于臃肿 这个时候对输入进行预处理是一个很好的选择
![](/img/hfsm/2.png)
```mermaid
classDiagram
direction LR

namespace PlayerExtension {
    class PlayerController {
        +Tick()
    }
    class PlayerInputReader {
        +Read() InputIntent
    }
    class PlayerInputPreprocessor {
        +Resolve(intent, snapshot) PlayerCommand
    }
    class PlayerStateMachine {
        -StateMachine root
        +Tick(command)
        +ReadState() PlayerStateSnapshot
    }
    class IPlayerStateReader {
        <<interface>>
        +ReadState() PlayerStateSnapshot
    }
    class PlayerAnimationPresenter {
        +Refresh()
        -SelectAnimation(snapshot)
        -PlayIfChanged()
    }
}

namespace UnityHFSMCore {
    class StateBase {
        +name
        +needsExitTime
        +OnEnter()
        +OnLogic()
        +OnExit()
        +OnExitRequest()
    }
    class StateMachine {
        +ActiveState
        +AddState(name, state)
        +AddTransition(transition)
        +SetStartState(name)
        +Init()
        +OnLogic()
        +StateCanExit()
    }
    class StateBundle {
        <<private>>
        +StateBase state
        +transitions
        +triggerToTransitions
    }
    class TransitionBase {
        +from
        +to
        +ShouldTransition() bool
    }
    class State
    class ParallelStates {
        +AddState(id, state)
        +OnLogic()
    }
}

class Animator

PlayerController --> PlayerInputReader : 读原始输入
PlayerController --> PlayerInputPreprocessor : 应用输入规则
PlayerController --> PlayerStateMachine : 提交指令并推进
IPlayerStateReader <|.. PlayerStateMachine
PlayerStateMachine --> StateMachine : 持有构建好的根状态机
PlayerAnimationPresenter --> IPlayerStateReader : 读取状态快照
PlayerAnimationPresenter --> Animator : switch 选动画后播放

StateBase <|-- StateMachine
StateBase <|-- State
StateBase <|-- ParallelStates
StateMachine *-- StateBundle : 按状态 ID 管理
StateBundle --> StateBase : 普通状态或子状态机
StateBundle --> TransitionBase : 普通和触发器转换
StateMachine --> TransitionBase : 另有全局转换
ParallelStates --> StateBase : 可并行激活多个子状态
```
上图是我认为的状态机组成的类图
左边的拓展部分负责玩家输入和状态的读取，玩家输入的预处理，状态机的切换，由PlayerControler统一管理 
PlayerAnimatorPersent从PlayerStateMachine中读取状态由配置文件找到对应的动画来播放 控制动画的解耦
状态的具体切换和逻辑由HFSM组件负责 内部包括建造状态机和子状态机 建立连接 还有定时的OnLogic来更新状态机 