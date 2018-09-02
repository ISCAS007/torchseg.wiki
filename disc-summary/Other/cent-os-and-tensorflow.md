# system requirement

```
The GPU-enabled version of TensorFlow has the following requirements:
1. 64-bit Linux
2. Python 2.7
3. NVIDIA CUDA® 7.5 (CUDA 8.0 required for Pascal GPUs)
4. NVIDIA cuDNN v4.0 (minimum) or v5.1 (recommended)

You will also need an NVIDIA GPU supporting compute capability 3.0 or higher.
- See more at: http://www.nvidia.com/object/gpu-accelerated-applications-tensorflow-installation.html#sthash.ghHy2KX7.dpuf
```

# install tensorflow

#### STEP 1. INSTALL NVIDIA CUDA

To use TensorFlow with NVIDIA GPUs, the first step is to install the CUDA Toolkit.

```
sudo rpm -i cuda-repo-rhel7-8-0-local-ga2-8.0.61-1.x86_64.rpm
sudo yum clean all
sudo yum install cuda
```

#### STEP 2. INSTALL NVIDIA CUDNN

Once the CUDA Toolkit is installed, download and install the cuDNN v5.1 Library for Linux \(note that you will need to register for the Accelerated Computing Developer Program\).

#### STEP 3. INSTALL AND UPGRADE PIP

TensorFlow itself can be installed using the pip package manager. First, make sure that your system has pip installed and updated:

```
$ sudo apt-get install python-pip python-dev
$ pip install --upgrade pip
```

#### STEP 4. INSTALL TENSORFLOW PYTHON PACKAGE

Run the following command to install the TensorFlow Python package using pip:

```
$ pip install --upgrade tensorflow-gpu
```

#### STEP 5. TEST YOUR INSTALLATION

To test the installation, open an interactive Python shell and import the TensorFlow module:

```
$ python
...
>>> import tensorflow as tf I tensorflow/stream_executor/dso_loader.cc:135] successfully opened CUDA library libcublas.so.8.0 locally
I tensorflow/stream_executor/dso_loader.cc:135] successfully opened CUDA library libcudnn.so.5 locally
I tensorflow/stream_executor/dso_loader.cc:135] successfully opened CUDA library libcufft.so.8.0 locally
I tensorflow/stream_executor/dso_loader.cc:135] successfully opened CUDA library libcuda.so.1 locally
I tensorflow/stream_executor/dso_loader.cc:135] successfully opened CUDA library libcurand.so.8.0 locally
With the TensorFlow module imported, the next step to test the installation is to create a TensorFlow Session, which will initialize the available computing devices and provide a means of executing computation graphs:
>>> sess = tf.Session()
To manually control which devices are visible to TensorFlow, set the CUDA_VISIBLE_DEVICES environment variable when launching Python. For example, to force the use of only GPU 0:
$ CUDA_VISIBLE_DEVICES=0 python
You should now be able to run a Hello World application:
>>> hello_world = tf.constant("Hello, TensorFlow!")
>>> print sess.run(hello_world)
Hello, TensorFlow!
>>> print sess.run(tf.constant(123)*tf.constant(456))
56088
```



