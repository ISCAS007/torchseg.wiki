# imagenet

---

username: youdaoyzbx

password: yzbe

# Torrents

[http://academictorrents.com/browse.php?search=imagenet](http://academictorrents.com/browse.php?search=imagenet)

## ImageNet Utils

---

[https://github.com/tzutalin/ImageNet\_Utils](https://github.com/tzutalin/ImageNet_Utils)

Get the urls of wnid and download all of them. E.g., download [Dog images from ImageNet](http://www.image-net.org/synset?wnid=n02084071) and save images to ./n02084071/url\_images/\*.jpg

`$ ./downloadutils.py --downloadImages --wnid n02084071`

Download all original images. E.g., download the original images about [person](http://www.image-net.org/synset?wnid=n00007846) and save to ./n00007846/n00007846\_original\_images/\*.JPEG

`$ ./downloadutils.py --downloadOriginalImages --wnid n00007846`

Download the boundingbox xml of wnid. E.g., download bounding boxes of original images about [person](http://www.image-net.org/synset?wnid=n00007846)

`$ ./downloadutils.py --downloadBoundingBox --wnid n00007846`

crab: [http://image-net.org/synset?wnid=n01976957](http://image-net.org/synset?wnid=n01976957)

shrimp: [http://image-net.org/synset?wnid=n01986806](http://image-net.org/synset?wnid=n01986806)

image: [http://image-net.org/api/text/imagenet.synset.geturls?wnid=n01986806](http://image-net.org/api/text/imagenet.synset.geturls?wnid=n01986806)

bbox: [http://image-net.org/api/download/imagenet.bbox.synset?wnid=n01986806](http://image-net.org/api/download/imagenet.bbox.synset?wnid=n01986806)

crab image tar: [http://image-net.org/download/synset?wnid=n01976957&username=youdaoyzbx&accesskey=18e8d561756755faf531e09df5cdc31d2dbe67c4&release=latest&src=stanford](http://image-net.org/download/synset?wnid=n01976957&username=youdaoyzbx&accesskey=18e8d561756755faf531e09df5cdc31d2dbe67c4&release=latest&src=stanford)

shrimp image tar: [http://image-net.org/download/synset?wnid=n01986806&username=youdaoyzbx&accesskey=18e8d561756755faf531e09df5cdc31d2dbe67c4&release=latest&src=stanford](http://image-net.org/download/synset?wnid=n01986806&username=youdaoyzbx&accesskey=18e8d561756755faf531e09df5cdc31d2dbe67c4&release=latest&src=stanford)

## DeepDetect

## [https://www.deepdetect.com/tutorials/train-imagenet/](https://www.deepdetect.com/tutorials/train-imagenet/)

Let’s get the list:

```
wget http://www.deepdetect.com/dd/datasets/imagenet/ilsvrc12_urls.txt.gz
gzip -d ilsvrc12_urls.txt.gz
```

Now, clone the following repository that tracks the download script:

```
git clone https://github.com/beniz/imagenet_downloader.git
python download_imagenet_dataset.py ilsvrc12_urls.txt . --jobs 100 --retry 3 --sleep 0
```

Gif images need to be converted as the network we are only deals with static images. This is easily done from the command line, so go into your dataset repository, say ilsvrc12:

```
cd ilsvrc12
find . -name "*.gif" -print0 | xargs -0 mogrify -format jpg
find . -name "*.gif" -print0 | xargs -0 rm
```

You need the imagemagick package installed in order to use`mogrify`.

# TF-Slim

[https://github.com/tensorflow/models/blob/master/inception/README.md\#getting-started](https://github.com/tensorflow/models/blob/master/inception/README.md#getting-started)



