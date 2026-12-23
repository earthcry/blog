### Boot Menu
🔑 核心步骤：解决 Surface 引导霸权
#efibootmgr

方案一：在 Windows 中“偷梁换柱”（最推荐）
原理是直接修改 Windows Boot Manager 的路径，让它指向 rEFInd。这样开机固件以为在启动 Windows，实际拉起的是 rEFInd 菜单。
重启进入 Windows，以管理员身份打开命令提示符，执行：
```
bcdedit /set "{bootmgr}" path \EFI\refind\refind_x64.efi
```
\EFI\Microsoft\Boot\bootmgfw.efi

Ubuntu 更新经常会用 GRUB 覆盖引导，建议把 rEFInd 放到 fallback 路径，让固件在找不到原启动项时自动回退到它：
```
sudo mvrefind /boot/efi/EFI/refind /boot/efi/EFI/BOOT
```11
触摸屏在 rEFInd 菜单中基本无效：这是 Surface Go 2 的已知局限，即使开启 enable_touch 也无济于事。请务必连接键盘（或 Type Cover）用方向键操作。不过社区反馈，注释掉 enable_touch，改为启用 enable_mouse，有时能让触屏以鼠标模式工作，可以尝试。

/EFI/refind/config
/etc/grub.d/00 and 40
grub-mkconfig

# Surface GO 2
#surface 
别把“Surface”当统一标准，Laptop、Pro、Go、Ultra定位差异极大——Laptop重均衡与质感，Pro重便携与手写生态，Go重续航与移动性，Ultra重AI算力与形态创新。同一品牌下，它们用的材料、散热、屏幕、甚至主板供电方案都完全不同，必须按使用场景反向锁定系列。

## UEFI
#efi #uefi
唯一的统一可扩展固件接口
- hd boot :
- efi setup boot : 长按volume+/up + 点按power 
- usb disk boot : volume-/down + power 
- usb eth pxe boot : ↑







### 打开 Surface UEFI 菜单
https://learn.microsoft.com/zh-cn/surface/manage-surface-uefi-settings

若要在系统启动期间调整 UEFI 设置，请执行以下操作：
1. 关闭 Surface，然后等待大约 10 秒钟以确保其处于关闭状态。
2. 长按音量 增大 按钮，同时按下并松开 电源 按钮。
3. 当屏幕上显示 Microsoft 或 Surface 徽标时，继续按住调 高音量 按钮，直到出现 UEFI 屏幕。


### 若要从备用启动设备启动，请执行以下操作：

1. 确保 Surface 设备的电源已关闭。
2. 长按降低音量按钮。按下并释放电源按钮。
3. 系统开始从以太网适配器或 USB 存储启动后，释放“ 调低音量 ”按钮。

 !!! warning "注意"
        除了以太网适配器外，还必须将键盘连接到 Surface 设备才能进入预安装环境并导航部署向导。

网络启动对surface 就别想了，太麻烦。

### Grub 引导安装 ISO 文件


grub> set root=(hd0,gpt3)
grub> set isofile=/deepin.iso
grub> loopback loop $isofile
grub> linux (loop)/live/vmlinuz-6.6 boot=live findiso=$isofile
grub> initrd (loop)/live/initrd-6.6
grub> boot




## Surface Go 验机检查项。

自带 U 盘，全程录像。

- 微软账户与设备注册绑定，排除微软账户锁的情况和企业 MDM 锁。
- BIOS UEFI 密码。
- 序列号



###序列号查看

在背板位置。或者在 BIOS 里。 
PowerShell: wmic bios get serialnumber
Serial number: 028418503151
设备ID：
C7B6A3D0-ED04-480F-8292-DBC9EEE4C9DD
产品ID：
00330-63077-44370-AAOEM

### 账户检测

注册账号、注册设备，查看绑定情况。
https://outlook.live.com/mail/
‌官网核验‌：登录 ‌account.microsoft.com/devices‌ 注册该序列号，可查保修与激活记录。

###硬件检测 

电池屏幕

- powercfg /batteryreport
查看电池设计容量与循环次数，低于80%不好。
- MicrosoftSurface.诊断工具包: Surface Diagnostic Toolkit x64 2.235
- hwinfo硬件检测。

###接口键盘笔 

Type C 接口、 SD Card 接口。

###充电器型号 
Surface Go 2	24W	30W	型号 1735 或 1736i。 24W (15 伏 @ 1.6 安培)



没有微软账号也能查 Surface 保修期‌，最直接的办法是打微软官方售后电话，报设备序列号就能查

电话查询‌：拨打微软官方售后热线 ‌400-168-5711‌（服务时间 8:00–22:00），提供 Surface 序列号，客服会直接告诉你保修状态。 也可以试试总机 400-820-3800 或免费电话 800-820-3800。
‌官网查询‌：去 account.microsoft.com/devices 查看保修状态，但设备需先注册到账号里。没账号时，可现场注册一个，或选“注册设备”把序列号绑上去，之后就能看到保修覆盖日期了。
‌序列号在哪找‌：设备背面或底部一般印有；也可开机进“设置 > 系统 > 关于”查看，或在 Surface 应用里找。‌‌
保修期通常从购买日起算，中国大陆正规渠道销售的 Surface 至少有一年有限保修，具体截止日期以官方查询结果为准


### Install windows
#install windows
下载Windows 10.ISO 
MediaCreationtool

load iso , and install

## Surface Go 2 安装 Ubuntu 20.04 双系统与驱动配置完全指南
#install linux

*在uefi 内开启所有硬件*
*install as user*

### 2.2 关闭 BitLocker 和 Secure Boot 的顺序问题

Surface 设备出厂默认开启“设备加密”，也就是 BitLocker驱动器加密配置工具。很多教程告诉你要关 Secure Boot，但没说顺序，结果一堆人折腾完以后 Windows 直接弹恢复密钥界面，要输入 48 位密钥才能进系统。
正确顺序分三步：先在 Windows 里彻底解密，再关闭 Secure Boot，然后重新启动确认 Windows 正常。
在 Windows 里以管理员身份打开 PowerShell，输入：
```
manage-bde -protectors -get C:
manage-bde -off C:
manage-bde -status C:

```
它会开始解密 C 盘，这个过程需要一段时间。用 manage-bde -status 查看状态，直到 Conversion Status 显示为 Fully Decrypted ，再往下走。如果把 BitLocker 关掉后重启 Windows 出现要求恢复密钥的情况，大概率是只做了“暂停保护”而没真正解密。
注意：BitLocker 未解密时，Ubuntu 的安装器在手动分区里能看到 Windows 分区，但无法读取里面的文件，而且如果你在后面操作中动过 EFI 分区，Windows 很可能直接进不了系统。所以解密和备份永远放在最前面。

输出显示内容到文本[print2txt](../windows/print2txt.md)

### 关闭 Windows 的快速启动

快速启动本质上是把关机变成休眠，会导致双系统切换时磁盘状态不一致，也容易让 Ubuntu 挂载 NTFS 分区时出现风险。在管理员命令行里执行：
```
powercfg /h off

```
页面文件法和休眠文件法确实占了不少空间。

2.2 用磁盘管理腾出 Ubuntu 的空间

Windows 装双系统最常用的方式是用磁盘管理把 C 盘压缩出一块未分配空间。按 Win + X 选择\"磁盘管理\"，右键 C 盘，选\"压缩卷\"，输入要压缩出的空间大小。


2.3 下载镜像和制作启动 U 盘

Ubuntu 20.04 的镜像下载地址很好找，官方 releases 页面有 20.04.6 的 ISO。如果官方下载速度不理想，用国内高校镜像站也可以，比如清华镜像源，路径里选择 20.04.6 目录下的 ubuntu-20.04.6-desktop-amd64.iso ，大概 2.5GB 左右。
制作启动盘我用过 Rufus 和 balenaEtcher，两者都能成功。Rufus 在写入时可能会提示\"将使用 DD 镜像模式写入\"，选 Yes 就好。如果 U 盘无法引导，重写一次，换 DD 模式，往往能解决。
最好准备一个 USB Hub 和一个 USB 有线键盘。

2.4 Surface UEFI 设置：关 Secure Boot、开 USB 启动

Surface Go 2 进入 UEFI 有几种方式：
在 Windows 下执行 
```shutdown /r /fw /t 0 ```
，或者关机后按住\"音量加号\"不放，再按一下电源键。进入 UEFI 后，重点改两处：
Security -> Secure Boot -> 设为 Disabled
Boot configuration -> 确保 USB 启动是开启状态
关掉 Secure Boot 是为了避免第三方内核签名问题。linux-surface 内核虽然也提供 Secure Boot 的 MOK 方案，


3. 双系统安装实操：分区方案和引导修复

3.1 Live 环境确认磁盘信息
U 盘启动后，选择\"试用 Ubuntu\"，先进入 Live 桌面。按 Ctrl + Alt + T 打开终端，执行：
```
lsblk -f
```
这个命令会显示所有磁盘和分区。重点看：
有没有一个 fat32 格式、挂载点写着 EFI 的小分区（一般在 100MB 到 512MB 之间）。
你的磁盘是 /dev/nvme0n1 还是 /dev/mmcblk0 。
Windows 的 C 盘是哪个分区，不要搞错。

再执行：
```
lspci -nnk | grep -iA3 network
```
可以提前看一眼无线网卡型号和驱动状态。如果你的 WiFi 芯片是 Qualcomm Atheros QCA6174，那属于正常情况，后文会专门处理。

3.2 手动分区方案：极简且不容易翻车

进入安装界面后，在\"安装类型\"里选择\"其他选项\"。我强烈建议不要选\"与 Windows 共存\"，因为安装器自动分区时可能把 /boot 分区搞得很小，或者在双系统引导上产生歧义。
手动分区的核心原则是：
找到已有的 EFI 分区，把它挂载为 /boot/efi ， 千万不要格式化 。
在 Windows 压缩出的空闲区域里，把剩余空间新建为 ext4，挂载到 / 。
如果内存只有 4GB，建议再建一个 4GB swap 分区；如果内存 8GB 且不打算休眠，也可以跳过。

，关键是找到 fat32 的 EFI 分区，其他照做。
手动分区时，选择空闲空间，点\"+\"，大小填给根分区的容量，类型选\"主分区\"，用于\"Ext4 日志文件系统\"，挂载点选\"/\"。swap 分区则在类型里选\"交换空间\"。最后一步要看清楚底部\"安装启动引导器的设备\"下拉框，选择整块磁盘，例如 /dev/nvme0n1 或 /dev/mmcblk0 ，而不是选某个分区。这样 GRUB 才能装到磁盘的 UEFI 引导路径上。

3.3 安装过程中容易卡住的几个点


第一个坑是 Type Cover 在安装界面里完全没反应。这种情况下只能靠外接 USB 键盘。如果外接键盘也没反应，检查 USB 口是否插在 Surface Connect 旁边那个 USB-C 口，或者换个 USB Hub。
第二个坑是安装器在检测到空闲分区时，默认创建的分区方案可能占用整个磁盘，导致 Windows 分区被覆盖。所以一定要在\"其他选项\"里手动选，确认根分区落在之前压缩出来的空闲空间上，而不是 Windows 的 C 盘。
第三个坑是如果你强行给 /boot 单独挂载一个小分区，后续 linux-surface 内核升级时容易因为 /boot 空间不足失败。我的建议是不单独分 /boot，而是让安装器把 /boot 放在 / 分区内部，省心很多。

3.4 首次重启、GRUB 引导和时间同步

安装完成后重启，如果一切顺利，应该能看到 GRUB 菜单。要是直接进了 Windows，不要慌，多半是 UEFI 把 Windows Boot Manager 排在了前面。重启时按住\"音量加号\"进 UEFI，在 Boot configuration 里把 ubuntu 调到第一项，或者找到 UEFI 启动菜单临时选择 Ubuntu。
进 Ubuntu 后，先打开终端更新引导：
```
sudo apt update
sudo update-grub
```
GRUB 会自动探测到 Windows 并把它加进菜单。如果探测不到，可以安装 os-prober 再试：\
```
sudo apt install os-prober
sudo os-prober
sudo update-grub
```
双系统最容易碰到的一个小问题是 Windows 和 Ubuntu 时间相差 8 小时。原因是 Windows 默认把 BIOS 时间当本地时间，Linux 默认当 UTC 时间。解决方法是让 Linux 使用本地时间：
```
sudo timedatectl set-local-rtc 1 --adjust-system-clock
```
执行完再进 Windows 看时间就正常了。

4 驱动配置：无线、触控、音频、摄像头一次说清

4.1 先换内核：linux-surface 才是核心中的核心

很多人在装完 Ubuntu 后，发现 Type Cover 时好时坏、触摸屏完全没反应，就到处找 Surface 专用驱动。其实大部分问题的根源是内核不支持 Surface 硬件。社区维护的 linux-surface 内核把大量补丁都整合进去了，装完之后很多硬件问题会一次性解决。
在 Ubuntu 20.04 上，安装 linux-surface 内核可以走 PPA：

```
sudo apt install software-properties-common
sudo add-apt-repository ppa:linux-surface/ppa
sudo apt update
sudo apt install linux-surface-secureboot-mok
sudo apt install linux-image-surface linux-headers-surface iptsd libwacom-surface
sudo update-grub
sudo reboot


```

重启后执行：
```uname -a```
看到内核版本里带有 -surface 字样，就说明换成功了。之后 Type Cover 的触控板、触摸屏、触控笔、自动旋转等都会有明显改善。这也解释了为什么前面安装系统时不让你折腾单个驱动，因为顺序反了会做很多无用功。

4.2 WiFi 和蓝牙：QCA6174 的常见坑

Surface Go 2 的无线网卡通常是 Qualcomm Atheros QCA6174，需要 ath10k 驱动和对应固件。如果你刚装完 Ubuntu 发现无线图标都看不到，先检查硬件识别情况：
```lspci -nnk | grep -iA3 network```

输出里应该能看到 QCA6174，并显示\"Kernel driver in use: ath10k_pci\"。如果驱动没有加载，先安装固件包：
```
sudo apt update
sudo apt install linux-firmware
sudo reboot
```
如果驱动和固件都在，但 WiFi 信号弱、频繁断连，通常和电源管理有关。NetworkManager 默认可能会对无线网卡做省电，这对平板类设备尤其不友好。可以关掉：

可以关掉：

sudo mkdir -p /etc/NetworkManager/conf.d
sudo tee /etc/NetworkManager/conf.d/wifi-powersave.conf \u003C\u003C'EOF'\n[connection]\nwifi.powersave = 2\nEOF
sudo systemctl restart NetworkManager
wifi.powersave = 2 表示禁用 Wi-Fi 省电，让网卡保持全速连接。在续航上会有一些代价，但稳定性比那一点电值钱得多。
蓝牙方面，QCA6174 的蓝牙通常是同一个芯片通过 USB 通道提供，一般装完 linux-firmware 就能用。验证蓝牙状态可以执行：
bluetoothctl
power on
scan on
如果蓝牙设备一直无法搜索到，先确认是不是被 rfkill 禁用了：
rfkill list
看到 Soft blocked 或 Hard blocked 就执行 rfkill unblock bluetooth 。

4.3 触摸屏和触控笔：iptsd 和 libwacom-surface 的配合

Surface Go 2 的触摸屏不是通过最简单的 USB HID 协议直接工作，它需要 Intel Precise Touch 相关补丁。安装 linux-surface 内核时我们装上了 iptsd 和 libwacom-surface ，这两个包负责把触摸屏和触控笔事件转成标准的 Linux 输入设备。
装好后，先用 xinput 确认设备是不是被识别到了：xinput list
正常时你会看到类似 Surface Type Cover 、 Surface Touchscreen 这样的设备。如果看到触摸屏设备，但触控笔没有压感，可以检查 iptsd 服务：
journalctl --user -u iptsd -b
如果日志里有错误，最常见的是内核版本和 iptsd 版本不匹配。这时候回到 linux-surface PPA，把它升级到最新版本：
sudo apt update
sudo apt upgrade
sudo reboot
另外，GNOME 桌面默认对触控笔的压感支持还可以，但如果你用的是 KDE 或其它桌面，记得在系统设置里看一下 Wacom 设备是否被识别。 libwacom-surface 这个包有一层很重要的作用：它把 Surface 触控笔识别为符合 Wacom 协议的设备，很多绘制软件依赖这个识别结果。

4.4 音频：从无声到出声的三种排查

Surface Go 2 使用 Intel 平台的音频方案，在 Ubuntu 20.04 里很可能遇到\"一个声卡都没显示\"的情况。先执行：
aplay -l
如果没有输出设备，大概率是缺少 Sound Open Firmware。
sudo apt update
sudo apt install sof-firmware alsa-ucm-conf
sudo reboot
如果重启后仍然无声，问题可能出在内核选择音频 DSP 驱动的策略上。Intel 音频驱动有两个方向：传统 HDA 和 SOF。可以通过 /etc/modprobe.d/ 下的文件强制指定：
sudo nano /etc/modprobe.d/soundfix.conf\
写入：
options snd-intel-dspcfg dsp_driver=1
然后更新内核参数并重启：
sudo update-initramfs -u
sudo reboot
dsp_driver=1 代表传统 HDA 驱动， dsp_driver=3 代表 SOF 驱动。不同固件版本下，Surface Go 2 可能需要试不同值。一般是先试 1，不行改 3。改完后用 aplay -l 再看看声卡是否出现。
还有个容易被忽略的点：Ubuntu 桌面默认音频输出设备可能没选中正确的声卡。打开音量设置，或安装 pavucontrol ：
sudo apt install pavucontrol
在\"输出设备\"标签页里切换一下扬声器/耳机，看看声音是否出来。

4.5 摄像头、亮度与自动旋转

摄像头在 Surface Go 2 上相对佛系。先看设备是否被内核识别：
lsusb
dmesg | grep -i uvc
如果有 UVC Camera 相关输出，就可以用 cheese 或浏览器直接测摄像头。要是完全没输出，先确认 Windows 内已经把 Surface 固件升级到最新，再去装 linux-surface 内核。有些摄像头固件需要由 Windows 侧的 Surface 驱动更新，Linux 本身无法主动升级固件。
亮度控制一般是 Intel 平台的标准背光接口，装完 linux-surface 内核后，FN 亮度快捷键大多可用。如果快捷键没反应，可以安装 brightnessctl 手动调：
sudo apt install brightnessctl
brightnessctl set +10%
brightnessctl set 50%
自动旋转依赖 iio-sensor-proxy 。安装它：
sudo apt install iio-sensor-proxy
然后在终端运行：
monitor-sensor
转动屏幕时应该能看到加速度传感器的输出。如果完全没输出，多半是内核缺少 hid-sensor-hub 相关补丁，这在 linux-surface 内核里已经包含。GNOME 桌面在识别到传感器后，会自动开启平板模式的屏幕旋转，不用额外安装太多东西。

5 从\"能开机\"到\"适合开发\"：内存、存储、电源与开发环境\n

5.1 开发环境速建：一条命令装齐基础工具
驱动稳定之后，这台机器才算真正变成开发本。先装最基础的工具链：


工具链：\n\nsudo apt update\nsudo apt install build-essential git curl wget vim htop cmake net-tools python3-pip\n1\n2\n编辑器我用 VS Code 比较多，直接装 deb 包：\n\nsudo snap install code --classic\n1\n如果你不想用 Snap 版本，也可以去微软官网下载 .deb 包，用 sudo apt install ./code_*.deb 安装。对于 64GB 用户，我建议能不用 Snap 就不用 Snap，因为 Snap 的运行库会额外占很多空间。\n\nDocker 是不少开发场景的刚需。安装命令：\n\ncurl -fsSL https://get.docker.com | sudo sh\nsudo usermod -aG docker $USER\n1\n2\n执行完后注销重新登录，当前用户就能直接执行 docker 命令了。\n\n如果你的目标是 ROS Noetic，建议按官方文档操作，核心是添加 ROS 软件源，然后：\n\nsudo apt install ros-noetic-desktop\necho \"source /opt/ros/noetic/setup.bash\" >> ~/.bashrc\nsource ~/.bashrc\n1\n2\n3\nUbuntu 20.04 是 ROS Noetic 官方支持的版本，这也是我坚持不换 22.04 的另一个原因。\n\n

5.2 存储优化：64GB eMMC 用户如何活下来

64GB 版本装完 Ubuntu 20.04 桌面后，可用空间很容易只剩 20GB 左右。对轻量开发来说其实够用，但要注意几个占空间大户：\n\n一个是 journald 日志。长时间运行后 /var/log/journal 可能吃好几 GB。可以设置日志上限：\n\nsudo journalctl --vacuum-size=100M\n1\n想永久限制也行，编辑 /etc/systemd/journald.conf ，把 SystemMaxUse 改成 200M，然后重启 systemd-journald 。\n\n另一个是 Snap 的缓存和旧版本。 snap list 可以看到所有 Snap 包，如果确认不需要 Snap，可以严格一点：\n\nsudo apt purge snapd\n1\n这会连带移除 Ubuntu 软件商店，也会让部分默认应用失效。对 64GB 用户而言，我的经验是：开发工具尽量用 apt 或者官方 tar 包，IDE 用 VS Code 的 deb 或者源码包，浏览器用 Firefox 的 .tar.bz2 或 deb 版本，保持系统干净。\n\n

5.3 电源与睡眠：别迷信 S3 深度睡眠

Surface Go 2 在 Windows 上用的是 Modern Standby，也就是 S0ix 待机，并不是传统笔记本的 S3 睡眠。Linux 里面对应的是 s2idle 。\n\n检查当前支持情况：\n\ncat /sys/power/mem_sleep\n1\n看到 s2idle 是正常现象，不要看到 deep 不存在就觉得系统不完整。在 Surface 系列上强行加 mem_sleep_default=deep 参数，很可能导致合盖后直接睡死，按任何键都醒不过来，只能长按电源强制重启。\n\n我建议的做法是：\n\n更新 linux-surface 内核后再谈睡眠，老内核的 s2idle 状态确实容易异常耗电。\n合盖前把 WiFi、蓝牙都停掉？不需要这么极端，但可以关闭后台编译任务。\n如果长时间不打算用，最好直接关机，而不是合盖待机。\n电池信息可以通过 upower 查看：\n\nupower -i /org/freedesktop/UPower/devices/battery_BAT0\n1\nSurface Go 2 的电池管理在 Linux 下可以用，但不要指望和 Windows 的电源策略完全一样。我是把它当作\"不插电能用一下午的终端机\"来用的，重度编译仍然要插电。\n\n

5.4 快照：折腾内核前最重要的自救手段

后面你肯定会遇到升级内核、调整 GRUB 参数、装某个驱动实验等情况。强烈建议在系统稳定之后先做个快照。\n\ntimeshift 是 Ubuntu 下比较方便的系统快照工具：\n\nsudo apt install timeshift\nsudo timeshift --create --comments \"after install linux-surface\" --tags D\n1\n2\n如果你把根分区放在了 ext4 分区上，timeshift 可以生成 rsync 快照，占用不大，但是能在系统崩溃时把你拉回来。Surface Go 2 这类小众设备最怕的不是坏驱动，而是没有后悔药。\n\n6. 一周实测踩坑记录：从引导丢失到内核升级翻车\n6.1 排错表：遇到问题先按这个顺序查


症状\t可能原因\t处理办法\nU 盘无法引导\tU 盘写入模式不对/接口兼容性\t用 Rufus 的 DD 模式重写，换另一个 USB 口\nType Cover 在安装时没反应\t官方内核缺少 Surface 键鼠补丁\t用外接 USB 键盘先完成安装，装完 linux-surface\n系统开机黑屏\t内核参数或 GRUB 安装位置问题\t在 GRUB 菜单按 e 临时加 nomodeset ，进系统后修正

WiFi 搜不到或频繁掉线\tQCA6174 固件缺失/电源管理\t安装 linux-firmware，关掉 NetworkManager 省电\n触摸屏能点但笔不流畅\t缺少 iptsd 或版本不匹配\t确认已安装 linux-surface 内核，升级 iptsd\n完全没声音\tSOF 固件缺失或 DSP 驱动选择错误\t安装 sof-firmware，试 dsp_driver=1 或 3\n合盖睡眠后电量狂掉\tModern Standby 下设备没有真正休眠\t更新 linux-surface 内核，避免追加 deep 参数\nWindows 更新后 GRUB 丢失\tWindows 更新覆盖了 UEFI 启动项\t进 UEFI 手动选 ubuntu，或使用 boot-repair\nWindows 和 Ubuntu 时间差 8 小时\tRTC 时间基准不一致\ttimedatectl set-local-rtc 1 --adjust-system-clock\n摄像头黑屏\t固件未更新或 uvcvideo 未被触发\t回 Windows 更新 Surface 固件，再试 linux-surface 内核






这张表基本覆盖了我一个月内遇到的所有大问题。其中频率最高的是 WiFi 掉线和触摸屏不顺畅，两个都是驱动或固件问题，不是硬件毛病。\n\n6.2 几个令我印象深刻的现场\n第一次装完系统，我兴冲冲地准备联网，结果 WiFi 列表一片空白。 lspci 能看到 QCA6174，但 dmesg | grep ath10k 显示 firmware 加载失败。后来发现 20.04 版的 linux-firmware 包版本比较老，更新一遍就恢复了。所以如果你的情况和这个一样，别急着换网卡驱动，先更新固件。\n\n还有一次我手贱在 /etc/default/grub 里加了 mem_sleep_default=deep ，想试试能不能让合盖睡眠更省电。结果合盖不到半小时，再打开屏幕全黑，按什么都没反应，最后只能长按电源键 20 秒强制重启。后来查了内核文档才知道 Surface Go 2 在 Linux 下默认只支持 s2idle，强行用 deep 就是自杀式配置。\n\n最后再说一个被很多教程忽略的点：Windows 更新有可能会把 UEFI 启动顺序改回去，导致开机直接进 Windows。这不是 Surface Go 2 特有的问题，是双系统机器的通病。解决方式不是每次重装系统，而是进 UEFI 把 ubuntu 启动项调到第一项，或者在 Ubuntu 里执行 sudo update-grub 后重启。\n\n6.3 我现在的使用习惯\n折腾这一圈之后，我基本固定成下面这套流程：\n\nWindows 保留 30GB，专门用于 Surface 固件升级和偶尔的文档处理。\nUbuntu 的根分区保留 50GB 以上，所有代码和项目放在里面。\n每次升级内核或系统大版本前，用 timeshift 做一个快照。\n不在 Ubuntu 里折腾 Big Sur/Hackintosh 那种高风险操作，Surface Go 2 不是拿来跑黑苹果的。\n这台机器现在对我来说就是一台随时随地打开终端、跑 ROS 节点、写 Python/Shell、偶尔远程回台式机干重活的移动开发终端。它的性能上限不高，但足够轻、足够安静，配合 Ubuntu 20.04 的稳定和 linux-surface 内核的硬件支持，比刚买回来时那个只能开浏览器的 Windows 平板强太多了。\n\n如果你想照着做，我的最后一条建议是：别一次性把所有优化都做完，先让我上面这些关键步骤跑通，用上两天，再根据自己实际需求去加东西。Surface 设备在 Linux 下的生态已经比以前成熟很多，但最稳妥的办法仍然是\"小步快跑，随时回滚\"。\n\n双系统安装Ubuntu 20.04Surface Go 2\n发布于2026-09-14\n著作权归作者所有.











