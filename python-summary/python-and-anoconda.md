# Anoconda

1. 注意不要将anoconda中的路径放在PATH前面，确保系统python环境的纯洁性，有些程序用\#!/usr/bin/python 开始。
   ```
   $which python
   /usr/bin/python
   $which pip
   /usr/local/bin/pip
   $whereis python
   python: /usr/bin/python3.5 /usr/bin/python3.5-config /usr/bin/python3.5m-config /usr/bin/python3.5m /usr/bin/python2.7 /usr/bin/python2.7-config /usr/bin/python /usr/lib/python3.5 /usr/lib/python2.7 /etc/python3.5 /etc/python2.7 /etc/python /usr/local/lib/python3.5 /usr/local/lib/python2.7 /usr/include/python3.5 /usr/include/python3.5m /usr/include/python2.7 /usr/share/python /home/yzbx/linux/miniconda2/bin/python2.7 /home/yzbx/linux/miniconda2/bin/python /usr/share/man/man1/python.1.gz
   $whereis pip
   pip: /usr/bin/pip /usr/local/bin/pip2.7 /usr/local/bin/pip /usr/local/bin/pip3.5 /home/yzbx/linux/miniconda2/bin/pip /usr/share/man/man1/pip.1.gz
   ```
2. 如果出现gcc版本的问题

       # libstdc++.so.6: version `GLIBCXX_3.4.20' not found
       # example: face_recognition (dlib)
       conda install libgcc

3. 确保conda各个环境中安装了pip, 但pip 与conda 并不兼容!!! 即pip安装的包不一定会被conda维护，如果要安装新的包，注意不要覆盖pip中的包。conda有不安装依赖的选项，但建议直接使用pip安装。

   ```
   ➜  Downloads source activate env2
   (env2) ➜  Downloads which pip
   /home/yzbx/linux/miniconda2/envs/env2/bin/pip
   (env2) ➜  Downloads whereis pip
   pip: /usr/bin/pip /usr/local/bin/pip2.7 /usr/local/bin/pip /usr/local/bin/pip3.5 /home/yzbx/linux/miniconda2/envs/env2/bin/pip2.7 /home/yzbx/linux/miniconda2/envs/env2/bin/pip /home/yzbx/linux/miniconda2/bin/pip /usr/share/man/man1/pip.1.gz
   ```

## Create/Clone Env

```
conda create --name bunnies python=3 astroid babel
conda create --name flowers --clone snowflakes
conda env create -f environment.yml
```

## Remove Env

```
conda remove --name flowers --all
```

## Export Env

```
source active xxxEnv
conda env export > environment.yml
```

## Note

```
conda install pip
whereis pip
which pip
```

## Other

* shell command: which, whereis, export
* main path: PATH, PYTHONPATH
* other path: LD\_LIBRARY\_PATH,INCLUDE\_PATH,PKG\_CONFIG_PATH_
* environment file: ~/.bashrc, /etc/profile

# virtual env

better gcc compatibility with system

* python3 + tf1.4: /home/yzbx/git/gnu/Mask\_RCNN/yzbx/py3tf1.3
* /home/yzbx/git/gnu/keras-frcnn/yzbx/keras-frcnn/bin/activate
* /home/yzbx/git/gnu/keras-retinanet/yzbx/retinanet/bin/activate

note for tf&gt;=1.3

`source set-cudnn6.sh`

to find virtual env

`find [dir] -name "activate"`

