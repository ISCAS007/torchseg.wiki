# Object Detection Practice

---

Blogs about yolo, ssd training process on user-define dataset

more about object detection, you can see follow link:

object detection paper summary: [https://handong1587.github.io/deep\_learning/2015/10/09/object-detection.html](https://handong1587.github.io/deep_learning/2015/10/09/object-detection.html)

voc2012 benchmark: [http://host.robots.ox.ac.uk:8080/leaderboard/main\_bootstrap.php](http://host.robots.ox.ac.uk:8080/leaderboard/main_bootstrap.php)

# YOLO

* [http://guanghan.info/blog/en/my-works/train-yolo/](http://guanghan.info/blog/en/my-works/train-yolo/)
* [http://www.yuthon.com/2016/12/03/Train-YOLOv2-on-my-own-dataset/](http://www.yuthon.com/2016/12/03/Train-YOLOv2-on-my-own-dataset/)
* [http://blog.csdn.net/q6324266/article/details/54375452](http://blog.csdn.net/q6324266/article/details/54375452)

### example-darknet

dataset: /media/sdb/ISCAS\_Dataset/helmet\_seatbelt

config: /media/sdb/ISCAS\_Dataset/helmet\_seatbelt/config

source: /home/yzbx/git/gnu/darknet

```
cd /home/yzbx/git/gnu/darknet
./train.sh
./test.sh 1
```

### note

region 前一层的filter 计算公式为 **num x \(classes + coords + 1\)**

from image path to annotation path:

![](/assets/import.png)

```c
// src/yolo.c

find_replace(path, "images", "labels", labelpath);
find_replace(labelpath, "JPEGImages", "labels", labelpath);
find_replace(labelpath, ".jpg", ".txt", labelpath);
find_replace(labelpath, ".JPEG", ".txt", labelpath);

// src/data.c
find_replace(path, "images", "labels", labelpath);
find_replace(labelpath, "JPEGImages", "labels", labelpath);
find_replace(labelpath, ".jpg", ".txt", labelpath);
find_replace(labelpath, ".JPG", ".txt", labelpath); //inconsistencies !!!
find_replace(labelpath, ".JPEG", ".txt", labelpath);
```

### example-darkflow

dataset: /media/sdb/ISCAS\_Dataset/helmet\_seatbelt\_20170609

source: /home/yzbx/git/gnu/darkflow

```
cd /media/sdb/ISCAS_Dataset/helmet_seatbelt_20170609
# uncompress file and rename folder
./pretrain.sh
# modify source code to read image (bug)
# convert xml to voc format, organize folder
python tovoc.py
cd /home/yzbx/git/gnu/darkflow
yzbx/xxx/xxxtrainxxx.sh
```

# SSD

* [https://github.com/balancap/SSD-Tensorflow](https://github.com/balancap/SSD-Tensorflow)

#### example

```
cd /home/yzbx/git/gnu/SSD-Tensorflow
```

# Dataset Format

---

# VOC

```
➜  VOC2007 tree -d
.
├── Annotations 
├── ImageSets
│   ├── Layout
│   ├── Main
│   └── Segmentation
├── JPEGImages
├── SegmentationClass
└── SegmentationObject

VOC2007/Annotations:
000001.xml
000002.xml
000003.xml

VOC2007/JPEGImages:    
000001.jpg
000002.jpg
000003.jpg
```



