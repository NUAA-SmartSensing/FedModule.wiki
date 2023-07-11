## FullSchedule

每次激活将调度（下发任务）所有客户端

## NoSchedule

第1轮会调度所有客户端，之后将不再调度

## RandomSchedule

每轮随机调度部分客户端
参数`c_ratio`: 每轮调度的客户端比例

## RoundRobin

轮询调度客户端
参数`c_ratio`: 每轮调度的客户端比例

## More

