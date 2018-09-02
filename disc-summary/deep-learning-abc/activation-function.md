# Activation Function

## Reference

* [http://www.sohu.com/a/201843487\_465975](http://www.sohu.com/a/201843487_465975) 一文概览深度学习中的激活函数
* [https://www.learnopencv.com/understanding-activation-functions-in-deep-learning/](https://www.learnopencv.com/understanding-activation-functions-in-deep-learning/)

## Linear 

* f\(x\)=x

# Sigmoid, or Logistic

* f\(x\)=1/\(1+e^\(-x\)\)
* 值域 \(0,1\)
* 问题1:梯度消失：注意：Sigmoid 函数趋近 0 和 1 的时候变化率会变得平坦，也就是说，Sigmoid 的梯度趋近于 0。神经网络使用 Sigmoid 激活函数进行反向传播时，输出接近 0 或 1 的神经元其梯度趋近于 0。这些神经元叫作饱和神经元。因此，这些神经元的权重不会更新。此外，与此类神经元相连的神经元的权重也更新得很慢。该问题叫作梯度消失。因此，想象一下，如果一个大型神经网络包含 Sigmoid 神经元，而其中很多个都处于饱和状态，那么该网络无法执行反向传播。
* 问题2:不以零为中心：Sigmoid 输出不以零为中心的。
* 问题3:计算成本高昂：exp\(\) 函数与其他非线性激活函数相比，计算成本高昂。

![](/assets/sigmoid.png)![](/assets/derivative_of_sigmoid.png)

## Tanh

* f\(x\)=atan\(x\)
* 值域\(-1,1\)
* 问题：梯度消失

![](/assets/Tanh.png)![](/assets/derivative_of_tanh.png)

## ReLu \(rectified linear unit\) 修正 纯属单元

* f\(x\)=max\(0,x\)
* 问题：期望不为0
* 问题：梯度消失\(x&lt;0\)

![](/assets/relu.png)![](/assets/derivative_of_relu.png)

## Leaky Relu

* f\(x\)=max\(0.1x,x\)

## Parametric Relu

* f\(x\)=max\(ax,x\), a为参数

## Swish

* f\(x\)=x/\(1+e^\(-x\)\)
* 根据论文（https://arxiv.org/abs/1710.05941v1），Swish 激活函数的性能优于 ReLU 函数。

![](/assets/swish.png)





