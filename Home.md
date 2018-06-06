Welcome to the tensorflow_study wiki!

### trouble shoot
```
1, 在python中import tensorflow 报错：illegal instruction (core dumped)

pip uninstall tensorflow 
pip3 install tensorflow==1.5
```
```
2, 警告：Your CPU supports instructions that this TensorFlow binary was not compiled to use: AVX2 FMA

import os 
os.environ['TF_CPP_MIN_LOG_LEVEL'] = '2' 
```

```
3, initialize_all_variables (from tensorflow.python.ops.variables) is deprecated and will be removed after 2017-03-02.
Instructions for updating:
Use `tf.global_variables_initializer` instead.

init = tf.global_variables_initializer() #replace with global_variables_initializer

```
```
4, How to install show graphs

cd tensorflow_study
tensorboard --logdir='logs/'

```



