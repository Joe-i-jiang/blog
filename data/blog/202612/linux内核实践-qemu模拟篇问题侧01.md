---
title: linux内核实践-qemu模拟篇问题侧01
date: '2026-12-09'
lastmod: '2026-12-17'
tags: ['笔记', 'qemu', 'uboot']
draft: false
summary: '学习linux内核，通过qemu模拟实践方式，学习从启动到应用层的整个过程'
authors: ['default']
---

## uboot启动内核卡死排查

```qemu
=> setenv bootargs "console=ttyAMA0 rdinit=/init"
=> printenv boot
  boot_targets bootargs bootcmd bootdelay
=> printenv bootargs
bootargs=console=ttyAMA0 rdinit=/init
=> booti ${kernel_addr_r} ${ramdisk_addr_r}:${initrd_size} ${fdt_addr_r}
## Flattened Device Tree blob at 47000000
   Booting using the fdt blob at 0x47000000
Working FDT set to 47000000
   Loading Ramdisk to 7d457000, end 7d58073a ... OK
   Loading Device Tree to 000000007d452000, end 000000007d456d5c ... OK
Working FDT set to 7d452000

Starting kernel ...
```

前面遇到的主要是三个问题：

1. Linux 启动过程中没有串口日志，无法判断故障位置。
2. 设备树与 QEMU 当前模拟的硬件环境可能不匹配，导致内核访问外设时崩溃。
3. U-Boot 没有正确传递 initramfs 的长度，导致 Linux 找不到根文件系统。

这三个问题都值得理解，因为它们在实际 BSP 开发中也可能遇到。但具体的调试参数、寄存器地址、内存重定位算法等，现阶段没有必要深入研究或记忆。

## 内存地址

之前执行过：

```
setenv kernel_addr_r 0x40400000
setenv fdt_addr_r 0x47000000
setenv ramdisk_addr_r 0x48000000
```

首先，`setenv` 只是设置 U-Boot 的环境变量，**它不会分配内存，也不会向内存写入数据。**

真正写入内存的是：

```
fatload virtio 0:1 ${kernel_addr_r} Image
```

这个命令相当于：

```
// 伪代码
read_file_from_disk("Image", 0x40400000);
```

`fatload` 各个参数的含义：

| 参数               | 含义                     |
| ------------------ | ------------------------ |
| `fatload`          | 从 FAT 文件系统读取文件  |
| `virtio`           | 磁盘设备接口类型         |
| `0:1`              | 第 0 个设备，第 1 个分区 |
| `${kernel_addr_r}` | 写入内存的起始地址       |
| `Image`            | 需要读取的文件           |

## 为什么卡在 Starting kernel

最开始只设置了：

```
setenv bootargs "console=ttyAMA0 rdinit=/init"
```

后来增加到了：

```
setenv bootargs "console=ttyAMA0,115200 earlycon=pl011,mmio32,0x09000000 rdinit=/init ignore_loglevel loglevel=8"
```

这里的 `bootargs` 是 U-Boot 传递给 Linux 的内核命令行参数，不是 U-Boot 自己的运行参数。

### console 和 earlycon 的区别

Linux 内核刚开始运行的时候，正式的串口驱动还没有完成初始化。

这就产生了一个问题：如果内核在串口驱动初始化之前崩溃，我们可能什么都看不到。

所以 Linux 提供了 early console。

具体参数：

| 参数              | 含义                       | 学习优先级 |
| ----------------- | -------------------------- | ---------- |
| `console=ttyAMA0` | 使用正式串口控制台         | 高         |
| `115200`          | 串口波特率                 | 低         |
| `earlycon`        | 开启早期控制台             | 高         |
| `pl011`           | ARM PL011 串口控制器类型   | 了解即可   |
| `mmio32`          | 使用 32 位 MMIO 访问方式   | 了解即可   |
| `0x09000000`      | UART 寄存器物理基地址      | 不用记忆   |
| `ignore_loglevel` | 不按日志级别过滤控制台日志 | 低         |
| `loglevel=8`      | 提高控制台日志输出级别     | 低         |

这些都是 Linux 内核提供的启动参数。

`earlycon` 为什么需要提供硬件地址：此时正式串口驱动尚未完成初始化，早期控制台可以通过已知的寄存器地址直接操作 UART。

而 `ignore_loglevel` 和 `loglevel=8` 一起使用实际上有些冗余。

成功日志也验证了这个切换过程：

```
earlycon: pl11 at MMIO32 0x0000000009000000
printk: legacy bootconsole [pl11] enabled

... 内核初始化 ...

printk: console [ttyAMA0] enabled
printk: legacy bootconsole [pl11] disabled
```

## 为什么原来的设备树会导致内核崩溃

这是前面最有学习价值的问题，而且我进一步查阅了 QEMU 6.2.0 的源码，找到了一个很可能是真正根因的地方。

之前你使用的是：

```
myvirt.dtb
```

这个设备树来源于之前 QEMU 直接启动 Linux 的实验。

但是现在 QEMU 使用了：

```
-bios u-boot/u-boot.bin
```

你可能认为只是启动方式改变了，硬件还是一样的。

**实际上 QEMU 可能会根据启动方式创建不同的虚拟硬件。**

QEMU 6.2.0 的 `hw/arm/virt.c` 中存在这样的判断（简化后）：

```
if (has_ged && aarch64 &&
    firmware_loaded && virt_is_acpi_enabled(vms)) {
    // 创建 ACPI GED 设备
} else {
    // 创建 GPIO 设备
}
```

也就是说，是否加载固件、是否启用 ACPI 等条件，会影响 GPIO 设备是否被创建。

这与我们之前的故障高度吻合。

**之前：直接启动 Linux**

QEMU -> 可能创建 PL061 GPIO -> myvirt.dtb -> 保留 GPIO 硬件描述

**现在：U-Boot 启动**

QEMU -> 可能改为创建 ACPI GED -> 旧 myvirt.dtb -> 仍然描述 GPIO

此时 Linux 根据旧设备树，认为 GPIO 存在，于是执行类似这样的操作：

```
// 简化后的伪代码
base = ioremap(0x09030000, 0x1000);

id = readl(base + ID_REG_OFFSET);
```

但是 QEMU 实际上可能没有模拟这个设备，最终出现：

```
synchronous external abort
```

为什么 `ioremap()` 没有直接报错？

因为 `ioremap()` 的主要职责是建立 MMIO 地址映射，而不是验证这个物理地址背后是否真的存在可访问的硬件。真正读取寄存器时，才可能发生总线异常。

这也解释了之前的调用栈：

```
of_platform_populate
    └── of_platform_bus_create
        └── amba_device_add
            └── amba_read_periphid
                └── 访问寄存器异常
```

需要说明的是，GPIO 与 ACPI GED 的切换是目前非常合理的根因解释，但我们没有实际对比两份 DTB，因此还不能视为完全验证。

### 为什么换成 0x40000000 就好了？

```
booti ${kernel_addr_r} ${ramdisk_addr_r}:${initrd_size} 0x40000000
```

这里的 `0x40000000` 存放的是本次 QEMU 启动时，根据当前硬件配置生成的设备树。

不是因为这个地址有什么特殊的修复能力，而是因为**这份设备树描述的是当前实际存在的硬件。**

至于 AMBA 总线如何识别 PID/CID、ACPI GED 的内部实现，目前可以跳过。

## 为什么 initrd_size 不设置就无法启动

之前执行：

```
fatload virtio 0:1 ${ramdisk_addr_r} rootfs.cpio.gz
```

文件已经成功读入内存。

但读入内存之后，只知道起始地址还不够，还需要知道文件的长度。

例如 C 语言中：

```
void process_buffer(void *buf, size_t len);
```

只传递指针，不传递长度，对于一个没有其他外部长度描述的数据块，就无法确定数据范围。

所以 U-Boot 的 `booti` 命令格式为：

```
booti 内核地址 initramfs地址:长度 设备树地址
```

对于我们这种原始 initramfs 文件，需要显式传递长度。

### filesize 从哪里来？

每次执行 `fatload`，U-Boot 都会更新环境变量 `filesize`，记录本次读取的文件大小。

```
fatload virtio 0:1 ${kernel_addr_r} Image
# filesize = Image 的大小

fatload virtio 0:1 ${ramdisk_addr_r} rootfs.cpio.gz
# filesize = rootfs.cpio.gz 的大小

setenv initrd_size ${filesize}
# 保存 rootfs.cpio.gz 的大小
```

如果后面再读取其他文件，`filesize` 就会被覆盖，所以之前专门使用了 `initrd_size` 保存。

不过，如果 initramfs 是最后一个加载的文件，也可以直接使用 `${filesize}`，不需要额外创建变量。

### U-Boot 如何把这些信息告诉 Linux？

对于 ARM64，U-Boot 启动 Linux 时会将设备树的物理地址通过寄存器 `x0` 传递给内核。

设备树的 `/chosen` 节点则可以携带这些启动信息：

```
chosen {
    bootargs = "console=ttyAMA0 rdinit=/init";

    linux,initrd-start = ...;
    linux,initrd-end = ...;
};
```

因此设备树不仅可以描述硬件，也可以携带 Bootloader 传递给内核的启动信息。

之前 initramfs 长度为 0，Linux 自然无法获得其中的 `/init`。

## 实际上可以简化成什么样？

去掉不必要的调试参数、未使用的地址变量和中间变量，当前启动过程可以简化为：

```
virtio scan

setenv ramdisk_addr_r 0x48000000

fatload virtio 0:1 ${kernel_addr_r} Image
fatload virtio 0:1 ${ramdisk_addr_r} rootfs.cpio.gz

setenv bootargs "console=ttyAMA0 rdinit=/init"

booti ${kernel_addr_r} ${ramdisk_addr_r}:${filesize} 0x40000000
```

这套精简命令符合当前启动方式，但尚未实际运行验证。正常情况下不再需要 earlycon；如果后续发生早期启动异常，再添加即可。

甚至 `rdinit=/init` 也是可以省略的，因为 Linux 默认就会尝试执行 initramfs 中的 `/init`。不过为了明确启动流程，我建议暂时保留。

## 流程小结

**Bootloader → 设备树 → 设备枚举 → MMIO 映射 → 寄存器访问 → 内核异常。**

这部分值得理解，其他为了排查故障而临时增加的参数，不必专门花时间学习和记忆。
