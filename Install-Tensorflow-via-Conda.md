1. Create conda environment:
```
conda create --name tf_gpu
```

2. Activate the environment:
```
conda activate tf_gpu
```

3. Install Tensorflow:
```
conda install tensorflow-gpu -c conda-forge
```

4. Test script:
```
import tensorflow as tf

with tf.device('/gpu:0'):
    a = tf.constant([[1.0, 2.0, 3.0], [4.0, 5.0, 6.0]])
    b = tf.constant([[1.0, 2.0], [3.0, 4.0], [5.0, 6.0]])
    c = tf.matmul(a, b)
    print(c)
```