## schedule模块介绍

shedule模块用于服务器端进行客户端调度时采用的调度算法，即客户端选择算法。

## 实现的schedule算法

### FullSchedule

每次激活将调度（下发任务）所有客户端

### NoSchedule

第1轮会调度所有客户端，之后将不再调度

### RandomSchedule

每轮随机调度部分客户端

参数`c_ratio`: 0-1浮点数，每轮调度的客户端比例

### RoundRobin

轮询调度客户端

参数`c_ratio`: 0-1浮点数，每轮调度的客户端比例

### More

需要增加特性，可自行继承AbstractSchedule及其子类进行拓展

并在ScheduleCaller里提供调用函数
