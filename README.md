# Hyper‑V VLESS Android Guide

一个面向 Windows 新手的 Agent Skill。从购买 Linux VPS、启用 Hyper‑V 开始，带你把 Windows 来宾配置成通过指定 VLESS 节点出网的环境，再在来宾里用命令行创建带 Google Play 的 Android 虚拟设备（AVD）。

## 开始搭建

1. 下载或克隆整个仓库目录，在支持 Agent Skills 的客户端中加载 `hyperv-vless-android-guide`。`SKILL.md`、`references/` 和 `assets/` 保持在同一层。
2. 调用技能并告诉 Agent 目前做到哪一步，以及目标电脑的 Windows 版本和 CPU 类型。命令会按宿主机、Windows 来宾和 Linux VPS 标注，PowerShell 示例可逐行复制。

```text
$hyperv-vless-android-guide 我还没有 VPS，也没有启用 Hyper-V。请从电脑预检开始，带我搭建使用全局代理的 Windows 来宾和 Google Play AVD。
```

也可以直接从 [SKILL.md](SKILL.md) 阅读，再打开对应阶段的指南。

## 搭建流程

| 阶段 | 指南 |
| --- | --- |
| 检查电脑、启用 Hyper‑V、从官方 ISO 安装 Windows 来宾 | [Hyper‑V 预检与 Windows 来宾](references/hyperv.md) |
| 购买 VPS、创建 VLESS‑REALITY 节点、转换并导入宿主机 Clash | [Linux VPS 和宿主机 Clash](references/vps-clash.md) |
| 分配实际内网地址和端口、切换内部交换机、配置来宾全局 TUN 与 DNS | [内部交换机与来宾 TUN](references/isolation.md) |
| 核对 WHPX，用 SDK 命令行工具创建并启动 Google Play AVD | [Google Play AVD](references/android-avd.md) |
| 根据目标电脑和驱动尝试 GPU‑P，并验证图形效果 | [可选 GPU‑P 实验](references/gpu-p.md) |

将 [宿主机入口模板](assets/host-listener.yaml) 和 [来宾 TUN 模板](assets/guest-tun.yaml) 中的占位符换成目标环境实测的参数。现有 VLESS 链接和凭据由使用者在本机保管。

## 怎样验收

先分别验证宿主机 VLESS、来宾 SOCKS5、来宾 TUN 和 AVD 联网。Windows 初装时可临时联网，切到内部交换机后再验收隔离。按指南检查宿主机切换模式、代理停止和重启后的表现。需要连显式 SOCKS5 请求也断开时，在停用来宾 TUN 前先断开来宾的唯一网卡。 [隔离验收与重启](references/isolation.md#验收与重启)

Android 模拟器在 Hyper‑V 来宾内的加速能力以目标电脑实测为准。WHPX 或 AVD 未通过时，保留已经通过的 Windows 来宾和代理配置，按对应指南排查。 [嵌套虚拟化与 WHPX](references/android-avd.md#排查嵌套虚拟化和-whpx)
