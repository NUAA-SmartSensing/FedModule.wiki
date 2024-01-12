## num_generator模块介绍

num_generator模块用于半异步联邦学习，根据客户端的数据，生成一个聚合数，用于确定本轮参与聚合的更新数量。

## 现有类介绍

### StaticNumGenerator

每轮生成一个由用户指定`nums`的固定数值。

`nums`: 一个整数，表示每轮聚合更新数。
