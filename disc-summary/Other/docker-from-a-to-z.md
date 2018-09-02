```
docker run -it <image> /bin/bash
```

docker 可以交互式运行，也可以运行gui

# Documence

[https://yeasy.gitbooks.io/docker\_practice/content/](https://yeasy.gitbooks.io/docker_practice/content/)

# Install

[https://docs.docker.com/engine/installation/linux/ubuntu/\#prerequisites](https://docs.docker.com/engine/installation/linux/ubuntu/#prerequisites)

# Config \(for ubuntu 16.04\)

对于使用[systemd](https://www.freedesktop.org/wiki/Software/systemd/)的系统，用`systemctl enable docker`启用服务后，编辑`/etc/systemd/system/multi-user.target.wants/docker.service`文件，找到`ExecStart=`这一行，在这行最后添加加速器地址`--registry-mirror=<加速器地址>`，如：

```
ExecStart=/usr/bin/dockerd --registry-mirror=https://jxus37ad.mirror.aliyuncs.com
```

重新加载配置并且重新启动。

```
$ sudo systemctl daemon-reload
$ sudo systemctl restart docker
```

Linux系统下配置完加速器需要检查是否生效，在命令行执行`ps -ef | grep dockerd`，如果从结果中看到了配置的`--registry-mirror`参数说明配置成功。

```
$ sudo ps -ef | grep dockerd
root      5346     1  0 19:03 ?        00:00:00 /usr/bin/dockerd --registry-mirror=https://jxus37ad.mirror.aliyuncs.com
```

# Usage

download image

```
docker pull ubuntu:16.04
```

run image like virtual machine

```
docker run -it ubuntu:16.04 bash
docker run -it -p 5801:5801 -p 5802:5802 image-id bash
docker run -it -p host-port:8888 -p host-port:6006 -v /host/dir:/docker/dir waleedka/modern-deep-learning
docker run --runtime=nvidia --rm nvidia/cuda:latest nvidia-smi
```

list image

```
docker images
```

save image

```
docker save busybox > busybox.tar
docker save busybox --output busybox.tar
```

load image

```
docker load < busybox.tar.gz
docker load --input busybox.tar
```

# Docker Reinstall

docker version 通过 docker image inspect xxx 获得, 但docker-ce version 不是image 失效的原因。

```
sudo service docker stop && sudo apt-get purge -y docker-ce && sudo apt-get autoremove --purge -y docker-ce && sudo apt-get update && sudo apt-get install -y docker-ce=17.12.1~ce-0~ubuntu && sudo service docker start && sudo docker run hello-world && sudo usermod -aG docker $USER && sudo apt-get install -y nvidia-docker2

# sudo rm -rf /var/lib/docker
```

# Docker Hub

[https://hub.docker.com/](https://hub.docker.com/)

```
docker pull alantrrs/py-faster-rcnn
docker pull kaixhin/cuda-caffe
docker pull bvlc/caffe

# opencv3 + python3, darkflow need!
docker pull pathtrk/opencv-python3-centos7
docker pull jonnyzheng/opencv3-python3
```

# Issue

> Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?

```
#After the installation finishes, Docker usually starts up on its own, 
#but for the next part to work you will need to stop it.
sudo service docker stop

#Then run the daemon with the following command:
sudo nohup docker daemon -H tcp://0.0.0.0:2375 -H unix:///var/run/docker.sock &

#The script leaves the daemon running in the background, and with the Docker ready you can test that it is accepting commands.
sudo docker info
#To make working with Docker easier, you should add your username to 
#the Docker users group. Adding a user to the group can be done with the 
#command underneath by replacing the with your username.
sudo usermod -aG docker yzbx
```

> Error response from daemon: open /var/lib/docker/aufs/diff/1eaebc37303036ff973726752e0600fc672946c3bcece31635a6d5a3e02d85c1/bin/zsh5: no such file or directory

```
# cannot save image now, redownload image, clear all exist image!
```



