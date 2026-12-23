

## GRUB2 官网
 https://www.gnu.org/software/grub/‌
vi 00 and 40 file 
grub-mkconfig


#grub
国内镜像站 GNU 目录下载。


### Install grub2 on Windows 
在 Windows 环境下，无法直接通过原生命令行（CMD/PowerShell）安装原生的 GRUB2。GRUB2是专为 Linux/Unix 设计的引导加载程序。若需在 Windows 上实现 GRUB2 引导功能（通常用于多系统引导或硬盘安装 Linux），必须借助第三方工具将 GRUB2 封装为 Windows 可执行文件或通过模拟环境运行。

WSL2（Windows Subsystem for Linux 2）虽然提供了完整的 Linux 内核兼容性，但在涉及底层硬件控制、引导加载程序（如 GRUB2）安装及特定系统级操作时存在显著局限。
WSL2 局限	WSL2 虽可安装 grub-pc 包，但无法直接操作物理硬盘的 MBR/EFI 来引导宿主机 Windows。	sudo apt install grub-pc (仅用于学习语法)	1

若您的目标是安装 GRUB2 以引导物理机，请放弃在 WSL2中尝试，直接使用 Linux Live USB是唯一可靠方案。若用于应用开发，请将代码存放在 WSL2 原生文件系统（ext4）中以获得最佳性能，并注意网络防火墙配置 
总结建议
### 方案一：使用 (WSL2 + easybcd/easyuefi) | bootice1.3.4.0
windows环境方案

### 方案二：使用LiveCD 修复/安装（间接方式）
Linux 环境方案
若目的是修复双系统引导或正式安装 GRUB2 到 EFI 分区，通常需要在 Linux 环境中执行命令，Windows 仅作为宿主。

场景	操作流程	核心命令 (Linux 环境)	来源依据
双系统修复	1. 制作 Ubuntu/Fedora LiveUSB
2. 启动进入 Live 环境
3. 挂载原系统分区并 chroot
4. 重装 GRUB2 到 EFI 或 MBR	mount /dev/sdXn /mnt
grub-install --target=x86_64-efi
update-grub	15

LiveCD 修复 GRUB2 的标准脚本流程：
```
#!/bin/bash
#假设 /dev/sda1 是 Linux 根分区，/dev/sda2 是 EFI 分区
#1. 挂载根分区
mount /dev/sda1 /mnt
#2. 挂载必要的虚拟文件系统
mount --bind /dev /mnt/dev
mount --bind /proc /mnt/proc
mount --bind /sys /mnt/sys
#3. 如果是 UEFI 系统，挂载 EFI 分区
mount /dev/sda2 /mnt/boot/efi
#4. 切换根环境
chroot /mnt
#5. 重新安装 GRUB2
#/BIOS 模式:
grub-install /dev/sda
#/UEFI 模式:
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB
#6. 生成配置文件
update-grub
#7. 退出并重启
exit
reboot
```


### 分区引导 Grub2 安装
#grub2install#grub2win

Grub2安装生成的路径及文件结构
- 启动菜单: /boot/grub/grub.cfg       手动添加
- 启动模块: /boot/grub/x86_64-efi或i386-pc/i386-efi    
- 启动模式文件: /efi/boot/grubx64.efi或grubia32.efi       （若MBR则无）

小知识：
1、    MBR硬盘在grub2安装过程会向主引导记录写入启动程序，所以第一分区前要预留足够的空闲空间（10M），否则会提示“无法写入”等错误。
2、    GPT(UEFI)硬盘默认启动esp分区中的/efi/boot/bootx64.efi或bootia32.efi。

Install：
1. copy
2. grub-install 程序构建
wmic diskdrive list brief 
MBR:
```grub-install.exe --target=i386-pc --boot-directory=w:\boot  \\.\PHYSICALDRIVE0```
UEFI32:
```grub-install.exe --target=i386-efi --efi-directory=w: --boot-directory=w:\boot --removable```
UEFI64:
```grub-install.exe --target=x86_64-efi  --efi-directory=w: --boot-directory=w:\boot  --removable```

## CSDN' s Grub2 教程


### GRUB2安装指南：从MBR到UEFI的完整引导修复与配置

2 核心概念解析：MBR、UEFI与GRUB2的前世今生

2.1 MBR与BIOS：传统的“老搭档”

MBR，全称主引导记录（Master Boot Record），这是一个存在于硬盘最开头（第一个扇区，512字节）的特殊区域。你可以把它想象成一本放在图书馆入口处的总目录，这本目录非常小，只能写下很少的信息。MBR里主要包含两部分：一段小程序（称为引导代码）和一张分区表。BIOS（基本输入输出系统）是主板上的固件，它启动后，会直接去读取硬盘的第一个扇区，也就是MBR，并执行其中的引导代码。这套流程已经沿用了数十年。

MBR方案有几个关键限制，直接影响我们的操作：
- 引导代码空间极小 ：只有440字节（剩余空间用于磁盘签名和分区表）。这么小的空间根本放不下像GRUB2这样功能复杂的引导程序。因此，GRUB2在MBR上的安装是“分阶段”的。MBR里只安装一个非常小的“第一阶段”引导程序（stage1），它的唯一任务就是去加载位于硬盘特定位置的“第1.5阶段”或“第二阶段”的核心模块。
- 分区表限制 ：MBR分区表最多只能支持4个主分区，或者3个主分区加1个扩展分区（扩展分区内可再分逻辑分区）。单个分区最大支持2TB。如果你的硬盘超过2TB，MBR就无法管理全部空间。
- 依赖磁盘几何结构 ：早期的引导代码需要知道磁头、柱面等信息，在现代硬盘上这已经是个过时的概念，有时会带来兼容性问题。

在MBR模式下安装GRUB2，我们通常说的“安装到/dev/sda”，指的就是把GRUB2的第一阶段写入这块硬盘的MBR区域。

2.2 UEFI与GPT：现代的“新标准”


为了克服MBR/BIOS的种种限制，UEFI（统一可扩展固件接口）和GPT（GUID分区表）应运而生。UEFI不仅仅是BIOS的替代品，它更像一个微型的操作系统。
- UEFI固件 ：它本身具备文件系统驱动能力（通常支持FAT32），可以直接读取硬盘特定分区里的文件。这意味着引导程序可以是一个存放在普通分区里的普通文件，不再需要挤在硬盘开头的几百个字节里。
- GPT分区表 ：它完全摒弃了MBR的结构，分区信息存储在硬盘开头和结尾的多个扇区中，更加安全可靠。它几乎无限制地支持分区数量（通常128个起步），并且支持超过2TB的巨型硬盘。
    - GPT 是 GUID 分区表，用 64 位 LBA 寻址，磁盘首尾各存一份分区表‌。它是 UEFI 规范的一部分，用来替代 MBR。
    - 容错‌：MBR 分区表仅一份，GPT 双份 + 校验。
‌隐藏分区‌：装系统时自动生成的 EFI、MSR 分区不要删。GPT 可创建多个主分区。
    -  Linux 下查看与操作: parted /dev/sda print，输出会显示 GPT: present。fdisk 老版本对 GPT 支持有限，
    - 故障恢复‌：若 GPT 主表损坏，可用 gdisk 从备份表恢复；若双表损坏，需扫描分区起始扇区重建，避免格式化 。
- ESP分区 ：这是UEFI启动的关键。ESP（EFI系统分区）是一个格式化为FAT32的小分区（通常100MB-550MB），里面存放着各种操作系统的引导加载器文件。UEFI固件开机后，会扫描所有硬盘上的ESP分区，并按照预设顺序或用户选择，加载其中的 .efi 可执行文件。

在UEFI模式下安装GRUB2，我们不再是向硬盘的“开头扇区”写入数据，而是将GRUB2的EFI可执行文件（通常是 grubx64.efi 或 grubia32.efi ）及其模块，复制到ESP分区的一个特定目录（例如 EFI/ubuntu/ ）下，并在UEFI的启动管理器中创建一个指向它的启动项。

2.3 GRUB2：新一代的引导加载器

GRUB2是GRUB（Grand Unified Bootloader）的重大革新版本，它模块化、可脚本化，功能强大。
- 模块化设计 ：GRUB2的核心很小，大部分功能（如文件系统支持、加密解密、图形界面）都以模块形式存在，按需加载。这解决了MBR空间不足的问题，也使得UEFI下的引导文件保持精简。
- 配置文件 ：GRUB2的主要配置文件是 /boot/grub/grub.cfg 。 但重要提示：这个文件通常不建议也不应该直接手动编辑！ 它是由 grub-mkconfig （或 update-grub ）命令根据 /etc/default/grub 和 /etc/grub.d/ 目录下的脚本自动生成的。我们定制启动菜单，主要是修改 /etc/default/grub 和 /etc/grub.d/ 里的文件。
- 多系统引导 ：GRUB2能够探测硬盘上安装的Windows、Linux等多个系统，并自动生成启动菜单，这是它最常用的功能之一。
!!! info " 简单总结："
    理解这三者的关系，是成功安装和修复GRUB2的前提。 
    - BIOS找MBR，
    - UEFI找ESP分区里的.efi文件。

    GRUB2需要根据不同的“寻找方式”，把自己放在正确的位置。

3 安装前的关键准备：环境、工具与心态

3.1 确定你的启动模式

!!! info " sum"
    - Windows :  msinfo32     /win+r 查看 BIOS模式
    - Linux : 
        - sudo parted -l   /look partiton table. gpt | msdos
        - ls /sys/firmware/efi

这是第一步，也是最重要的一步。方法有很多：
- 方法一：查看系统信息（如果当前系统能启动）
    - Linux ：终端执行 ls /sys/firmware/efi 。如果该目录存在，则为UEFI启动；不存在，则为传统BIOS启动。
    - Windows ：按 Win + R ，输入 msinfo32 并回车。在“系统信息”窗口中，查看“BIOS模式”。显示为“UEFI”则为UEFI启动，显示为“传统”则为BIOS启动。
- 方法二：查看分区表（使用Live环境） 使用Ubuntu安装U盘或任何Linux Live CD/USB启动电脑，打开终端。
    - 使用 sudo fdisk -l 或更清晰的 sudo parted -l 命令列出磁盘。lsblk
    - 查看你的系统硬盘（通常是 sda 或 nvme0n1 ）。如果“分区表”类型显示为 gpt ，那么这台电脑 通常 配置为UEFI启动（虽然理论上GPT分区也可以用于BIOS启动，但99%的情况是配对的）。如果显示为 msdos ，那就是MBR分区表，对应传统BIOS启动。

!!! info "ls disk"
    lsblk -f : device name , uuid and size 
        cat /etc/fstab : mounted uuid and devices dir.
    df -Th : virtual mount dir
    parted -l : start end, partiton table, file system type
    find /boot -name 'grub.cfg' 

3.2 准备一个“救命”的Live环境\n永远不要在唯一的、正在运行的系统上直接操作其引导器，尤其是新手。你需要一个“外部工作台”。live.iso ventoy.usb

3.3 识别你的硬盘和分区\n在Live环境中，打开终端，使用 lsblk -f 或 sudo blkid 命令。这个命令会以树状结构清晰地列出所有磁盘和分区，并显示它们的文件系统类型、标签和UUID。

*记下关键信息：root part, esp part, uuid* camera
- 你的系统根分区（ / ）是哪个？例如 sda2 。
- 如果是UEFI启动，ESP分区是哪个？通常是第一个FAT32分区，例如 sda1 ，它可能被挂载在 /boot/efi 。
- 各个分区的UUID，这在编辑GRUB配置时比设备名（如 sda1 ）更可靠，因为设备名有时会变动。

3.4 心态准备：理解风险与备份

操作引导记录有风险，可能导致需要重装系统才能恢复。但只要你严格按照步骤，并在关键步骤前“确认再确认”，风险是可控的。
- 备份重要数据 ：这是铁律。确保个人文件已备份到云端或另一块物理硬盘。
- 记录原始状态 ：在操作前，可以拍下 lsblk -f 和 sudo fdisk -l 的输出。如果出了问题，这些信息对寻求帮助至关重要。
- 一次只做一个改动 ：不要同时尝试多个修复方法。改完一个地方，测试一次，这样出了问题才知道是哪一步导致的。


4 实战操作：在MBR/BIOS系统上安装GRUB2

假设我们已通过Live环境启动，并确认当前电脑是传统BIOS启动，硬盘为MBR分区表。现在需要将GRUB2安装到硬盘的MBR，或者修复已有的GRUB2。

4.1 挂载根分区与必要目录

GRUB2安装需要访问目标系统的根文件系统，因为它的核心模块和配置文件都存放在那里。
1. 首先，根据之前 lsblk -f 的结果，找到你的系统根分区（例如 /dev/sda2 ）。
2. 创建一个挂载点并挂载它：
```
sudo mkdir /mnt/target
sudo mount /dev/sda2 /mnt/target

```
3. 对于某些系统，如果 /boot 是独立分区，也需要挂载。同样，先确认 /boot 分区（例如 /dev/sda1 ）并挂载到正确位置：
假设 /dev/sda1 是 /boot 分区
```
sudo mount /dev/sda1 /mnt/target/boot

```
4. 还需要绑定挂载虚拟文件系统，这样 chroot 后的环境才能正常工作：
```
sudo mount --bind /dev /mnt/target/dev
sudo mount --bind /dev/pts /mnt/target/dev/pts
sudo mount --bind /proc /mnt/target/proc
sudo mount --bind /sys /mnt/target/sys
sudo mount --bind /run /mnt/target/run  # 如果存在/run目录

```
4.2 切换根环境（chroot）\nchroot （change root）命令能将当前进程的根目录切换到指定位置（这里是 /mnt/target ）。这样，后续的所有命令都像是在目标系统内部执行一样，安装的GRUB2会正确识别目标系统的路径。

```
sudo chroot /mnt/target

```
执行成功后，你的命令行提示符可能会变化，现在你“进入”了你的目标系统。

4.3 安装GRUB2到硬盘MBR
在 chroot 环境中，执行安装命令。这里的关键是指定 目标硬盘 ，而不是分区。
假设你的硬盘是 /dev/sda （整块硬盘）：
```grub-install /dev/sda```
重要 ：是 sda ，不是 sda1 或 sda2 ！ grub-install 需要将第一阶段引导代码写入硬盘的MBR扇区。
如果一切顺利，你会看到类似“Installation finished. No error reported.”的提示。

4.4 生成GRUB2主配置文件
安装完核心引导代码后，需要生成包含所有启动菜单项的配置文件 grub.cfg 。
update-grub
这个命令会：
读取 /etc/default/grub 中的用户设置。
执行 /etc/grub.d/ 目录下的所有脚本（这些脚本会探测Windows、其他Linux系统等）。
将结果合并生成最终的 /boot/grub/grub.cfg 文件。
你会看到输出中列出了它找到的操作系统，例如“Found linux image...”, “Found Windows Boot Manager on...”等。

4.5 退出与重启
1. 退出 chroot 环境：输入 exit 或按 Ctrl+D 。
2. 卸载所有挂载的分区（顺序与挂载时相反）：
```
sudo umount /mnt/target/{run,sys,proc,dev/pts,dev,boot} 2>/dev/null
sudo umount /mnt/target

```
3. 重启电脑，并从硬盘启动。你应该能看到熟悉的GRUB2启动菜单了。
实操心得 ：在MBR系统上，如果 grub-install 失败，常见错误是“cannot find EFI directory”。这几乎可以100%确定你是在BIOS模式下运行Live环境，但却试图安装UEFI版本的GRUB，或者反过来。请回头仔细检查启动模式。


5 实战操作：在UEFI/GPT系统上安装GRUB2

UEFI模式下的安装逻辑与MBR不同，核心是将GRUB2的EFI文件放入ESP分区，并可能配置UEFI固件的启动项。

5.1 挂载关键分区
同样从Live环境开始。
1. 挂载系统根分区（例如 /dev/nvme0n1p2 ）：
```
sudo mount /dev/nvme0n1p2 /mnt/target

```
2. 挂载ESP分区 ：这是UEFI安装独有的、最关键的一步。找到你的ESP分区（通常是第一个FAT32分区，如 /dev/nvme0n1p1 ），并将其挂载到目标系统的 /boot/efi 目录下。 注意 ：这个挂载点目录必须提前创建。
```
sudo mkdir -p /mnt/target/boot/efi  # -p确保父目录存在
sudo mount /dev/nvme0n1p1 /mnt/target/boot/efi

```
3. 同样，如果需要，挂载独立的 /boot 分区，并绑定挂载虚拟文件系统：
```
#如果/boot独立，例如是/dev/nvme0n1p3
#sudo mount /dev/nvme0n1p3 /mnt/target/boot
sudo mount --bind /dev /mnt/target/dev
sudo mount --bind /dev/pts /mnt/target/dev/pts
sudo mount --bind /proc /mnt/target/proc
sudo mount --bind /sys /mnt/target/sys
sudo mount --bind /run /mnt/target/run

```
5.2 切换根环境并安装GRUB2
进入 chroot 环境：
``` sudo chroot /mnt/target ```

在UEFI模式下， grub-install 命令需要额外的参数来指明这是UEFI安装，并指定ESP分区的挂载点。
```
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=UBUNTU


```

- --target=x86_64-efi ：明确指定安装目标为64位UEFI。对于32位UEFI（较罕见），应使用 i386-efi 。
- --efi-directory=/boot/efi ：指定ESP分区的挂载点。GRUB2会将 grubx64.efi 等文件安装到这个目录下的 EFI/UBUNTU/ 子目录中（ UBUNTU 由 --bootloader-id 指定）。
- --bootloader-id=UBUNTU ：这是在UEFI启动菜单中显示的名称，你可以自定义，如 DEBIAN 、 ARCH 等。

5.3 生成配置文件并设置UEFI启动项
1. 同样，生成 grub.cfg ：
```update-grub```
2. 在大多数情况下， grub-install 命令会自动调用 efibootmgr 工具，在UEFI固件的启动顺序中添加一个名为“UBUNTU”的新条目，并指向刚刚安装的 EFI/UBUNTU/grubx64.efi 文件。你可以验证一下：
```efibootmgr -v```
输出中应该能看到一个 BootXXXX* 的条目，其描述是 UBUNTU ，路径是 \\EFI\\UBUNTU\\grubx64.efi 。

5.4 处理Windows双系统引导

如果你安装了Windows， update-grub 通常能自动探测到它并在菜单中添加“Windows Boot Manager”选项。如果未能添加，可以尝试：

1. 确保 os-prober 包已安装： apt install os-prober （在chroot内）。
2. 再次运行 update-grub 。
3. 有时需要手动挂载Windows所在的NTFS分区， os-prober 才能识别。你可以在 chroot 外，Live环境中先挂载Windows分区（例如 sudo mount /dev/nvme0n1p3 /mnt/windows ），但更简单的方法是确保 /etc/default/grub 中有一行 GRUB_DISABLE_OS_PROBER=false （默认通常是注释掉的，取消注释即可），然后在 chroot 内再次 update-grub 。

注意事项 ：UEFI模式下，有时安装成功但重启后依然直接进入Windows，这是因为UEFI固件的启动顺序（Boot Order）中，Windows Boot Manager被排在前面。你需要在开机时按特定键（如F2、F12、Del，因主板而异）进入UEFI设置界面，将“UBUNTU”或“GRUB”的启动项调整到第一位。

6 常见问题排查与修复实录
即使步骤正确，你也可能会遇到各种问题。下面是我遇到过的典型问题及解决方法。

6.1 开机直接进入GRUB Rescue模式
现象 ：屏幕显示 grub rescue> 提示符，并报错如 unknown filesystem 或 no such partition 。 原因 ：GRUB找不到它的核心模块（ grub.cfg 或模块文件）了。这通常是因为分区UUID或路径发生变化（比如你调整过分区），或者GRUB的模块被损坏/丢失。 解决 ：

1. 在 grub rescue> 提示符下，使用 ls 命令列出所有已知的分区，例如 (hd0,msdos1) , (hd0,msdos2) 等。
2. 逐个尝试，找到你的Linux根分区和/boot分区（如果有）。假设 (hd0,msdos2) 是根分区，且文件系统是ext4：

```
grub rescue> set prefix=(hd0,msdos2)/boot/grub
grub rescue> set root=(hd0,msdos2)
grub rescue> insmod normal
grub rescue> normal

```
如果成功，会加载正常的GRUB菜单。进入系统后， 必须 在终端重新运行 sudo update-grub 和 sudo grub-install /dev/sda （或UEFI下的对应命令）来永久修复。

3. 如果连 insmod 都失败，可能需要从Live环境启动，进行完整的GRUB重装（即前面第4或第5章的步骤）。


6.2 “error: can‘t find command ‘linux‘.” 或类似命令未找到
原因 ：GRUB Rescue模式下，可用的命令非常有限。 linux 和 initrd 等命令是 normal 模块的一部分。你需要先加载正确的模块。 解决 ：同上，关键是先 set prefix 和 set root 到正确的分区，然后 insmod normal ，再 normal 。如果 insmod 失败，说明 prefix 路径设置错误，或者该路径下根本没有GRUB模块。

6.3 UEFI安装后，GRUB菜单不显示Windows选项\n原因 ： os-prober 没有探测到Windows，或者UEFI启动模式下，Windows的启动文件路径比较特殊。 解决 ：


1. 在 chroot 环境中，确认 os-prober 已安装并运行：
```
apt update && apt install os-prober
update-grub
```
2. 检查 /etc/default/grub ，确保没有 GRUB_DISABLE_OS_PROBER=true 这一行（如果有，改为 false 或注释掉）。
3. Windows的UEFI启动文件通常位于ESP分区的 EFI/Microsoft/Boot/bootmgfw.efi 。有时 os-prober 需要能访问ESP分区才能找到它。确保在 chroot 并运行 update-grub 时，ESP分区（ /dev/nvme0n1p1 ）已挂载到 /boot/efi 。
4. 如果还是不行，可以尝试手动添加一个菜单项。编辑 /etc/grub.d/40_custom 文件，在末尾添加：
```
menuentry "Windows 10/11" {
    insmod part_gpt
    insmod fat
    insmod chain
    search --fs-uuid --set=root XXXX-XXXX # 这里填写ESP分区的UUID
    chainloader /EFI/Microsoft/Boot/bootmgfw.efi
}

```
然后运行 sudo update-grub 。如何获取ESP分区的UUID？在Live环境中，使用 sudo blkid /dev/nvme0n1p1 查看。

6.4 安装时遇到“grub-install: error: cannot find EFI directory.”\n原因 ：这几乎总是因为“启动模式”和“安装目标”不匹配。

- 场景A：你在UEFI启动的Live环境中，却试图将GRUB安装到MBR磁盘（ /dev/sda ），而没有指定 --target 和 --efi-directory 。
- 场景B：你在BIOS启动的Live环境中，却试图以UEFI方式安装GRUB（使用了 --target=x86_64-efi ）。 解决 ：回到第3.1步，百分百确认你当前Live环境的启动模式，并选择对应的安装命令。一个简单的记忆方法： 在UEFI模式下，安装命令必须包含 --efi-directory ；在BIOS模式下，绝对不要加这个参数。


6.5 GRUB菜单美化与默认启动项设置\n这不是故障，但能极大提升体验。

- 修改默认启动项和等待时间 ：编辑 /etc/default/grub 文件。
```
GRUB_DEFAULT=0  # 0表示默认选中第一个菜单项，也可以设为"saved"记住上次选择
GRUB_TIMEOUT=5  # 菜单等待时间，单位秒。设为-1则一直等待。
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash" # 内核启动参数，安静模式带开机动画
GRUB_CMDLINE_LINUX="" # 额外的内核参数

```
修改后，务必运行 sudo update-grub 使更改生效。

- 更换主题 ：GRUB2支持主题。你可以安装例如 grub2-themes 包（不同发行版名称可能不同），或者从社区下载主题包，将文件放到 /boot/grub/themes/ 目录下，然后在 /etc/default/grub 中设置 GRUB_THEME=\"/boot/grub/themes/主题名/theme.txt\" ，再 update-grub 。


7 高级话题：Secure Boot与GRUB2

现代UEFI电脑通常启用Secure Boot（安全启动）。这是一项安全功能，要求所有被加载的EFI程序（如引导加载器、内核）必须经过数字签名。这对GRUB2的安装可能带来影响。
- 大多数主流发行版（如Ubuntu, Fedora） ：它们的GRUB2和内核已经由发行版厂商进行了签名，能够与主流硬件厂商的密钥兼容。在启用Secure Boot的情况下，安装过程通常会自动处理签名问题，你可以像前面章节一样正常安装和使用。
- 自定义内核或驱动 ：如果你自己编译了内核，或者安装了未签名的内核模块（如某些显卡驱动），Secure Boot可能会阻止系统启动。此时你有几个选择：
    1. 进入UEFI设置暂时关闭Secure Boot 。这是最简单的方法，但会降低安全性。
    2. 使用已签名的引导加载器（如shim）来引导未签名的内核 。有些发行版提供了 shim-signed 包，它是一个由微软签名的、很小的引导程序，它可以引导一个由发行版签名的GRUB2，再由这个GRUB2去引导你未签名的内核。配置相对复杂。
    3. 自己为内核和模块签名 。这需要你拥有一个在UEFI中注册的密钥，过程非常繁琐，仅适用于高级用户或特定企业环境。

对于新手，如果你的电脑启用了Secure Boot，而你在安装标准发行版时遇到引导问题，首先尝试在UEFI设置中 关闭Secure Boot ，完成系统安装和GRUB配置后，再尝试重新打开，看系统能否正常启动。很多社区版的驱动问题都可以通过这种方式规避。




---

### MBR/UEFI上安装GRUB2（小白/新手教程）
二、Grub2安装生成的路径及文件结构

- /boot/grub/grub.cfg   启动菜单（必须，且手动添加）
- /boot/grub/x86_64-efi或i386-pc或i386-efi   启动模块（必须）
- /efi/boot/grubx64.efi或grubia32.efi    UEFI启动模式文件（必须，若MBR则无）


小知识：
1、    MBR硬盘在grub2安装过程会向主引导记录写入启动程序，所以第一分区前要预留足够的空闲空间（10M），否则会提示“无法写入”等错误。
2、    GPT(UEFI)硬盘默认启动esp分区中的/efi/boot/bootx64.efi或bootia32.efi。


#### 三、Grub2的两种安装方式

在linux或windows都有效，可能在命令方面有些细微变化\n先用DiskGenius对要安装grub2的磁盘或U盘进行分区\n官方下载对应的版本，解压并cmd进入grub2目录

- [ ] 第一种方式---直接安装法

MBR：
```
wmic diskdrive list brief 
```
 查看本机磁盘情况\n\ngrub-install.exe --target=i386-pc --boot-directory=w:\\boot  \\\\.\\PHYSICALDRIVE0\n 成功提示Installation finished. No error reported.\n其中w:即grub2生成文件的分区，默认是磁盘第一分区\n手动添加/boot/grub/grub.cfg菜单文件，此文件可从其他复制过来\n 重启看到grub2的菜单即成功。\n

UEFIx32:

grub-install.exe --target=i386-efi --efi-directory=w: --boot-directory=w:\\boot --removable\n

UEFIx64:

grub-install.exe --target=x86_64-efi  --efi-directory=w: --boot-directory=w:\\boot  --removable\n 执行命令前要挂载/指派esp分区驱动器符号\n在磁盘中w:为esp分区（或U盘驱动器符号），即grub2生成文件的分区。\n --removable是U盘参数，若是磁盘要去除\n 成功提示Installation finished. No error reported.\n/efi/boot/grubx64.efi 修改成 bootx64.efi\n手动添加/boot/grub/grub.cfg菜单文件，此文件可从其他复制过来\n 重启看到grub2的菜单即成功。

- [ ] 第二种方式---定制导入法  

```
@echo off
cd /d "%~dp0"
 
 
echo search.file /boot/grub/grub.cfg root>bootinfo.cfg
echo set prefix=($root)/boot/grub/>>bootinfo.cfg
mkdir res\boot\grub
mkdir res\efi\boot
xcopy /s /e /y /i i386-pc res\boot\grub\i386-pc
 
echo i386-efi
grub-mkimage.exe -d i386-efi -c bootinfo.cfg -p /boot/grub -o res\efi\boot\bootia32.efi -O i386-efi -v newc iso9660 part_msdos part_gpt ext2 cpio memdisk blocklist minicmd loopback fat ntfs gfxterm reboot configfile normal test gfxmenu gfxterm search search_fs_file echo
 
 
echo x86_64-efi
grub-mkimage.exe -d x86_64-efi -c bootinfo.cfg -p /boot/grub -o res\efi\boot\bootx64.efi -O x86_64-efi -v newc iso9660 part_msdos part_gpt ext2 cpio memdisk blocklist minicmd loopback fat ntfs gfxterm reboot configfile normal test gfxmenu gfxterm search search_fs_file echo
 
 
echo i386-pc
grub-mkimage.exe -d i386-pc -c bootinfo.cfg -p /boot/grub -o res\boot\grub\i386-pc\core.img -O i386-pc -v biosdisk loopback tar part_msdos fat exfat ntfs search_fs_file
 
copy /B res\boot\grub\i386-pc\boot.img + res\boot\grub\i386-pc\core.img res\g2ldr.mbr
 
 
 
echo menuentry "0.Windows"  --hotkey=0 {chainloader (${root})/EFI/Microsoft/Boot/bootmgfw.efi}>res\boot\grub\grub.cfg
echo menuentry "1.WinPE"    --hotkey=1 {search --file /grldr --set=root}>>res\boot\grub\grub.cfg
echo menuentry "3.Reboot"   --hotkey=3 {reboot;}>>res\boot\grub\grub.cfg
echo menuentry "4.Halt"     --hotkey=4 {halt;}>>res\boot\grub\grub.cfg
del /q bootinfo.cfg

```
- 复制上面代码成bat脚本一键定制出MBR和UEFI启动文件
- 在res目录下生成定制的启动文件
- MBR磁盘：建议复制的启动文件放在活动分区，使用bootice在主引导记录导入g2lr.mbr，重启即可
- GPT磁盘：建议复制的启动文件放在esp分区，重启即可。

直接安装法vs定制导入法: 通过安装发现两种方法效果都一样，选择哪种看个人喜好\n\n \n\n三、视频教程到我无忧论坛\n\nhttp://bbs.wuyou.net/forum.php?mod=viewthread&tid=423752&extra=







## Grub2 Tutorial


### GRUB 2 将其文件放置在三个核心位置：

!!! info " 三个目录 "
    /etc/grub.d/               . costom
    /etc/default/grub.      setup
    /boot/grub/grub.cfg. auto generic


/boot/grub/grub.cfg 

This is the main configuration file that replaces menu.lst. Unlike menu.lst, this file cannot be edited by hand! I strongly advise against trying to tamper with this file, using chattr command or anything of the sort. Let it be.

/boot/grub/grub.cfg 
- 这是取代 menu.lst 的主配置文件。与 menu.lst 不同，这个文件无法手动编辑！我强烈建议不要用 Chattr 命令或类似工具去篡改这个文件。就让它过去吧。

/etc/grub.d/ - 此新目录包含 GRUB 脚本。这些脚本是构建 grub.cfg 文件的基础模块。当执行相关的 GRUB 命令时，脚本会按特定顺序读取，并创建 grub.cfg。

/etc/default/grub - 此文件包含 GRUB 脚本读取并写入 grub.cfg 的 GRUB 菜单设置。它是 GRUB 的自定义部分，类似于旧版 menu.lst，只不过是实际的启动条目。

这意味着如果你想更改 GRUB 菜单，就必须编辑现有脚本或创建新脚本，然后更新菜单。这更类似于 LILO 而非 GRUB 的传统，后者允许随时编辑菜单。

Sample grub.cfg file   
grub.cfg 示例文件
The file is located under /boot/grub/:
其实并不有趣，因为它只是个空壳脚本。大多数人可能不想阅读其内容，也未必能完全理解。每次更新 GRUB 菜单时，仍值得快速查看这个文件，以确保正确的条目如你所预期地包含。但前提是你对脚本很熟悉！

Sample /etc/grub.d/ directory
示例 /etc/grub.d/ 目录

###  Let's review the scripts:
让我们来回顾一下剧本：

00_header is the script that loads GRUB settings from /etc/default/grub, including timeout, default boot entry, and others. We will talk more about these soon.
00_header 是从 /etc/default/grub 加载 GRUB 设置的脚本，包括超时、默认启动条目等。我们很快会详细讨论这些。

05_debian_theme defines the background, colors and themes. The name of this script is definitely going to change to when other distributions adopt GRUB 2.
05_debian_theme 定义了背景、颜色和主题。当其他发行版采用 GRUB 2 时，这个脚本的名称肯定会更改。

10_linux loads the menu entries for the installed distribution.
10_linux 加载已安装发行版的菜单项。

20_memtest86+ loads the memtest utility.
20_memtest86+ 加载 memtest 工具。

30_os-prober is the script that will scan the hard disks for other operating systems and add them to the boot menu.
30_os-prober 是用于扫描硬盘以查找其他操作系统并将其添加到启动菜单的脚本。

40_custom is a template that you can use to create additional entries to be added to the boot menu.
40_custom 是一个模板，您可以使用它创建额外条目添加到启动菜单中。

### How GRUB 2 works?
GRUB 2 是如何运作的？

GRUB 2 works like this: /etc/default/grub contains customization; /etc/grub.d/ scripts contain GRUB menu information and operating system boot scripts. When the update-grub command is run, it reads the contents of the grub file and the grub.d scripts and creates the grub.cfg file.
GRUB 2 的工作方式如下：
/etc/default/grub 包含自定义功能;
/etc/grub.d/ 脚本包含 GRUB 菜单信息和操作系统启动脚本。
当运行 update-grub 命令时，
它会读取default/grub 自定义文件和
 grub.d/ 自定义脚本的内容，
 并创建grub/grub.cfg 自动生成文件。
 
仅此而已。要更改 grub.cfg 文件，您需要编辑 grub 文件或 grub.d 下的脚本。脚本本来就是用来执行的。这意味着他们开启了执行位。如果你关闭执行部分，它们就不会运行。

这意味着你可以把任意多的文件放入 grub.d 目录，只要这些文件不是 update-grub 能读取的可执行 shell 脚本。如果你想用它们，就要激活可执行部分，反之亦然，关闭它。我们来看看剧本。例如，00_header 和 05_debian_theme：

40_custom 稍微合理一些，但它仍然没有告诉我们如何自定义脚本。


### Add new GRUB script
添加新的 GRUB 脚本


创建一个新文件，名称中带有 XX_ 前缀，其中 XX 是一串数字。如果你希望新条目排在其他条目之上，请使用较低的数字;如果想将其排在其他条目之下，请使用更高的数字。
例如，11_something 会放在操作系统默认条目之后，而 08_something 会放在 10_linux 条目之前。下一步是写出实际的内容。这里是一个示例：

!!! warning ' number changed'
    grub1:  (hd0,0).   hd: 0123, partation: 0123
    grub2:  (hd0,1).   hd: 0123, partation: 1234



 -- boot parameters -- will really change from one OS to another. In Linux, you may want to use something like:
—— 启动参数—— 会在不同操作系统之间发生很大变化。在 Linux 中，你可能想使用类似这样的工具：

linux /boot/vmlinuz
initrd /boot/initrd.img

But in Windows, you would probably use:
但在 Windows 中，你很可能会使用：

chainloader (hdX,Y)+1   链式装载机（hdX，Y）+1


一个完整的脚本示例大致如下：
```
#!/bin/sh -e  
echo "Adding my custom Linux to GRUB 2"

cat << EOF  
menuentry "My custom Linux" {

set root=(hd0,5)  
linux /boot/vmlinuz
initrd /boot/initrd.img
}
EOF 
```
```
#!/bin/sh -e  
echo "Adding Windows 8 to GRUB 2 menu"

cat << EOF  
menuentry "Windows 8" {

set root=(hd0,1)  
chainloader (hd0,1)+1  
}
EOF 
```
现在我们有一份脚本文件准备好了。但我们需要让它变得可执行。
```
chmod +x XX_new_os_script 
```

### GRUB 2 commands   GRUB 2 命令

我还想强调一点，Cat << EOF 部分中包含的数据。正如我们刚才看到的，cat 命令定义了脚本中代码的开头，这个代码将被添加到 GRUB 菜单，并且不会被 shell 解释。换句话说，任何介于 cat << EOF 和 EOF 之间的内容都是 GRUB 命令。

新脚本已经上线，但 GRUB 菜单（grub.cfg）尚未更新。我们需要运行 update-grub 命令才能实现。

update-grub 

即使在操作系统启动状态下，

### GRUB 2 也可以安装。

你不需要现场环境。只需对你想要的设备或分区执行 grub-install 命令即可。
```
 grub-install <target> 
 ```
<target> 可以是 /dev/hda、 /dev/sdb、 /dev/sdc4，等等。
grub-install reports incorrect devices
grub-install 报告设备错误

*你需要打开 /boot/grub/device.map 文件，删除错误的条目，在我们这里，也就是指向 grub-install 的那条，/dev/sdb 然后重新运行。*

*你可以通过对脚本进行 chmod 来添加或删除条目;没必要删除它们。GRUB 2 可以随时重新安装，甚至在操作系统启动状态下也是如此。*

### Real life multi-boot cases
现实中的多重启动案例

In this section, we will discuss several common multi-boot cases that the average user might encounter, including 
- GRUB and GRUB 2 mix, 
- Windows and Linux side by side, 
- chainloading, 
- and some others.
在本节中，我们将讨论普通用户可能遇到的几种常见多重启动情况，包括 GRUB 和 GRUB 2 混合、Windows 与 Linux 并排、链式加载以及其他一些情况。

从一个系统菜单，启动其他系，反之亦然。


### 一台机器同时双启动 Windows 7 和 Ubuntu Jaunty，
如我新的双启动指南所示。Jaunty 沿用的是 GRUB 的传统版本，但它也可以升级到 GRUB 2，这正是我们打算做的。所以，我们会先完成升级流程，注意重要细节，然后确保我们的 Ubuntu 和 Windows 安装程序正常启动。
https://www.dedoimedo.com/computers/dual-boot-windows-7-ubuntu.html

### Upgrade from GRUB legacy to GRUB 2
从 GRUB 传统升级到 GRUB 2

The first thing is to install the GRUB 2 package:
首先安装 GRUB 2 软件包：

sudo apt-get install grub2 

```
sudo upgrade-from-grub-legacy
```


### Triple boot   三重启动

 From here on, it's damn easy. Use whatever you want. If you're running GRUB legacy as your bootloader, then you will use Windows entries like we did in the original article, plus an entry with /boot/grub/core.img for GRUB 2 entries.
从现在开始，就简单多了。你想用什么就用什么。如果你用的是 GRUB legacy 作为引导加载程序，那么你会像原文中那样使用 Windows 条目，另外在 GRUB 2 里会用一个带有 /boot/grub/core.img 的条目。

And if you're using GRUB 2, then use OS Prober to find other operating systems. And if you don't like the titles, create custom entries based on the existing selection. The world is your banana, now.
如果你用的是 GRUB 2，那就用 OS Prober 来查找其他操作系统。如果你不喜欢这些标题，可以根据现有的选择创建自定义条目。现在，这个世界就是你的香蕉。


### Edit /etc/default/grub 

 GRUB_DEFAULT=0 specifies the default entry. It counts from 0, like any geeky menu. Change to anything you like. If you set the entry to GRUB_DEFAULT=saved, it will boot the last selected option from the previous boot.
GRUB_DEFAULT=0 指定默认条目。它从零开始计数，就像任何极客菜单一样。随便换成你喜欢的。如果您将条目设置为 GRUB_DEFAULT=saved，它将启动上一次启动中最后选中的选项。

GRUB_TIMEOUT="10" specifies the default timeout. Change to anything you want. Very small values are not recommended. Setting to -1 will make GRUB wait indefinitely until you manually select an entry and hit Enter.
GRUB_TIMEOUT=“10” 指定默认超时。想换什么就换什么。不建议使用非常小的数值。设置为 -1 会让 GRUB 无限期等待，直到你手动选择一个条目并按下回车。

###  Remove recovery entries from the menu
从菜单中移除恢复项

The last line in the /etc/default/grub file allows you to disable the recovery mod menu entries. Simply uncomment the line and update GRUB:
/etc/default/grub文件的最后一行允许你禁用恢复模组菜单的条目。只需取消注释，然后更新 GRUB：

GRUB_DISABLE_LINUX_RECOVERY="true" 

### Remove memtest from the menu
从菜单中移除 memtest
sudo chmod -x 20_memtest86+ 

### GRUB 2 recovery   l
Recover from failed boots
从启动失败中恢复

Easy way: Super Grub Disk
简单方法：超级美食盘



Hard way: Manual fix from live CD
硬方法：从实时光盘手动修复

### GRUB legacy versus GRUB 2
GRUB 遗产与 GRUB 2 的对比

### April 2015, GRUB2 & EFI recovery:
2015 年 4 月，GRUB2 和 EFI 恢复：

https://www.dedoimedo.com/computers/grub2-efi-recovery.html


 June 2015, GRUB2 & UEFI:
2015 年 6 月，GRUB2 和 UEFI：

Furthermore, a reader named Phil has some additional interesting pointers. Namely, the location of the grub.cfg file is different on systems that use UEFI. You can locate the correct path on your system using the find command:
此外，一位名叫 Phil 的读者还提供了一些额外的有趣建议。具体来说，grub.cfg 文件在使用 UEFI 的系统中的位置不同。您可以使用查找命令在系统上找到正确的路径：

find /boot -name 'grub.cfg'
查找 /boot -name 'grub.cfg'

For instance, you may get /boot/efi/EFI/centos/grub.cfg. Therefore, if you need to update the configuration file, and you want to do it explicitly, without using the GRUB update command, you will need to specify the correct file as the output:
比如，你可能会得到 /boot/efi/EFI/centos/grub.cfg。因此，如果您需要更新配置文件，并且希望在不使用 GRUB 更新命令的情况下明确完成，您需要指定正确的文件作为输出：

grub2-mkconfig -o /boot/efi/EFI/<os>/grub.cfg 
February 2017, GRUB2 & UEFI errors:
2017 年 2 月，GRUB2 和 UEFI 错误：

I have published two additional tutorials that help address several new boot problem scenarios, including a corrupt EFI partition after an installation of a Linux distribution, and not being able to boot other operating systems in a multi-boot setup governed by a Red Hat based distro bootloader on UEFI systems due to missing EFI modules with linuxefi and initrdefi commands.
我发布了两个额外的教程，帮助解决了几个新的启动问题场景，包括安装 Linux 发行版后出现损坏的 EFI 分区 ，以及在 UEFI 系统上由于缺少带有 linuxefi 和 initrdefi 命令的 EFI 模块 ，导致在多重启动环境下，由基于 Red Hat 的发行版引导加载程序启动其他操作系统。

error: can't find command 'linux'
错误：找不到命令“linux”
error: can't find command 'initrd'
错误：找不到命令 'initrd'

More to come ... P.S. If you find this article useful, please support Dedoimedo.
更多内容即将到来......附言：如果你觉得这篇文章有用，请支持 Dedoimedo。

Cheers for now, stay tuned for updates.
暂时谢谢，敬请期待后续更新。




## Grub Tutorial
https://www.dedoimedo.com/computers/grub.html

Everything is a file
一切都是一个文件


当计算机启动时，BIOS 会将控制权转移给第一个启动设备，硬版的第一个扇区称为主启动记录（MBR）。

默认情况下，MBR 代码会查找标记为活动的分区，一旦找到该分区，就会将其引导扇区加载到内存中，并将控制权传递给该分区。

!!! info " "
    bios -> mbr -> active part -> os bootloader
    bios -> grub -> configfile -> active / boot part/


GRUB 用自己的代码替换默认的 MBR。

Furthermore, GRUB works in stages.
此外，GRUB 是分阶段运作的。

Stage 1 is located in the MBR and mainly points to Stage 2, since the MBR is too small to contain all of the needed data.
第一阶段位于 MBR，主要指向第二阶段 ，因为 MBR 太小，无法容纳所有所需数据。

第二阶段指向其配置文件，如果第 2 阶段找不到其配置表，GRUB 将停止启动序列，并向用户显示命令行以便手动配置。
!!! info " "
    stage1 - > stage2.    stage1=mbr
    stage2 - > configure


Stage 架构使 GRUB 体积较大（~20-30K），因此相比大多数引导加载程序较为复杂且高度可配置，

GRUB 有自己的符号，与普通 Linux 用户习惯的通用符号非常相似，但又略有不同。现在，这里有一个典型的 GRUB 条目示例：(hd0,1)   （hd0,1）
主分区标记为 0 到 3，扩展分区中的逻辑分区从 4 开始计数，

### boot parameters
- root (hd0,2) tells GRUB where its configuration files are located. In this instance, they can be found under (hd0,2)/boot/grub. 
root(hd0,2) / boot 设定配置文件分区 

 - kernel /boot/vmlinuz-... boots the actual kernel image. There can be many such images available. The fact there is no device specified before the /boot/vmlinuz indicates the image is located on the same partition as the GRUB itself. This is often the default case for your primary choice of operating system.
- kernel /boot/vmlinuz-...设定内核
-  启动实际的内核镜像 。这类图片可以有很多。在 /boot/vmlinuz 之前没有指定设备，说明镜像位于与 GRUB 本身相同的分区上。这通常是您主要选择操作系统的默认情况。
- initrd /boot/initrd.img-...适配硬件与内核的初始化文件
-  is the temporary file system that makes system preparations - adapts generic kernel image to specific hardware - before the real root is loaded.
- initrd /boot/initrd.img-... 是临时文件系统，负责在实际根文件加载前进行系统准备——将通用内核镜像适配到特定硬件。

- Chainloader （HD0,0）+1 功能用于无法直接启动的操作系统。毫不意外，Windows 操作系统无法直接启动。它们通过链式加载法被启动。顾名思义，GRUB 将启动序列的控制权交给位于菜单入口所指向设备上的另一个引导加载程序。这可以是 Windows 操作系统，也可以是任何其他系统，包括 Linux。

### grub1 目录
/boot/grub/menu.lst 
/usr/lib/grub/i386-pc in os.img grub程序位置

你还应该了解
### 关于硬盘和分区的基本 Linux 命令。
显示分区表：
 fdisk -l 
 
Display the mounted partitions:
显示已挂载的分区：
sudo vi /etc/fstab
OR  或
sudo gedit /etc/fstab 
ls blkfs ?

### GRUB Install on a floppy disk
软盘上的 GRUB

要在软盘上创建 GRUB，我们必须将阶段 1 和阶段 2 文件从映像目录复制到软盘的第一扇区和第二扇区 。我们将使用 dd 命令，它会逐扇区复制信息。以下是你需要执行的一组命令（摘自手册）：

cd /usr/lib/grub/i386-pc
dd if=stage1 of=/dev/fd0 bs=512 count=1
dd if=stage2 of=/dev/fd0 bs=512 seek=1 
简单说明一下： if 代表输入文件， of 代表输出文件，/dev/fd0 指的是第一个挂载的软盘设备，bs 表示块大小（以字节为单位），count 指示要复制多少块，seek 表示写入前应该跳过多少块。不出所料，因为我们需要把文件写到软盘的前两个扇区，我们先把阶段 1 写到第一个扇区，把阶段 2 复制到第二个扇区（跳过第一个，然后写入）。


### Installing GRUB natively
原生安装 GRUB

原生安装是指将 GRUB Stage 1 放置在硬盘的第一扇区 （MBR 或分区表 ）。
不过，这也意味着如果你后来安装了一个不体谅情况的操作系统（比如 Windows），或者出于某种原因尝试修复 MBR（比如在 DOS 提示符下运行 fdisk /MBR），你会清除 GRUB，并使 menu.lst 中列出的所有系统无法启动。

!!! warning ' '
    要在 MBR 中安装 GRUB

您需要从外部介质（软盘、Live Linux 光盘）启动。然后，当你进入 GRUB 提示符时，执行以下命令：

Find the GRUB root device:
查找 GRUB 根设备 ：
find /boot/grub/stage1 

GRUB 将搜索所有可用的第一阶段并呈现。如果你存在多个操作系统镜像（例如 SUSE、Kubuntu、Mandriva），那么你将有多个可用的 stage1。
SUSE on (hd0,1)...
如果您希望使用 SUSE GRUB， 则将 GRUB 根设备设置为 （hd0,1）：

root (hd0,1) 

如果你事先知道自己想做什么，可以跳过查找命令。确定根目录后，您需要将信息写入 MBR：

setup (hd0)   
quit

 As a sequence, the commands that you need are:
作为顺序，您需要的命令如下：
find /boot/grub/stage1 (optional)
root (hdX,Y)  根（hdX，Y）
setup (hd0)  设置（HD0）
quit  

### Installing GRUB with grub-install 

这种方法被认为安全性较低，因为它只能猜测映射结果。不过，对于那些完全新手、急需帮助的人来说，这可能是首选方式。你只需要调用一个命令——也就是在哪里安装引导加载程序。此外，该命令可以用多种写法写成，均等价：

 grub-install /dev/hda
grub-install /dev/hd0 

安装 GRUB 后，操作系统应当启动。启动后，你就可以再次开始玩 GRUB，手动更改设置——添加和删除条目，连载其他引导加载程序，甚至隐藏和解除隐藏分区。

### Setting up GRUB manually (after installation)
手动设置 GRUB（安装后）
You can reconfigure or reinstall GRUB at any moment.
您可以随时重新配置或重新安装 GRUB。

 To access GRUB, execute the following command in Linux terminal:
 
sudo grub 

grub> prompt


Alternatively, you can reach the GRUB command line during bootup. When the GRUB menu loads, press C on the keyboard.
或者，您也可以在启动时进入 GRUB 命令行。当 GRUB 菜单加载时，请按键盘上的 C 键


### Adding a new operating system to the GRUB menu
向 GRUB 菜单添加新操作系统.

您也可以在启动计算机时完成此操作，无需编辑菜单。当原始 GRUB 出现时，按 C 键进入命令行。然后：
root (hdX,Y)  根（hdX，Y）
chainloader +1   链式装载机 +1


### Windows is installed on a non-first hard disk (Swapping)
Windows 安装在非第一块硬盘上（交换）
你应该始终先安装 Windows，安装在第一个硬盘上，第一个分区（三者先安装法则）。不过，即使你在单独的磁盘上安装了 Windows，也可以通过交换来解决这个问题。您需要在硬盘之间执行虚拟交换 。比如这样：
map (hd0) (hd1)  
map (hd1) (hd0)
添加这两行后，你应该能启动 Windows（或者 DOS）。

### There is more than one Windows operating system installed on one hard disk (Hide/Unhide)
同一块硬盘上安装了多个 Windows 操作系统（隐藏/取消隐藏）
这个问题可以通过隐藏和取消隐藏分区来轻松解决。如果 GRUB 隐藏了分区，Windows 将无法看到该分区，从而避免可能的混淆。反过来，如果你取消隐藏某个分区，Windows 会检测到它并能够从中启动，不会感到混乱
unhide (hd0,0) 
hide (hd0,1)  
rootnoverify (hd0,0)  
chainloader +1
makeactive 


### You resized a partition; GRUB is gone
你调整了一个分区大小;GRUB 没了


这是一个有趣的案例。这可能发生在你使用分区或映像化软件对分区表进行更改之后。通常，当你在 Windows 中做这种更改时，这种情况就会发生。Linux 不会被通知这个更改，因为 Windows 对机器上除了 Microsoft 的东西之外，对其他任何东西都视而不见。因此，GRUB 将遭受损失。


解决办法很可能是文件系统已经损坏，需要修复。从活光盘启动，并执行以下命令，假设你知道 Linux 分区的位置。检查文件系统：
fsck.ext2 /dev/hdXY 
重新创建 ext2/3 文件系统参数 。
tune2fs -j /dev/hdXY 

Now mount the root filesystem on /mnt/sysimage and run grub:
现在将根文件系统挂载在 /mnt/sysimage 上并运行 grub：

mount -t ext2 /dev/hdXY /mnt/sysimage

OR  
mount -t ext2 /dev/hdXY /mnt/sysimage

cd /mnt/sysimage/sbin
grub 






----


@grub @menu @boot @config
not/boot/grub/grub.cfg
/etc/grub.d/40_custom
update-grub

mount -o loop ~/xxx.iso /mnt

debian-13.7.0-amd64-DVD-1.iso
install.amd/vmlinuz initrd.gz



_@multboot _@grub _@mbr
http://blog.sina.com.cn/s/blog_8020e4110101cc0r.html
1.livecd
2.sudo fdisk -l
3.sudo -i
4.mount /dev/sda6 /mnt
5.mount /dev/sda7 /mnt/boot
6.grub-install --root-directory=/mnt/ /dev/sda
7.reboot
8.update-grub
9.grub-install /dev/sda

_@path grub2 in ubuntu:
/boot/grub/grub.cfg	//menu.lst;only look and not edit;
/etc/grub.d/		//custom menu; grub scripts to create grub.cfg;
/etc/default/grub	//custom menu;

grub>ls 

_@ubuntu install _@menu _@installubuntu

 Windows下安装ubuntu，
1. bootice  grldr
2. grub2
3. easybcd

/etc/grub.d/40_custom



menuentry ‘Win11’ {
insmod part_gpt
insmod chain
insmod ntfs
set root=‘(hd0,gpt1)’
chainloader /EFI/Microsoft/Boot/bootmgfw.efi
}

menuentry "Install Ubuntu 24.04 from Hard Drive" {
    insmod part_gpt
    insmod ext2
    insmod ntfs
    insmod fat
    insmod loopback
    # 设置存放ISO的分区
    set root=(hd0,3)
    # 将ISO文件挂载为loop设备
    loopback loop /ubuntu-24.04-desktop-amd64.iso
    # 从loop设备加载内核和initrd
    linux (loop)/casper/vmlinuz boot=casper iso-scan/filename=/ubuntu-24.04-desktop-amd64.iso quiet splash
    initrd (loop)/casper/initrd
}


menuentry 'RunDebian Live 
#insmod part_msdos\n\n
insmod ext2\n\n
set root=(hd0,msdos1)\n\n
set isofile='/boot/debian-live.iso'\n\n
loopback loop ${isofile}\n\n
linux (loop)/live/vmlinuz findiso=${isofile} boot=live config quiet splash\n\n
initrd (loop)/live/initrd.img\n\n}


menuentry 'SystemRescueCD' {
    loopback loop (hd0,9)/iso/sysrescue.iso
    set root='(loop)'
    linux (loop)/isolinux/rescue64 docache isoloop=/iso/sysrescue.iso
    initrd (loop)/isolinux/initram.igz
}


menuentry 'Ubuntu 12.04 LiveCD' {
    insmod part_msdos
    insmod ext2
    set root='(hd0,msdos8)'
    loopback loop /iso/ubuntu.iso
    linux (loop)/casper/vmlinuz.efi boot=casper iso-scan/filename=/iso/ubuntu.iso
    initrd (loop)/casper/initrd.lz
}

menuentry 'Ubuntu' {
    set root='(hd0,1)'
    linux /boot/vmlinuz root=/dev/sda1
    initrd /boot/initrd.img
}


sudu  fd -l
umount -l /isodevice
/ubuntu-16.04.3-desktop-amd64.iso
  set root=(loop)
  initrd /casper/initrd.lz
  
menuentry "WinPE.iso" --class windows {
    insmod part_msdos
    insmod ext2
    set root='hd0,msdos9'
    linux16 /iso/memdisk iso raw
    initrd16 /iso/win7pe.iso 
}

menuentry "Windows 10" {
    insmod part_gpt
    insmod fat
    set root='hd0,gpt9'
    chainloader /EFI/Microsoft/Boot/bootmgfw.efi
}


~$ update-grub2


# grub2的分区编号。是123456，not 012345，而且扩展分区算一个区。




编辑你U盘GRUB2的配置文件（一般是U盘/grub2/grub.cfg），在启动项那个区域添加以下几行。

menuentry 'Boot Windows 8 PE ISO'{

        set root='(hd0,msdos1)'

        echo 'Loading Memdisk...'

        insmod memdisk

       linux16 /boot/memdisk iso raw

        echo 'Loading ISO...'

      initrd16 /boot/Win8PE.iso

}

  顺利的话，可以正常引导进入PE。

menuentry 'CDlinux'{

        set root='(hd0,msdos1)'

        echo 'Loading Memdisk...'

        insmod memdisk

       linux16 /boot/memdisk iso raw

        echo 'Loading ISO...'

      initrd16 /boot/CDlinux.iso

}

menuentry 'Ubuntu 12.04 server'{

        set root='(hd0,msdos1)'

        echo 'Loading Memdisk...'

        insmod memdisk

       linux16 /boot/memdisk iso raw

        echo 'Loading ISO...'

      initrd16 /boot/ubuntu-12.04-server-amd64.iso

}



multos boot menu:
hidden
win/unix
pe/cdlinux

_@boot computer
power->ROM/BIOS->First storage->hd/MBR->part/DPT->part/os

MBR:
512B        /1B=8:1010101010101010;4B,2^32
1-446   : call machine code of os
447-510 : partition table
511-512 : mbr label(0x55,0xAA)//y boot | n boot
partition table:
64B=16+16+16+16 //4 main parts
16=1 + 2~4 + 5 + 6~8 + 9~12 + 13~16
1   : 0x80 is active part,so control to this.
2~4 : part first sector phisc addr
5   : main part type
6~8 : part last sector phisc addr
9~12: part first sector logic addr
1316: main part sectors numbers

DPT:
main parts:VBR volume boot record;for os;
extended part:parttable in EBR in 1sector;
              pt -> logicPart1&logicPart2;
              pt1 in logicPart1;
              pt2 in logicPart2;
              pt2-> lP3&lP4;
              pt4-> lP5&lP6;
              pt6-> lP7&lP7;
boot loader:grub
over

bios is for diffrt os;
for uefi, it is different story.
http://www.dalei.org/linux-unix-boot-process

cpu default to exec ramaddr:offffh:ooooh cmd;bios;
bios->POST->cp mbr to ramdr:o7cooh;
grub/lilo cp self to ramddr:o6cooh;search active part;cp 1sector to 07cooh;
loader kernel;

source---编译器-->exec prgrm---加载器-->os--->as进程-->
//exec prgrm/cpu machine codes;
cpu--->数字电路逻辑电路/加法电路译码电路;
内存寄存器-->时序电路/加电记忆；
数字电路研究0101高低电平之间的转换和输入输出规律；
数字电路-->模拟电路，二极管，三极管；
大量三极管-->数字电路-->寄存器-->二进制数；
模拟电路研究大量电子加压后的宏观运动规律；
体现到数字电路上就是01的高低电平；
BIOS-MBR,UEFI-GPT
From Power UP to Bash Prompt
linux内核设计的艺术


_@grub of centos:
_@UEFI

UEFI     - BIOS
GUID/GPT - MBR      2T
os -> guid -> uefi -> firmware -> rom ->hardware
BIOS/MBR --2T--> UEFI/GPT

_@winly
grub1->grub4dos
grub2->burg4dos->winly

_@grub2

dev name in grub2:
(fd0)            //all fdisk;
(hd0,1)          //first hd and first part;
(hd0,5)/boot/vmlinuz          //first hd and first logic part;

install/boot grub2:
mbr or dpt

on boot menu:
e         : to edit;
enter     : new line;
ctrl+x    : edited boot
ctrl+c    : cmd line
esc       : quit
tab       : look cmd

grub>set root=(hd0,1)
grub>chainloader +1
grub>boot

grub>set root=(hd1,5)
grub>linux /boot/vmlinuz-xxx-xxx root=/dev/sdb5
grub>initrd /boot/initrd.img-xxx-xxx    //tab to look;
grub>boot

  set root='hd0,msdos8'
  search --set -f /ubuntu-16.04.3-desktop-amd64.iso
  loopback loop /ubuntu-16.04.3-desktop-amd64.iso
  set root=(loop)
  linux /casper/vmlinuz.efi boot=casper iso-scan/filename=/ubuntu-16.04.3-desktop-amd64.iso
  initrd /casper/initrd.lz
  boot


_@grub2 cmd:
1.help
help search
2.set
3.default
    0.os1;  1.os2;
4.root
    boot part
5.insmod/rmmod
    add/del modules
    insmod jpeg
    insmod ntfs
    rmmod  png
6.drivemap
7.ls
    ls devs
    ls -l       // more; label,uuid;
    ls /        // root part/files
    ls (hd1,1)
8.search
    search -f /nfldr        //return partnumber have ntldr;
    search -l LINUX         //search label=LINUX part;
    search --set -f /ntldr  //set root have ntldr;more lose;
9.loopback
    construct backdev(huifang) 

    loopback lo0 (hd1,1)/abc.iso    //abc.img in abc.iso
    linux (lo0)/memdisk
    initrd (lo0)/abc.img

    looback -d lo0      //del lo0
10.pager
    display in pages;
    set pager=1     //stop at 1 page,space to continue
    set pager=0     //no pages;
11.linux
    usage linuxcmd replace kernelcmd in grub
12.chainloader
    call a booter;
    chainloader (hd0,1)+1
13.grub2 mount fdimg
    menuentry "maxdos.img" {
        linux16 /memdisk
        initrd16 /maxdos.img
    }

    menuentry "win7pe.iso" {
        linux16 /memdisk
        initrd16 /win7pe.iso
    }
14.grub2 mount ubuntu-desktop.iso to livecd

    // ram > iso   
    menuentry "Ubuntu 10.01 LiveCD" {
        search -f -s /ubuntu.iso
        loopback loop /ubuntu.iso
        linux (loop)/casper/vmlinuz boot=casper iso-scan/filename=/ubuntu.iso
        initrd (loop)/casper/initrd.lz
    }

    // ram < iso   
    menuentry "Ubuntu 10.01 LiveCD" {
        search -f -s /ubuntu.iso
        linux /vmlinuz boot=casper iso-scan/filename=/ubuntu..iso
        initrd /initrd.lz
    }

menuentry "启动ubuntu-10.10 LiveCD模式"  --class ubuntu {
        insmod ntfs
        set root='(hd0,2)'
        loopback loop (hd0,2)/ubuntu.iso
        linux (loop)/casper/vmlinuz boot=casper iso-scan/filename=/ubuntu.iso locale=zh_CN.UTF-8 splash
        initrd (loop)/casper/initrd.lz
}

menuentry "无线破解bt6系统" --class windows {
        set root='(hd0,1)'
        linux16 /burg/memdisk iso raw
        initrd16 /TYPE/bt6.iso
}

menuentry "启动移动硬盘系统" --class windows --class os {
        insmod part_msdos
        insmod ntfs
        set root='(hd0,msdos1)'
        chainloader +1
}

grub.iso menu:  dirtree:/boot/grub/grub.cfg;/boot/grub2/*.mod
set root="(cd)"
    menuentry "maxdos.img" {
        linux16 /boot/memdisk
        initrd16 /maxdos.img
    }

    menuentry "win7pe.iso" {
        linux16 /boot/memdisk
        initrd16 /win7pe.iso
    }

set timeout=-1

grub part hidden:
parttool (hd0,1) hidden -
parttool (hd0,2) hidden +
set root=(hd0,1)
chainloader +1
parttool $(root) boot+
boot



1、UEFI 
先将你的win8pe的EFI启动文件bootmgr.efi或者你原来的efi\boot\bootx64.efi改名字为win8pe.efi放在winly文件夹
menuentry "【3】启动UEFI主板的windows8PE系统（如果有）" --class windows --class os {
search --no-floppy --file --set=root /winly/win8pe.efi
chainloader /winly/win8pe.efi
}
2、bios主板启动
menuentry "【3】启动bios主板的windows8pe系统（如果有）" --class windows --class os {
set root=(hdx,y)指定它
ntldr (hd0,1)/x /bootmgr
}
fukystone 发表于 2013-5-22 19:08 
麻烦就在这里了，客观环境限制，移动硬盘有时候是hd0，有时候是hd1，这个得看主板了。
那么怎么写菜单来 ...

兄弟，这就是使用的智慧了。
比如说，你将在移动盘的根目录放一个唯一的标识文件，比如123命名的空白文档。
menuentry "【6】启动指定的盘的windows" --class windows --class os {
search --no-floppy --file --set=root /123
ntldr /bootmgr
}


grub2 cfg:





grub2 working:
update-grub -> read grub -> exec scripts ->touch grub.cfg

grub-install /dev/sda


+++++++++++++++++++++++++++++++++++
_@grub2info1
1.grub before
2.加载器的作用
3.安装grub
4.引导过程
5.编写配置文件
6.主题文件格式
7.网络引导
8.通过串行线使用grub
9.使用电源键
10.grub镜像文件
11.文件系统语法和语义
12.grub交互界面
13.grub环境变量
14.命令列表
15.权限管理
16.grub2可加载的对象
17.开机检查
18.grub的错误信息
19.调用grub2-install
20.grub2-mkconfig
21.grub2-mkpasswd-pbkdf2
22.grub2-mkrescue
23.grub2-mkimage
24.附录

1.0 Test env
	virtual box
	memdisk
	iso dir
	grub.iso
	box iso





+++++++++++++++++++++++++++++++++++
grub2下手工添加win7启东项
vi /etc/grub2.config，
把下面的这个写到40_custom里

menuentry "Microsoft Windows 7" {
set root=(hd0,1)

drivemap -s (hd0) $root 

chainloader +1
}


$sudo gedit /boot/grub/grub.cfg
在类似 ### BEGIN /etc/grub.d/10_linux ###下面添加如下语句：
menuentry 'Windows 8 (on /dev/sda1)'{
        load_video
        insmod gzio
        insmod part_msdos
        insmod ntfs
        set root='(hd0,msdos0)'
        search --no-floppy --fs-uuid --set=root 98EE2AD5EE2AAC06
        chainloader +1
}

_@uuid
（1）
[thx_@(none) ~]$ sudo blkid /dev/sda1 
/dev/sda1: LABEL="win8" UUID="98EE2AD5EE2AAC06" TYPE="ntfs" 
（2）
[thx_@(none) ~]$ ls -l /dev/disk/by-uuid/ | grep sda1
lrwxrwxrwx 1 root root 10  6月 26 19:01 98EE2AD5EE2AAC06 -> ../../sda1

_@fix grub2	//install grub on win

_@grub rescue:
grub=mbr + /boot/grub
grub rescue>ls
grub rescue>ls (hd0,x)/boot/grub | ls (hd0,x)/grub  //many *.mod;*.lst;*.img;grub.cfg;
grub rescue>set root=(hd0,7)
grub rescue>set prefix=(hd0,7)/grub
grub rescue>insmod /grub/normal.mod
grub rescue>normal
grub rescue>reboot
>sudo update-grub
>sudo grub-install /dev/sda
// if no /grub,then find out vmlinuz and then;
sudo mount /dev/sda10 /mnt
sudo grub-install --boot-directory=/mnt/dev/sda
reboot

_______________________________________________________________________________
