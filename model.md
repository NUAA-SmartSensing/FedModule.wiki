## model参数介绍

model支持加载第三方实现，可以以如下方式配置：

```json
"model": {
    "path": "torchvision.models.resnet.resnet18",
    "params": {
    "num_classes": 10
    }
},
```