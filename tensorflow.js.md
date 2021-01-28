* DATA TYPE
  - uses a "tensor" as base data type
  - tf.tensor(values, shape?, dtype?)
    - values: pass an array of values to create the vector
      - length of values array MUST match the dimensions of tensor (if shape is provided), e.g. values.length(of 30), needs shape [2, 15], [2, 5, 3], [3, 5, 2], etc.
    - shape: optionally pass an array giving the dimensions of your tensor, e.g. [x, y, z] ==> 3D tensor
      - should pre-specify your tensor "rank" on creation ==> tf.scalar() (1d), tf.tensor1d() (1d), tf.tensor2d() (2d), etc.
    - dtype: optionally specify a datatype, (default is float32)


* TENSOR VARIABLE
  - tensors are IMMUTABLE after creation
  - if data needs to be manipulated, create a tensor variable
    - const tensor = tf.tensor([1,2,3])
    - const tensor2 = tf.tensor([4,5,6])
    - const tensorVar = tf.variable(tensor)
    - tensorVar.assign(tensor2)

* ASYNCHRONICITY
  - creating and grabbing tensors will occur asynchronously
  - to work with data, need to use .next(), await, or .dataSync
    - tensor.dataSync() will synchronously download the values as a SINGLE 1D array

* MEMORY LEAKS
  - because this is a low level api/library/what have you, there is no built in garbage collection
  - as you can imagine, if not properly managed, there will be more significant memory issues, correlating to tensor size, frame rate, and run time
  - methods to deal with memory:
    - tensor.dispose(): dispose of tensors after creation and meaningful manipulation/use
    - tf.tidy(_callback_): put the creation of tensors and manipulation of said tensors within a callback. tidy will automatically dispose of the components in that callback wrapper
    - tf.memory()._methods_: console.log() to view operating memory statistics

* OPERATIONS
  - can run math operations on the tensors, paying attention to the size of the tensors e.g.:
    - let a = tf.tensor[3x5];
    - let b = tf.tensor[3x5];
    - let c = a.add(b)
      - adding matrices of the same dimensions is fine
  - let c = a.matmul(b)
      - may not work as matrix multiplication (not in place) will require [3x5][5x3] or [5x3][3x5]
  - tf.transpose(): transposes a matrix e.g. ==> [3x5] => [5x3]