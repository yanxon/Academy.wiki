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