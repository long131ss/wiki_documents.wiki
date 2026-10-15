
### 精准锁定内核与 Rockchip BSP 包
1. 锁定核心内核、头文件和设备树包
```
sudo apt-mark hold linux-image-rockchip-5.10
sudo apt-mark hold linux-headers-rockchip-5.10
sudo apt-mark hold linux-dtb-rockchip-5.10
```

2. 锁定 Rockchip 专用的硬件加速多媒体库（防止升级时被通用库冲掉）
```
sudo apt-mark hold rockchip-mpp
sudo apt-mark hold rockchip-rga
sudo apt-mark hold gstreamer1.0-rockchip1
```
执行后，运行以下命令验证是否全部成功锁定（输出列表中必须包含上述所有包）：

`apt-mark showhold`

### 修改系统源并开始系统升级
将系统源从 22.04 (jammy) 替换为 24.04 (noble),直接使用 sed 命令将主软件源文件中的代号进行全局替换：

```
sudo sed -i 's/jammy/noble/g' /etc/apt/sources.list
```

### 执行跨版本大更新
```
1. 刷新 24.04 的软件源列表
sudo apt-get update

2. 第一阶段升级：更新现有软件
sudo apt upgrade --without-new-pkgs -y

3. 第二阶段升级：全系统跨版本升级（这步会下载并安装大量 24.04 的包，耗时较长）
sudo apt-get dist-upgrade -y
```

### Troubles shooting
1. 系统Kernel因为initrd.img 丢失,无法重启,重新刷入 5.10.226 内核后恢复启动
2. GNOME 桌面因为 Ubuntu 22.04 和 24.04 的 Mutter 包混装崩溃.提示'Oh no! Something has gone wrong'.

修复指令 
`sudo apt-get install -y --allow-downgrades mutter-common=46.2-1ubuntu0.24.04.16`
