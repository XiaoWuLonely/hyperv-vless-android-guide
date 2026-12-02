# Hyper-V 预检与 Windows 来宾

## 在购买 VPS 前

**Windows 宿主机 PowerShell，只读。** 确认是真正承载 Hyper-V 的电脑，并记录版本、架构、CPU、内存和目标卷剩余空间。已经加载的虚拟机监控程序会让 `systeminfo` 改为显示检测到 hypervisor，结合固件设置和下面的功能状态判断。

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption,Version,BuildNumber,OSArchitecture
```

```powershell
Get-CimInstance Win32_Processor | Select-Object Name,Manufacturer,Architecture,VirtualizationFirmwareEnabled,SecondLevelAddressTranslationExtensions
```

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object TotalPhysicalMemory
```

```powershell
Get-Volume | Where-Object DriveLetter | Select-Object DriveLetter,SizeRemaining,Size
```

```powershell
systeminfo.exe
```

- 以 Microsoft 当前支持的版本为准。普通 PC 主线是支持 Hyper-V 的 x64 Windows Pro 或 Enterprise。Home 上先解决版本条件。固件中的 VT-x 或 AMD-V/SVM、SLAT 和内存容量要实际满足。固件菜单按机器厂商文档查找。 [安装 Hyper-V](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/install-hyper-v)
- Android 分支还需要嵌套虚拟化。Microsoft 列出的 Intel 条件是 VT-x/EPT、Windows 10 或 Server 2016 起、VM 配置版本至少 8.0。AMD EPYC/Ryzen 或更新需要 Windows 11 或 Server 2022 起、VM 配置版本至少 9.3。Windows on ARM 单独核对每层支持。Android 官方当前 Windows 模拟器路径面向 x64 Intel/AMD。遇到来宾加速条件不足，先告诉使用者哪部分可完成，再决定是否继续搭建。 [Hyper-V 嵌套前提](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/enable-nested-virtualization#prerequisites) · [Android Windows 要求](https://developer.android.com/studio/install#windows)
- 先保证宿主仍有足够资源，再按实际 Windows 版本和 AVD 镜像留空间。Windows 11 来宾要求第 2 代、Secure Boot 与 vTPM、至少 2 vCPU、4 GB RAM 和 64 GB 磁盘。这是 Windows 的准入线，运行 Android 模拟器还要按实际镜像和使用情况留余量。 [Windows 11 虚拟机要求](https://learn.microsoft.com/en-us/windows/whats-new/windows-11-requirements#virtual-machine-support)

## 启用 Hyper-V 并安装 Windows

**Windows 宿主机管理员 PowerShell。** 也可在「启用或关闭 Windows 功能」启用 Hyper-V。根据系统提示安排重启。

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
```

重启后打开 Hyper-V 管理器。若界面或命令仍不可用，先核对组件和固件状态。**Windows 宿主机 PowerShell，只读。**

```powershell
Get-VMHostSupportedVersion
```

1. 从 [Microsoft 官方下载站](https://www.microsoft.com/en-us/software-download/windows11) 取得与来宾架构匹配的 ISO。Hyper-V 管理器新建第 2 代虚拟机，填写自己的名称与存储位置，按上面的资源检查选择容量。磁盘即使设为动态扩展，宿主机也要留足实际空间。
2. 在 VM 设置中启用 Secure Boot，按来宾要求启用 vTPM，加载实际 ISO。初装允许用 `Default Switch` 或使用者选择的可联网交换机。个人用途的 Windows 11 Pro 和 Home 首次设置通常需要联网和 Microsoft 账号，由使用者在界面完成。 [Windows 11 规格](https://www.microsoft.com/en-us/windows/windows-11-specifications)
3. 在 Hyper-V 管理器右键目标 VM，选择「连接」，用 VMConnect 基本会话安装并确认能登录桌面。准备两边的 [Clash Verge Rev](https://www.clashverge.dev/install.html)，来宾至少准备好可启动的客户端。后续切交换机时用 VMConnect 操作，基于原 IP 的远程桌面会断。 [VMConnect](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/virtual-machine-connection)

进入 [VPS 和宿主机 Clash](vps-clash.md)。初装用的直联网仅用于准备，隔离验收从切到 [内部交换机](isolation.md) 开始。切换后需要传文件时，可用有权限的 VMConnect 增强会话、数据 ISO 或 PowerShell Direct。
