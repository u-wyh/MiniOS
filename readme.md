# MiniOS

从 Linux 用户态 Shell 到 QEMU 裸机内核的操作系统教学项目。两个阶段各有独立的构建入口。

| 阶段 | 演示内容 | 环境 |
| --- | --- | --- |
| [Phase 1](phase1/readme.md) | 用户态 Shell、管道、重定向、后台任务与机制模拟 | Linux、g++、GNU Make |
| [Phase 2](phase2_kernel_os/readme.md) | 32 位 x86 内核、VGA、键盘中断与用户态程序 | GCC、GNU ld、NASM、QEMU |

## 用户态演示

```sh
make -C phase1 run
```

出现 `MiniOS>` 之后，输入 `help` 查看内建命令。

## 裸机演示

```sh
make -C phase2_kernel_os run
```

QEMU 运行构建出的内核。阶段说明、启动流程与后续任务见 [初始规划](docs/project-plan.md) 和 [内核文档](phase2_kernel_os/readme.md)。
