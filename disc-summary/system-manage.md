# SSH 设备

解决ssh自动断线的问题

方法一：客户端

```
sudo vim /etc/ssh/ssh_config

# 添加
ServerAliveInterval 20
ServerAliveCountMax 999
```

方法二：服务端

```
sudo vim /etc/ssh/sshd_config

# 添加
ClientAliveInterval 20
ClientAliveCountMax 6
```

# Workload Manager

* slurm [https://slurm.schedmd.com/](https://slurm.schedmd.com/) 很久没有更新了，ubuntu16.04无法使用

```
# install slurm
sudo apt-get install slurm-wlm slurm-llnl
# configure munge if install error , add --syslog
sudo gedit /etc/systemd/system/munge.service
# cat /etc/systemd/system/munge.service
cat /etc/systemd/system/munge.service
```

> ```
> [Unit]
> ```
>
> ```
> Description=MUNGE authentication service
> Documentation=man:munged(8)
> After=network.target
> After=time-sync.target
>
> [Service]
> Type=forking
> ExecStart=/usr/sbin/munged --syslog
> PIDFile=/var/run/munge/munged.pid
> User=munge
> Group=munge
> Restart=on-abort
>
> [Install]
> WantedBy=multi-user.target
> ```

```
sudo systemctl daemon-reload

sudo systemctl enable munge

#Synchronizing state of munge.service with SysV init with /lib/systemd/systemd-sysv-install...
#Executing /lib/systemd/systemd-sysv-install enable munge
#Failed to execute operation: File exists

sudo systemctl start munge

sudo dpkg --configure -a
```



