global用于控制适用于全局的参数

- `dataset_pre_load` 数据集是否提前加载并共享，用于节省内存以及处理多进程等待io
- `use_file_system` 用于控制`torch.multiprocessing.set_sharing_strategy('file_system')`
- `mutli_gpu` 是否使用多GPU，如想使用cpu，请运行`export CUDA_VISIBLE_DEVICES=""`
- `experiment` 实验名称，用于保存实验结果
- `stale` 客户端的延迟设置，用于模拟客户端的系统异构，详细请跳转[stale](#stale)
- `dataset` 数据集的设置
  - `path` 数据集类的路径
  - `params` 数据集类的初始化参数
- `iid` 数据集分布设置，详细请跳转[iid](#iid)
- `client_num` 客户端数量
- `seed` **[optinal]** 随机数种子，用于完全复现实验，每次实验后会将本次实验的随机数种子添加至config
- `mode` **[optinal]** 运行模式，详细请跳转[mode](./mode)

## stale

building

## iid

building
