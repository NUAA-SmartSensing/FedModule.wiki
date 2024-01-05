## ActiveClient

该类训练结束会主动获取服务器模型，因此服务端需要关闭调度，配合NoSchedule使用

## DLClient

实现FedDL算法的客户端

## NormalClient

支持上传基本参数的基本客户端类，支持FedAvg，FedAsync等基本算法

## ProxClient

实现FedProx算法的客户端，支持本地迭代次数随机化

## SemiClient

支持分组FL的基本客户端类

## TestClient

支持客户端每轮进行acc测试的客户端

## More

需要增加特性，可自行继承Client及其子类进行拓展
