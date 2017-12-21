### outer product
* [tf1.1:How does tensorflow batch_matmul work?](https://stackoverflow.com/questions/34183343/how-does-tensorflow-batch-matmul-work)
```
import tensorflow as tf
batch_size, n, m, k = 10, 3, 5, 2
A = tf.Variable(tf.random_normal(shape=(batch_size, n, m)))
B = tf.Variable(tf.random_normal(shape=(batch_size, m, k)))
tf.matmul(A, B)`
```
* [tf0.12:tensorflow-batch-outer-product](https://stackoverflow.com/questions/35213787/tensorflow-batch-outer-product)
```
print x.get_shape()  # ==> [U, N]
print y.get_shape()  # ==> [N, V]

x_transposed = tf.transpose(x)
print x_transposed.get_shape()  # ==> [N, U]

x_transposed_as_matrix_batch = tf.expand_dims(x_transposed, 2)
print x_transposed_as_matrix_batch.get_shape()  # ==> [N, U, 1]

y_as_matrix_batch = tf.expand_dims(y, 1)
print y_as_matrix_batch.get_shape()  # ==> [N, 1, V]

result = tf.batch_matmul(x_transposed_as_matrix_batch, y_as_matrix_batch)
print result.get_shape()  # ==> [N, U, V]
```

### tf.tile 复制数据到某一个维度
```
import tensorflow as tf
import numpy as np
sess	=	tf.InteractiveSession()	
x = tf.constant(［11,12,13],
                                 [21,22,23］)
t = tf.convert_to_tensor(x)
y = tf.constant(［[11,12,13],[21,22,23］,
                                ［31,32,33],[41,42,43］])
z = tf.convert_to_tensor(y)

print "t tensor", "*" * 16
print t.eval()
print "tile","*" * 10
#tile第二个参数分别指定各个维度扩展几倍
#tensor有几个维度，那么第二参数
print tf.tile(t, [2, 3]).eval()
print "*" * 23
print "z tensor", "*" * 16
print z.eval()
print "tile","*" * 10
print tf.tile(z, [2, 3, 4]).eval()
print "*" * 23

sess.close()
```

![tile_Result](https://github.com/yehuifzu/papernote/blob/master/pictures/tf_tile.png)

### 常用
- tf.scalar_mul
- tf.sparse_add
- append与extend
- tf.accumulate_n
- with tf.variable_scope("a", reuse=True):
- tf.shape(output)[0]
- int(output.get_shape()[2])
- tf.range
- tf.gather
- tf.sqrt(tf.reduce_sum(tf.square(query_vector), 1, True))
- tf.reduce_sum(tensor, 1, True)
- tf.reduce_min
- tf.reduce_max
- tf.multiply(query_vector, ad_vector)
- tf.truediv(prod, norm_prod)
- tf.get_variable
- tf.matmul
- for i in range(len(input_dimensions)):
- tf.convert_to_tensor
 - 用法：convert_to_tensor( value, dtype=None, name=None, preferred_dtype=None )
 - 链接：[https://www.tensorflow.org/api_docs/python/tf/convert_to_tensor](https://www.tensorflow.org/api_docs/python/tf/convert_to_tensor)

### 初始化
- tf.constant_initializer
- tf.truncated_normal_initializer(dtype=dtype, stddev=stddev)

### 激活函数
- tf.nn.elu
- tf.nn.relu
- tf.nn.tanh
- selu
```
alpha = 1.6732632423543772848170429916717
scale = 1.0507009873554804934193349852946
return scale*tf.where(x>=0.0, x, alpha*tf.nn.elu(x))
```
- lrelu
> 当aiai比较小而且固定的时候，我们称之为LReLU。LReLU最初的目的是为了避免梯度消失。但在一些实验中，我们发现LReLU对准确率并没有太大的影响。很多时候，当我们想要应用LReLU时，我们必须要非常小心谨慎地重复训练，选取出合适的aa，LReLU的表现出的结果才比ReLU好。因此有人提出了一种自适应地从数据中学习参数的PReLU。 http://www.cnblogs.com/rgvb178/p/6055213.html
```
def parametric_relu(_x):
  alphas = tf.get_variable('alpha', _x.get_shape()[-1],
                       initializer=tf.constant_initializer(0.001),
                        dtype=tf.float32)
  pos = tf.nn.relu(_x)
  neg = alphas * (_x - abs(_x)) * 0.5
  return pos + neg
```
- [prelu](http://blog.csdn.net/meanme/article/details/48788259)
* [http://blog.csdn.net/blood0604/article/details/73927710](http://blog.csdn.net/blood0604/article/details/73927710)
* [浅谈深度学习中的激活函数 - The Activation Function in Deep Learning
](http://www.cnblogs.com/rgvb178/p/6055213.html)
> PReLU是LReLU的改进，可以自适应地从数据中学习参数。PReLU具有收敛速度快、错误率低的特点。PReLU可以用于反向传播的训练，可以与其他层同时优化。<br>
> 提高了零值附近的模型拟合能力，但增加了一点额外的计算量和过拟合的风险<br>
> PReLU只增加了极少量的参数，也就意味着网络的计算量以及过拟合的危险性都只增加了一点点。特别的，当不同channels使用相同的ai时，参数就更少了。<br>
> BP更新ai时，采用的是带动量的更新方式,[文中](http://blog.csdn.net/shuzfan/article/details/51345832)的两个系数分别是动量和学习率。 需要特别注意的是：更新ai时不施加权重衰减(L2正则化)，因为这会把ai很大程度上push到0。事实上，即使不加正则化，试验中ai也很少有超过1的。<br>
> 1）第一层的a值比较大（0.681、0.596），说明在第一层正、负值基本上都能激活非线性单元。<br>
> 2）更深的层上的a值更小，说明PReLU变得更加“非线性”了。也就是说，在最初的层上，模型倾向于保留更多信息，而在更深的层中，模型倾向于将特征变得更加具有可分辨性。正如VGGnet强调的模型深度的重要性。
```
def parametric_relu(_x):
  alphas = tf.get_variable("alpha",_x.get_shape()[-1],initializer=get_initializer(init_val=0.25, dtype=tf.float32))
  pos = tf.nn.relu(_x)
  neg = alphas * (_x - abs(_x)) * 0.5
  return pos + neg
```
```
scope_optimizer
```

### 损失函数
- tf.nn.sigmoid_cross_entropy_with_logits
- reg_losses = tf.get_collection(tf.GraphKeys.REGULARIZATION_LOSSES)
- tf.contrib.metrics.streaming_auc
