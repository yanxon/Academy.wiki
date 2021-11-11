1. Create conda environment:
```
conda create --name tf_gpu python=3.8
```

2. Activate the environment:
```
conda activate tf_gpu
```

3. Install Tensorflow:
```
conda install cudatoolkit cudnn tensorflow-gpu
```

4. Test script:
```
import tensorflow as tf

#tf.debugging.set_log_device_placement(True)

try:
  # Specify an invalid GPU device
    with tf.device('/device:GPU:0'):
        a = tf.constant([[1.0, 2.0, 3.0], [4.0, 5.0, 6.0]])
        b = tf.constant([[1.0, 2.0], [3.0, 4.0], [5.0, 6.0]])
        c = tf.matmul(a, b)
        print(c)
except RuntimeError as e:
    print(e)
```