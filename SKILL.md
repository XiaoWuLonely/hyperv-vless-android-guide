---
name: hyperv-vless-android-guide
description: 指导 Windows 新手从零搭建 Linux VPS 的 VLESS 节点、使用 Clash Verge Rev 或 Mihomo 为 Hyper-V Windows 来宾提供全局代理和断网保护，并在来宾内用命令行创建含 Google Play 的 Android AVD。适用于首次搭建和逐段验收，含可选 GPU-P 实验。
---

# 从零搭建 Hyper-V 全局代理和 Google Play AVD

带使用者逐段完成。根据使用者提供的信息和只读检查确定当前阶段。只询问会改变下一步且无法查到的条件。给新手明确指出当前窗口、执行身份、要填的参数、预期结果和失败后的下一步。每段验收通过后继续，已经验收的步骤可以跳过。

## 机器与参数

统一叫法为「Windows 宿主机」「Hyper-V Windows 来宾」「Linux VPS」「Android AVD」。每个要运行的命令都标明机器。PowerShell 以 Windows PowerShell 5.1 可复制的一行命令为单位。把命令用到的变量先赋值，并保持在同一终端。Linux 命令都在 VPS 的 SSH 会话执行。

从目标环境获取 Windows 版本、CPU 和 GPU、实际可用内存和磁盘、虚拟机配置版本和网卡、网段、端口、文件位置、VLESS 节点名称和 Android 镜像 ID。参数表可在会话里维护，模板保留占位符。让使用者在自己的电脑或 VPS 上输入账户、密钥和节点链接。交付物、试验数据和回显使用虚构值或脱敏值。

## 搭建顺序

1. 阅读 [Hyper-V 预检与 Windows 来宾](references/hyperv.md)。在购买 VPS 前检查基本虚拟化能力，并指出嵌套虚拟化的条件。Windows 初装可以使用 `Default Switch` 或用户选定的可联网交换机，指导到来宾进入桌面和准备工具即可。
2. 读 [VPS 与宿主机 Clash](references/vps-clash.md)。引导使用者自选 Linux VPS，在授权的机器上按实际版本部署 `233boy/sing-box` 并确认 VLESS‑REALITY 节点。默认使用指定网页转换器，使用者也可以自行选择让 Agent 转换。确认该节点在宿主机握手成功。
3. 读 [内部交换机与来宾 TUN](references/isolation.md)。用 [宿主机专用入口模板](assets/host-listener.yaml) 和 [来宾 TUN 模板](assets/guest-tun.yaml) 配置真实地址。切换后按清单逐项验收，记录未通过或未测的项目。
4. 读 [命令行 Google Play AVD](references/android-avd.md)。只在来宾内安装需要的 SDK 工具、模拟器与 Google Play 镜像。用 `emulator` 启动，用 `adb` 检查目标设备。WHPX 或 AVD 冷启动失败时，在来宾内定位问题并报告阻塞，保留已通过的隔离。
5. 仅当使用者希望进一步尝试显卡加速时，读 [GPU-P 实验分支](references/gpu-p.md)。先完成基本显示和其他可用功能的验收。按实际硬件选择驱动和分区配置，记录变更前的状态，出问题时回到基本显示。

## 验收口径

- 初装联网期结束后，来宾只连目标内部交换机。宿主机在这条链路上只向来宾提供一个公网转发入口。本方案通过 SOCKS5 使用该入口，它始终走已经验证的实际代理节点，来宾 TUN 和 DNS 经同一入口。
- 分别验证 VPS 节点握手、来宾显式 SOCKS5、来宾 TUN 和 AVD。实测宿主机模式切换、停止宿主机内核、停用来宾 TUN 与重启。停用 TUN 后，使用普通网络设置的应用应断外网。需要连显式 SOCKS5 也断开时，先断开来宾的唯一网卡，详见隔离验收。可用的 IPv6、DNS 和 UDP 按实际配置验证。
- 说明哪些是文档条件、哪些是目标机器的实测。遇到缺少兼容硬件、端口不可用、节点不可达或直连测试成功，停止该阶段并定位原因。外部购买、安装、重启、网络切换和驱动变更由使用者按步骤操作。
