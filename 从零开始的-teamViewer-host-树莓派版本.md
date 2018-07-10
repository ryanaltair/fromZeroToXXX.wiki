从官网下载 树莓派 镜像 并烧写到 sd 卡上

---------------------
准备工作 
在 sd 卡的 boot 文件夹中 
1. 添加 ssh 
> 用于开启 ssh 模式
> 空文件
2. 添加 wpa_supplicant.conf
3. 添加 teamViewer 安装包

其内容为 

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=CN

network={
	ssid="wifi 广播名称"
	psk="密码"
	key_mgmt=WPA-PSK
}

```

> country 为 有效国家缩写

----------

通过 ssh 接入 树莓派 

```
ssh pi@raspberrypi.Local
```

> 默认用户名 pi

> 默认密码 raspberry

--------------------

将 安装包从 boot 文件中 复制到 用户文件夹

cp /boot/teamVewer ~

安装

sudo update

sudo apt install ～/teamVewer

设置 teamViewer

sudo teamViewer setup

根据要求 填写 teamviewer 用户名与密码 等

----------------------

在 远程即可访问


