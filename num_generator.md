## num_generator模块介绍

num_generator模块主要用于半异步联邦学习，根据客户端的数据，生成一个聚合数，用于确定本轮参与聚合的更新数量。

- path: 该聚合数生成类的路径
- params: 初始化该类所需的params
亦可为一个整数

## NumGeneratorFactory

工厂类，用于生成`NumGenerator`类。如配置的`"num_generator": 1`之类，将会生成`StaticNumGenerator`类，否则根据`path`字段生成对应的类。

## 现有类介绍

本节下介绍的参数填写在`params`字段中

### AbstractNumGenerator

该类为基类，定义了必须实现的函数，以及基本属性

### StaticNumGenerator

每轮生成一个由用户指定`nums`的固定数值。

`nums`: 一个整数，表示每轮聚合更新数。
