# Tensor Flow ABC

## Recommend

* [\[gitbook Artificial Intelligence\]](https://leonardoaraujosantos.gitbooks.io/artificial-inteligence/content/object_localization_and_detection.html) 非常不错的书，强烈推荐，R-CNN，Fast R-CNN，Faster R-CNN介绍得很好。
* [**Course notes from Stanford CS 231N**](http://cs231n.github.io/) Convolutional Neural Networks for Visual Recognition

* **Deep Learning in a Nutshell**

  * [A gentle introduction to deep learning that covers core concepts and vocabulary.](https://devblogs.nvidia.com/parallelforall/deep-learning-nutshell-core-concepts/)

  * [History of deep learning and methods of training deep learning architectures quickly and efficiently.](https://devblogs.nvidia.com/parallelforall/deep-learning-nutshell-history-training/)

  * [Sequence learning with a focus on natural language processing.](/Sequence learning with a focus on natural language processing.)

* [**Podcast with Yoshua Bengio**](http://techemergence.com/the-rise-of-neural-networks-and-deep-learning-in-our-everyday-lives-a-conversation-with-yoshua-bengio/)**:**The Rise of Neural Networks and Deep Learning in Our Everyday Lives. An exciting overview of the power of neural networks as well as their current influence and future potential.

* [**Deep learning reading list**](http://deeplearning.net/reading-list/)**.**A thorough list of academic survey papers on the subjects of reinforcement learning, computer vision, NLP & speech, disentangling factors, transfer learning, practical tricks, sparse coding, foundation theory, feedforward networks, large scale deep learning, recurrent networks, hyper parameters, optimization, and unsupervised feature learning.

* [**Christopher Olah’s blog**](http://colah.github.io/)**.**Christopher has in-depth, well-explained articles with great visuals on neural networks, visualization, and convolutional neural networks.

* [**Adrian Coyler’s blog**](https://blog.acolyer.org/)**.**Adrian selects and reviews an interesting/influential/important paper from the world of CS every weekday morning.

* **Academic papers & presentations:**

  * [**Representation Learning: A Review and New Perspectives**](http://arxiv.org/abs/1206.5538)
    by Yoshua Bengio, Aaron Courville, and Pascal Vincent \(2012\).
    _This paper reviews recent work in the area of unsupervised feature learning and deep learning, covering advances in probabilistic models, auto-encoders, manifold learning, and deep networks._
  * [**Deep Learning of Representations: Looking Forward**](http://arxiv.org/abs/1305.0445)
    by Yoshua Bengio \(2013\). This paper examines some of the challenges ahead in the field of deep learning as well as some forward-looking insight on research direction.
  * [**Deep Learning Tutorial**](http://www.cs.nyu.edu/~yann/talks/lecun-ranzato-icml2013.pdf)
    by Yann LeCun and Marc’Aurelio Ranzato \(2013\). Slides from a talk at the 2013 International Conference on Machine Learning in Atlanta. Filled with many great slides, diagrams, and charts that explain concepts visually.
  * [**Deep Learning in Neural Networks: An Overview**](http://arxiv.org/pdf/1404.7828v4.pdf)
    by Jurgen Schmidhuber \(2014\)
    **.**
    A summary of 900 influential deep learning papers. Whew. Adrian summarizes it
    [here](https://blog.acolyer.org/2016/04/18/deep-learning-in-neural-networks-an-overview/)
    .
  * [**Natural Language Processing \(almost\) from Scratch**](http://arxiv.org/pdf/1103.0398v1.pdf)
    by Collobert et al. \(2009\). This paper presents a multilayer neural network architecture that can handle a number of NLP tasks with both speed and accuracy.
  * [**Practical recommendations for gradient-based training of deep architectures**](http://arxiv.org/abs/1206.5533)
    by Yoshua Bengio \(2012\). This paper provides a practical guide on how to select some of the most commonly used hyper parameters for deep learning models.
  * [**TensorFlow: Large-Scale Machine Learning on Heterogeneous Distributed Systems**](http://download.tensorflow.org/paper/whitepaper2015.pdf)
    by Google Research \(2015\). How TensorFlow works.

## Note

* **Change default GPU in TensorFlow**

```
$ export CUDA_VISIBLE_DEVICES=1 python my_script.py
```

> Environment Variable Syntax      Results
>
> CUDA\_VISIBLE\_DEVICES=1           Only device 1 will be seen
>
> CUDA\_VISIBLE\_DEVICES=0,1         Devices 0 and 1 will be visible
>
> CUDA\_VISIBLE\_DEVICES="0,1"       Same as above, quotation marks are optional
>
> CUDA\_VISIBLE\_DEVICES=0,2,3       Devices 0, 2, 3 will be visible; device 1 is masked
>
> CUDA\_VISIBLE\_DEVICES=""          No GPU will be visible

* **For CNN, the filter depth must have the same depth as the input**

* **Naming conventions.**

  > Notice that when we say N-layer neural network, we do not count the input layer. Therefore, a single-layer neural network describes a network with no hidden layers \(input directly mapped to output\). In that sense, you can sometimes hear people say that logistic regression or SVMs are simply a special case of single-layer Neural Networks. You may also hear these networks interchangeably referred to as _“Artificial Neural Networks” _\(ANN\) or _“Multi-Layer Perceptrons” _\(MLP\). Many people do not like the analogies between Neural Networks and real brains and prefer to refer to neurons as _units._

* **Avoid out of memory due to multi deep learning task**

```
$ nvidia-smi
Thu Apr 13 23:11:10 2017       
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 375.39                 Driver Version: 375.39                    |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  TITAN X (Pascal)    Off  | 0000:05:00.0      On |                  N/A |
| 49%   81C    P2   192W / 250W |   3637MiB / 12184MiB |     78%      Default |
+-------------------------------+----------------------+----------------------+
|   1  TITAN X (Pascal)    Off  | 0000:06:00.0     Off |                  N/A |
| 51%   83C    P2    93W / 250W |   3239MiB / 12189MiB |      0%      Default |
+-------------------------------+----------------------+----------------------+
|   2  TITAN X (Pascal)    Off  | 0000:09:00.0     Off |                  N/A |
| 48%   79C    P2    91W / 250W |   3147MiB / 12189MiB |      0%      Default |
+-------------------------------+----------------------+----------------------+
|   3  TITAN X (Pascal)    Off  | 0000:0A:00.0     Off |                  N/A |
| 36%   61C    P2    79W / 250W |   3600MiB / 12189MiB |      0%      Default |
+-------------------------------+----------------------+----------------------+

+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID  Type  Process name                               Usage      |
|=============================================================================|
|    0      1319    G   /usr/lib/xorg/Xorg                             208MiB |
|    0      2815    G   compiz                                         124MiB |
|    0      3026    G   fcitx-qimpanel                                  16MiB |
|    0      4440    G   /usr/lib/xorg/Xorg                              69MiB |
|    0     28734    C   ./build/tools/caffe                           3141MiB |
|    1     28734    C   ./build/tools/caffe                           3233MiB |
|    2     28734    C   ./build/tools/caffe                           3141MiB |
|    3     28734    C   ./build/tools/caffe                           3594MiB |
+-----------------------------------------------------------------------------+
```

* **migration from tensorflow 0.12 to current tensorflow version** [https://www.tensorflow.org/install/migration](https://www.tensorflow.org/install/migration)

## Install and Setting On Ubuntu 16.04

* sudo apt-get install tensorflow-gpu 

> 请不要用anoconda 进行安装，因为用anoconda 中gcc 的版本和Ubuntu系统的版本不一致，与opencv等结合会有gcc版本冲突问题。另外，注意python的版本，可以用python2,也可以python3

* /home/yzbx/git/gnu/models [\[tensorflow models\]](https://github.com/tensorflow/models)

> tensorflow 一些常用模块，如自动编码机，图像加标题，视频加标题等

* use tensorboard

```
$ cd /path/to/tensorbox
$ tensorboard --logdir output
$ # (optional, start an ssh tunnel if not experimenting locally)
$ ssh myserver -N -L localhost:6006:localhost:6006
$ # open localhost:6006 in your browser
```

## Tutorial

### Cifar10 : object classification

* /home/yzbx/git/gnu/models/tutorials/image/cifar10 \( [source code](https://www.tensorflow.org/code/tensorflow_models/tutorials/image/cifar10) \)
* [official tutorial](https://www.tensorflow.org/tutorials/deep_cnn#launching_and_training_the_model_on_multiple_gpu_cards)

> /media/sdb/CVDataset/ObjectDetection/  
> ├── cifar-100-binary.tar.gz  
> ├── cifar-10-binary.tar.gz  \(mv this file to /tmp/cifar10\_data\)  
> ├── ILSVRC2015\_VID.tar.gz  
> └── stanford\_campus\_dataset.zip

```
tf.app.flags.DEFINE_string('data_dir', '/tmp/cifar10_data',
                           """Path to the CIFAR-10 data directory.""")
```

### [Street View House Numbers \(SVHN\)](http://ufldl.stanford.edu/housenumbers/) : object detection

* python read .mat format dataset will be better.

### Yolo in TensorFlow

* [darkflow:](https://github.com/thtrieu/darkflow) /home/yzbx/git/gnu/darkflow 

> 支持yolo v2，且支持训练，很强大

### TensorBox: Object detection in TensorFlow

* [TensorBox](https://github.com/TensorBox/TensorBox): /home/yzbx/git/gnu/TensorBox

> 通过json文件指定图像及box，数据格式很简洁，只要改变json文件便可以训练自己的Object Detection 模型

# TFLearn

* A better way to use tensorflow: [http://tflearn.org/examples/](http://tflearn.org/examples/)



