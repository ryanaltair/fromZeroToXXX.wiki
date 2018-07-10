从官网下载 树莓派

在 sd 卡的 boot 文件夹中 
1. 添加 ssh 
> 用于开启 ssh 模式
> 空文件
2. 添加 wpa_supplicant.conf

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