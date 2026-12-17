---
title: linux内核实践-qemu模拟篇01
date: '2026-12-09'
lastmod: '2026-12-17'
tags: ['笔记', 'qemu', 'uboot']
draft: false
summary: '学习linux内核，通过qemu模拟实践方式，学习从启动到应用层的整个过程'
authors: ['default']
---

## 前置要求

### 配置

```bash
CROSS_COMPILE=aarch64-linux-gnu-
nproc - print the number of processing units available
```

### 本节要点

| 实践内容               | 涉及的知识                   |
| ---------------------- | ---------------------------- |
| 编译并启动 U-Boot      | Bootloader、板级配置         |
| 添加虚拟磁盘并创建分区 | 块设备、GPT/MBR、磁盘镜像    |
| U-Boot 访问磁盘文件    | FAT、ext4、存储访问          |
| U-Boot 手动启动 Linux  | 内存地址、bootargs、booti    |
| 制作 ext4 根文件系统   | rootfs、mount、init          |
| 实现自动启动           | bootcmd、环境变量、启动脚本  |
| 修改并部署系统         | 内核替换、DTB 替换、模块部署 |
| 回归硬件驱动开发       | MMIO、IRQ、GPIO、I2C、SPI    |
| 系统构建与集成         | Buildroot、BSP 工程组织      |

## QEMU

### QEMU常用参数

| 类别 | 参数            | 用途                    |
| ---- | --------------- | ----------------------- |
| 硬件 | -M virt         | 选择虚拟开发板          |
| 硬件 | -cpu cortex-a57 | 选择 CPU 型号           |
| 硬件 | -smp            | 配置 CPU 数量           |
| 硬件 | -m              | 配置内存大小            |
| 启动 | -bios           | 指定启动固件，如 U-Boot |
| 启动 | -kernel         | 直接加载 Linux 内核     |
| 启动 | -initrd         | 提供初始根文件系统镜像  |
| 启动 | -dtb            | 指定设备树              |
| 启动 | -append         | 传递内核启动参数        |
| 外设 | -drive          | 提供磁盘镜像等存储      |
| 外设 | -device         | 添加虚拟硬件设备        |
| 网络 | -netdev         | 配置网络后端            |
| 交互 | -nographic      | 使用终端代替图形窗口    |
| 调试 | -S              | 启动时暂停 CPU          |
| 调试 | -s              | 开启 GDB 调试端口       |

### uboot

先不考虑其他部分，只模拟uboot的运行

| 命令       | 用途                           |
| ---------- | ------------------------------ |
| version    | 查看 U-Boot 版本               |
| bdinfo     | 查看板级信息、内存和重定位地址 |
| printenv   | 查看环境变量                   |
| setenv     | 设置环境变量                   |
| md         | 查看内存内容                   |
| mw         | 写入内存内容                   |
| reset      | 重启系统                       |
| help booti | 查看指定命令的使用方法         |

### linux

| 工具     | 主要用途                     |
| -------- | ---------------------------- |
| lsblk    | 查看块设备与分区             |
| fdisk    | 查看、修改分区表             |
| parted   | 查看、修改分区表             |
| losetup  | 将普通文件关联为 loop 块设备 |
| mkfs     | 创建文件系统                 |
| blkid    | 查看文件系统类型、UUID       |
| mount    | 挂载文件系统                 |
| df       | 查看文件系统容量             |
| dd       | 原始数据复制、镜像读写       |
| truncate | 调整文件大小                 |

### 创建虚拟磁盘

回到宿主 Ubuntu：

```cmd
truncate -s 1G disk.img
```

truncate 将文件的逻辑大小设置为 1 GiB。

执行：  
ls -lh disk.img -> 1.0G  
du -h disk.img -> 0  
file disk.img

此时的 disk.img 还没有分区，也没有文件系统，只是一块可供读写的原始存储空间。

### 给磁盘创建分区

使用 fdisk，它不仅可以操作真实磁盘，也可以直接操作这种原始磁盘镜像。

```cmd
fdisk disk.img
```

进入交互界面后，日常比较常用的命令只有这些：

| 命令 | 作用             |
| ---- | ---------------- |
| p    | 查看当前分区表   |
| g    | 创建 GPT 分区表  |
| o    | 创建 MBR 分区表  |
| n    | 新建分区         |
| d    | 删除分区         |
| t    | 修改分区类型     |
| w    | 保存修改并退出   |
| q    | 不保存，直接退出 |

### uboot链接此分区

```bash
qemu-system-aarch64 \
    -M virt \
    -cpu cortex-a57 \
    -m 1024 \
    -nographic \
    -bios u-boot/u-boot.bin \
    -drive file=disk.img,format=raw,if=none,id=hd0 \
    -device virtio-blk-device,drive=hd0
```

这次只新增了两个 QEMU 参数，重点认识一下。

```
宿主机文件
disk.img
    ↓
存储后端
-drive file=disk.img,...,id=hd0
    ↓
虚拟块设备
-device virtio-blk-device,drive=hd0
    ↓
U-Boot VirtIO 驱动
```

- -drive：指定磁盘数据存储在哪里。
- -device：指定以什么硬件接口向虚拟系统提供这块磁盘。
- hd0：用于关联这两者。
- format=raw：直接使用原始磁盘镜像。
- if=none：不自动连接到某个存储控制器，由后面的 -device 显式指定。

VirtIO 是虚拟化环境中使用的一套设备接口，U-Boot 的 QEMU ARM64 配置支持 VirtIO 块设设备

### 建立loop设备

已经创建了虚拟磁盘，并分区，但是此时该磁盘还是空的，同时也没有定义分区数据类型。

```bash
#首先建立设备
sudo losetup /dev/loop8

#配置分区属性
sudo mkfs.vfat -F 32 -n BOOT /dev/loop8p1
sudo mkfs.ext4 -L rootfs /dev/loop8p2

#挂载
mkdir -p mnt/boot mnt/rootfs
sudo mount /dev/loop8p1 mnt/boot
sudo mount /dev/loop8p2 mnt/rootfs

#将文件放入
sudo cp myvirt.dtb mnt/boot/
sudo cp linux/arch/arm64/boot/Image mnt/boot/

#取消挂载
sudo umount mnt/boot
sudo umount mnt/rootfs

#取消建立
sudo losetup -d /dev/loop8
```

### 启动内核

启动内核除了`myvirt.dtb`和`Image`作为设备树，内核，还需要将rootfs作为文件系统也拷贝进去。

1. 首先需要扫描文件

```shell
virtio scan #扫描文件
fatls virtio 0:1 / #显示文件，其中0:1是指 第 0 个设备，第 1 个分区

bdinfo #查询板级信息
```

2. 分配内存空间

前面申请了1个G的物理内存空间，而需要启动内核，需要先分配空间，需要提前从板级信息或者printenv环境变量，先预设一下为启动项分配空间。

```shell
setenv kernel_addr_r 0x40400000
setenv fdt_addr_r 0x47000000
setenv ramdisk_addr_r 0x48000000
```

3. 加载内核

```shell
fatload virtio 0:1 ${kernel_addr_r} Image
fatload virtio 0:1 ${fdt_addr_r} myvirt.dtb
fatload virtio 0:1 ${ramdisk_addr_r} rootfs.cpio.gz
setenv initrd_size ${filesize} #用于后续加载时配置fs大小
```

4. 运行内核

```shell
setenv bootargs "console=ttyAMA0 rdinit=/init"
#booti 内核地址 initramfs地址:大小 设备树地址
booti ${kernel_addr_r} ${ramdisk_addr_r}:${initrd_size} ${fdt_addr_r}
```

### 小结

本章后出现了一些问题，请看[下一章](./linux内核实践-qemu模拟篇问题侧01.md)
