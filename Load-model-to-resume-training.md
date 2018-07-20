1. Serialization Semantics: basic 
[Serialization semantics](https://pytorch.org/docs/master/notes/serialization.html)

The first (recommended) saves and loads only the model parameters:


`torch.save(the_model.state_dict(), PATH)`

Then later:


`the_model = TheModelClass(*args, **kwargs)`

`the_model.load_state_dict(torch.load(PATH))`


If load_state_dict: 

`leichen@gpu-compute2$ python3 load_model_test.py`

`<bound method Module.state_dict of DataParallel(`

  `(module): APXM_conv3(`

    `(main): Sequential(`

      `(0): Conv2d(3, 8, kernel_size=(4, 4), stride=(2, 2), padding=(1, 1))`

      `(1): LeakyReLU(negative_slope=0.2, inplace)`
....
    `(regressor): Sequential(`

      `(0): Linear(in_features=1048576, out_features=256, bias=True)`

      `(1): LeakyReLU(negative_slope=0.01)`

      `(2): Linear(in_features=256, out_features=1, bias=True)`


2. Load model to Gpus: map_storage 

3. Setting up checkpoints of model 

4. Extend: save best model 
[resume the best model saved and evaluate](https://github.com/pytorch/ignite/issues/82)