## 分组模块介绍

group模块主要用于对客户端进行分组

- path: 该分组算法类的路径
- params: 初始化该类所需的params

## GroupCaller

该类为中间类，其他类通过该类与group进行交互，该类可以根据不同的group调整所需的参数。

## 现有类介绍

### AbstractGroup

该类为基类，定义了必须实现的函数，以及基本属性

### DelayGroup

根据客户端的延迟进行分组

- step: int 分组的步长

### OneGroup

将所有客户端分为一个组
