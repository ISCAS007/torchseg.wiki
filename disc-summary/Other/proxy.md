# Shadowsocks

## Command line client

#### install

```
sudo pip install shadowsocks
```

#### edit config file: sudo gedit /etc/shadowsocks.json

```
{
"server":"server-ip",
"server_port":8000,
"local_address": "127.0.0.1",
"local_port":1080,
"password":"your-password",
"timeout":600,
"method":"aes-256-cfb"
}
```

#### usage

```
sslocal -c /etc/shadowsocks.json
```

#### To run in the background

```
sudo sslocal -c /etc/shadowsocks.json -d start
```

#### Auto Start the Client on System Boot

Edit **/etc/rc.local **file

```
sudo vi /etc/rc.local
```

Put the following line above the **exit 0 **line:

```
sudo sslocal -c /etc/shadowsocks.json -d start
```

Save and close the file. Next time you start your computer, shadowsocks client will automatically start and connect to your shadowsocks server.

#### Check if It Works

After you rebooted your computer, enter the following command in terminal:

```
sudo systemctl status rc-local.service
```

## Proxychains

install

```
sudo apt-get install proxychains
```

Make a config file at ~/.proxychains/proxychains.conf with content:

```
strict_chain
proxy_dns 
remote_dns_subnet 224
tcp_read_time_out 15000
tcp_connect_time_out 8000
localnet 127.0.0.0/255.0.0.0
quiet_mode

[ProxyList]
socks5  127.0.0.1 1080
```

Then run command with proxychains. Examples:

```
proxychains curl https://www.twitter.com/
proxychains git push origin master
```

Or just proxify bash:

```
proxychains bash
curl https://www.twitter.com/
git push origin master
```

## Tsocks

install

```
sudo apt-get install tsocks
gedit /etc/tsocks.conf
cat /etc/tsocks.confg
```

edit **/etc/tsocks.confg** as follow

```
server = 127.0.0.1
# Server type defaults to 4 so we need to specify it as 5 for this one
server_type = 5
# The port defaults to 1080 but I've stated it here for clarity 
server_port = 1080
```

usage

```
tsocks wget www.google.com
```

## Tool

* [https://github.com/rofl0r/proxychains-ng](https://github.com/rofl0r/proxychains-ng) use proxy from command line, such as wget



