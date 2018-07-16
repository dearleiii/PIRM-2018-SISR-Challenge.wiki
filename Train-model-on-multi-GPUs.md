Check CUDA running: 
cuda.set_device()
cuda.current_device()

1.
[Intuitive understanding of Model/Data Parallel](https://blog.rescale.com/deep-learning-with-multiple-gpus-on-rescale-torch/)

Model Parallel: 

`device = torch.device("cuda:0")``
`gpu_list = list(range(0, torch.cuda.device_count()))``
`approximator = torch.nn.DataParallel(APXM_edsr(), device_ids=[0, 1, 2, 3, 4])``
`print("cuda.current_device=", torch.cuda.current_device())``
`print(approximator)``
***


2.
[Cuda Semantics Official CUDA page ](https://pytorch.org/docs/stable/notes/cuda.html)

[DataParallel source code ](http://hangzh.com/PyTorch-Encoding/_modules/encoding/parallel.html)
[dataparallel.py](https://github.com/pytorch/pytorch/blob/master/torch/nn/parallel/data_parallel.py)

3.
[DataParallel user program examples ](https://www.programcreek.com/python/example/107676/torch.nn.DataParallel)