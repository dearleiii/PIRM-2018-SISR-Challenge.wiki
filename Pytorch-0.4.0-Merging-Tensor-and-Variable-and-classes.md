[Pytorch 0.4.0 Migration Guide](https://pytorch.org/2018/04/22/0_4_0-migration-guide.html)

1. torch.Tensor and torch.autograd.Variable are now the same class. More precisely, torch.Tensor is capable of tracking history and behaves like the old Variable; Variable wrapping continues to work as before but returns an object of type torch.Tensor. This means that you don’t need the Variable wrapper everywhere in your code anymore.

2. Support for 0-dimensional (scalar) Tensors
