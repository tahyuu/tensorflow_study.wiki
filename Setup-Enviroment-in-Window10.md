1, install python3.6. download 'python-3.6.2-amd64.exe' from python website. and install it.<br>
2, change the name "C:\Python27\python.exe" to another name like "C:\Python27\python2.7.x.exe". if you install the python2.7<br>
3, install the tensorflow as below command.
```
python -m pip install tensorflow
```
4, install matplotlib.
download matplotlib from https://pypi.org/project/matplotlib/#files
and install it as below.
```
python -m pip install matplotlib-2.2.2-cp36-cp36m-win_amd64.whl 
```

5, How to fixed the issue.'WARNING:tensorflow:From ./rnn_study.py:9: read_data_sets (from tensorflow.contrib.learn.python.learn.datasets.mnist) is deprecated and will be removed in a f
uture version.'
We can use tf.logging module like this:
```
import numpy as np

import tensorflow as tf
old_v = tf.logging.get_verbosity()
tf.logging.set_verbosity(tf.logging.ERROR)

from tensorflow.examples.tutorials.mnist import input_data

mnist = input_data.read_data_sets("MNIST_data/", one_hot=True)
train_data = mnist.train.images  # Returns np.array
train_labels = np.asarray(mnist.train.labels, dtype=np.int32)
eval_data = mnist.test.images  # Returns np.array
eval_labels = np.asarray(mnist.test.labels, dtype=np.int32)

tf.logging.set_verbosity(old_v)
```