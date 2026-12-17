---
title: linux内核实践-qemu模拟篇02
date: '2026-12-09'
lastmod: '2026-12-17'
tags: ['笔记', 'qemu', 'uboot']
draft: false
summary: '学习linux内核，通过qemu模拟实践方式，学习从启动到应用层的整个过程。由于上一个是使用qemu去启动uboot，再用uboot启动内核，直接将fs通过cpio解包到内存中，本章学习通过挂载ext方式加载fs，不需要将整个fs加载到内存中'
authors: ['default']
---

## QEMU
