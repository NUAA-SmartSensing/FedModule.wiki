Welcome to the async-FL wiki!

该wiki还在building中，欢迎大家提出建议，或者直接在issue中提出问题，我们会尽快回复。

## Getting started

本项目使用Python3.8开发，建议使用Anaconda进行环境管理。

### 安装依赖

通过以下命令创建虚拟环境并安装依赖：

```bash
conda create -n async-fl python=3.8
conda activate async-fl
pip install -r requirements.txt
```

或者直接使用`conda`安装依赖：

```bash
conda env create -f environment.yaml
```

### 运行

```bash
cd src/fl
python main.py ../../config.json
```

不指定配置文件时，默认使用`../../config.json`。
