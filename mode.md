client通过running_mode_for_client函数动态继承不同的模式类，目前支持`thread`、`process`、`timeslice`三种模式，未来将支持`distributed`模式。
running_mode_for_client会通过globalvar获取config中的mode参数，根据mode参数选择不同的模式类。因为globalvar将信息存储在了sys.args中，所以保证了client在各个情况下均能获取到config中的mode参数。
所有的mode均遵循了类线程的设计模式，即有run、join、start等方法，方便client的启动和停止。

## thread

```json
"mode": "thread"
```

默认的运行模式，节省内存，适合对时间不敏感的任务。
由于python的GIL锁，多线程并不能真正的并行，所以该模式下的client并不能真正的并行。

## process

```json
"mode": "process"
```

适合对时间敏感的任务，可以真正的并行。该模式下的每个client均为一个进程，进程之间互不影响，可以真正的并行。
对内存消耗较大，适合对时间敏感的任务。

## timeslice

```json
"mode": {
    "path": "core.TimeSlice.TimeSlice",
    "params": {}
}
```

通过时间片来模拟客户端。需要特定clientmanager以及recevier wrapper的支持，具体开启timeslice模式的方法请查看config下的timeslice.json。

在timeslice模式下，clientmanager会启用一个新进程用来运行所有客户端，启用新进程之后，新进程会对客户端代码进行动态修改，使其sleep函数转为返回sec值的函数，即:

```python
def sleep(sec):
    return sec
```

进而通过ast的方法，将client中所有直接和间接调用delay_simulate函数的地方均替换为生成器，完成这一动态修改后，客户端从一个类线程的类变成了一个生成器函数。

之后该进程会轮询所有的客户端，让客户端运行一个时间片，以此线性方式来模拟客户端的训练过程。

## distributed

该模式支持分布式系统，目前正在开发中

开发中

## multi_process

该模式会启动多个进程，每个进程中运行多个client，客户端使用thread模式运行。

开发中
