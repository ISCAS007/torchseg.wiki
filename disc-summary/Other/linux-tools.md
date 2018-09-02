Linux Tools

---

# unar

解压工具，自动检测文件编码，避免乱码

```
unar xxx.zip
unar xxx.rar
```

# mmv

批量重命名

```
$ sudo apt-get install mmv
$ mmv -n A\* \#1B\#1
Aone -> oneBone
Atwo -> twoBtwo
$ mmv \*.JPG \#1.jpg (JPG->jpg)
$ mmv "data-*.*.*.log" "data-#3.#2.#1.log"
```

# mogrify & convert

图像处理与转换，mogrify 修改源文件，convert 生成新文件, 包含于imagemagic 中

```
convert image.png image.jpg
mogrify -format jpg *.png
```

# ack-grep

批量查找文件中是否存在若一字符串

```
sudo apt-get install ack-grep
ack-grep "substr" *.txt
```

# thefuck

更正终端中的错误命令

```
sudo pip install thefuck
echo "$(thefuck --alias)" >> ~/.zshrc
source ~/.zshrc
```

# nohup

在后台中运行，避免会话结束而退出

```
nohup python xxx.py &
```

# meld

linux 文本比较可视工具

```
meld a.txt b.txt
```

# script

record linux shell session

[https://www.youtube.com/watch?v=tweyWNr6X18](https://www.youtube.com/watch?v=tweyWNr6X18)

# sshpass

```
$ sshpass -p '123456' ssh user_name@host_ip
$ sshpass -p '123456' scp root@host_ip:/home/test/t ./tmp/
```

## Tmux

```
# first ssh login to remote server
tmux new -s my_session_name

# session
- exit session: ctrl+b then d
- login session: tmux attach [-t session_name]
- rename session: ctrl+b then $

# windows
- new window: ctrl+b then c
- change window: ctrl+b then [number key|p|n|l|w]
- rename window: ctrl+b then ,

# panel
- new panel: ctrl+b then ["|%]
- change panel: ctrl+b then [direction key|o|{|}]
- panel to window: ctrl+b then !
```



