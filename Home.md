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
tf.merge_all_summaries()改为：summary_op = tf.summaries.merge_all()
tf.histogram_summary() 改为:tf.summary.histogram() tf.scalar_summary()
```
```
4, How to install show graphs

cd tensorflow_study
tensorboard --logdir='logs/'

```
```
5, How to install chrome in CentOS7
1. 配置yum源

在目录 /etc/yum.repos.d/ 下新建文件 google-chrome.repo

cd /ect/yum.repos.d/
vim google-chrome.repo
写入如下内容:

[google-chrome]
name=google-chrome
baseurl=http://dl.google.com/linux/chrome/rpm/stable/$basearch
enabled=1
gpgcheck=1
gpgkey=https://dl-ssl.google.com/linux/linux_signing_key.pub
安装google chrome浏览器：

 yum -y install google-chrome-stable
Google官方源可能在中国无法使用，导致安装失败或者在国内无法更新，可以添加以下参数来安装：

yum -y install google-chrome-stable --nogpgcheck
运行chrome 
找到chrome路径，并做个软连接，方便使用:

which google-chrome-stable
ln -s xxx /bin/chrome
使用root用户启动chrome示例时会提示添加参数–no-sandbox flag

chrome --no-sandbox flag

```

```
6, How to install sklearn

yum install numpy.x86_64
yum install scipy.x86_64
yum install python-devel openldap-devel
pip install -U python-ldap
pip install --upgrade numpy
download scipy 'http://rpm.pbone.net/index.php3/stat/4/idpl/44092418/dir/centos_7/com/python2-scipy-0.18.0-3.el7.x86_64.rpm.html'
rpm -Uvh python2-scipy-0.18.0-3.el7.x86_64.rpm
pip install sklearn
```

```
7, 在tensorflow中训练神经网络时，训练到一半，出现Nan in summary histogram for:xxx

(1).Loss的计算采用了
cross_entropy = -tf.reduce_sum(y_*tf.log(y))
如果y的值 = 0，则log(y)则会出错，解决方法是，将上式修改为：
cross_entropy = -tf.reduce_sum(y_*tf.log(tf.clip_by_value(y,1e-10,1.0)))
这样，y的最小值为0的情况就被替换成了一个极小值，1e-10，最大值为1.0，这样就不会出现Nan值了
(2).一般是由于优化器的学习率设置不当导致的，此时可以尝试使用更小的学习率进行训练来解决这样的问题。

```


