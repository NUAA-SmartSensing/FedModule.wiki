## loss参数介绍

loss支持加载第三方实现，可以以如下方式配置：

```json
"loss": "torch.nn.functional.cross_entropy",
```

亦可以加载自己实现的模块，加载方式为本框架通用的加载方式，即：

```json
"path": "该loss类的路径",
"params": "初始化该类所需的params"
"type": "func | class"
```

loss支持自定义，但是需要在`lossfactory`中进行注册
如果type为func，`lossfactory`创建时返回函数，如果type为class，`lossfactory`会返回对象。

## 现有loss介绍

### FedLC

[Federated Learning with Label Distribution Skew via Logits Calibration](https://proceedings.mlr.press/v162/zhang22p.html)
FedLC算法的损失函数，对客户端做数据异构修正
