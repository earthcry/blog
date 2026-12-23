

out /home/user/data/***


- “用户主目录”那栏，最好选全备份，即：“Include All Files”。如下图：
- 筛选”那栏，可以通过添加目录把 /snap/*** 目录加上，否则会过滤掉了。

注：
开机按 `ctrl + alt + F1(一般F1-F6都可以)进入tty终端，可以输入命令进行恢复。\n如果命令终端都进不去，只能再做一个相同的系统的启动U盘（类似于重装系统），但不进入重装系统选项，而进入试用系统（如：Try Ubuntu），然后在线安装timeshift，再进行恢复（此时可以用命令也可以用图形界面操作了）。


# 备份
sudo timeshift --create --comments "快照名" --backup-device /dev/磁盘名
####  注释：磁盘名可以通过 `fdisk -l` 或 `df -TH` 来查看  ####
## @备份位置最好选择在非系统硬盘或移动U盘，但要保证磁盘类型是ext4等linux类型。 ##
## @否则暂时选系统盘也行。选好盘后备份数据默认会保存在该硬盘下根目录下的 `/timeshift` 目录下。##

# 查看。查看已存在的快照
sudo timeshift --list

# 恢复。选择上面已存在的其中一个快照进行恢复，如：快照'2024-07-01_18-00-00'。
sudo timeshift --restore --snapshot '2024-07-01_18-00-00' --skip-grub
