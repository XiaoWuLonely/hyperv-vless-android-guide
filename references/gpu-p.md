# 可选 GPU-P 实验

先用基本显示跑通来宾、代理和可用的 Android 基线。GPU-P 是显示优化。只在使用者要尝试、目标机能够列出适配器、并找到与实际系统和驱动匹配的方案时继续。

Microsoft 的 Hyper-V GPU-P 公开支持范围针对列出的服务器系统、设备和驱动。普通 Windows 客户端电脑的做法属于实验，即使能列出设备，也需要逐项实测。厂商、固件、驱动、Hyper-V 配置版本和来宾兼容性会影响结果。 [Microsoft GPU 支持边界](https://learn.microsoft.com/en-us/troubleshoot/windows-server/virtualization/troubleshoot-hyper-v-gpu-assignment-partitioning-passthrough-issues) · [分配 GPU 分区](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/partition-assign-vm-gpu)

## 确认可分区设备

**Windows 宿主机管理员 PowerShell，只读。** 从输出确认实际 VM、设备和设备路径。记录修改前的 MMIO 与缓存设置。VM 存在已有 GPU 绑定时先核对需要保留的内容。

```powershell
$VmName = Read-Host '实际 VM 名称'; $VmBefore = Get-VM -Name $VmName -ErrorAction Stop | Select-Object Name,State,Generation,Version,GuestControlledCacheTypes,LowMemoryMappedIoSpace,HighMemoryMappedIoSpace; $VmBefore
```

```powershell
Get-VMHostPartitionableGpu | Select-Object Name,PartitionCount,ValidPartitionCounts; Get-VMGpuPartitionAdapter -VMName $VmName
```

```powershell
Get-CimInstance Win32_PnPSignedDriver | Where-Object DeviceClass -eq 'DISPLAY' | Select-Object DeviceName,InfName,DriverVersion,Manufacturer
```

可分区设备列表为空时，核对厂商的系统、固件和驱动条件。仍不满足则保留基本显示。确认设备后，正常关闭 VM。在**宿主机管理员 PowerShell**使用查询结果中目标设备的完整 `Name`。根据适配方案核对当前支持的参数。

```powershell
$GpuInstancePath = Read-Host '实际可分区 GPU 的 Name'; $NewGpuAdapter = Add-VMGpuPartitionAdapter -VMName $VmName -InstancePath $GpuInstancePath -Passthru -ErrorAction Stop
```

仅在目标设备的配置方案明确要求 MMIO 与缓存设置时填写。`LowMemoryMappedIoSpace` 与 `HighMemoryMappedIoSpace` 用该方案要求的数值和单位，下面输入按字节。不确定时先保持已记录的 VM 设置。

```powershell
$LowMmio = [uint64](Read-Host '已查证的低 MMIO 字节数'); $HighMmio = [uint64](Read-Host '已查证的高 MMIO 字节数'); $CacheTypes = [bool]::Parse((Read-Host '已查证的 GuestControlledCacheTypes true 或 false')); Set-VM -VMName $VmName -LowMemoryMappedIoSpace $LowMmio -HighMemoryMappedIoSpace $HighMmio -GuestControlledCacheTypes $CacheTypes -ErrorAction Stop
```

## 给来宾准备匹配的驱动

正式支持的配置按厂商说明使用匹配的宿主/来宾驱动或 vGPU 驱动包。实验配置若明确需要同步主机包，先用设备、当前 INF 和驱动版本定位真正使用的目录，再查该方案要求哪些文件。`pnputil /enum-drivers` 和当前版本支持的文件枚举功能可用于核对。Intel、AMD 或 NVIDIA 的包由实际设备决定。

来宾已经启动并能登录时，可在不改变来宾网卡的情况下用 PowerShell Direct 送文件。**Windows 宿主机管理员 PowerShell。** 让使用者在凭据窗口填来宾账户与密码。目的目录由对应 GPU-P 指南确定。若实验路线用 `HostDriverStore\FileRepository`，仍需保持确实匹配的包目录层次和文件集合。先把待同步内容放到使用者选择的暂存目录逐项核对。

```powershell
$GuestSession = New-PSSession -VMName $VmName -Credential (Get-Credential) -ErrorAction Stop
```

```powershell
$DriverSource = Read-Host '已经核对的宿主机文件或包目录'; $GuestDestination = Read-Host '匹配驱动方案要求的来宾目标目录'; Copy-Item -LiteralPath $DriverSource -Destination $GuestDestination -ToSession $GuestSession -Recurse -ErrorAction Stop
```

```powershell
Remove-PSSession -Session $GuestSession
```

检查来宾端的目录层次与版本，再按该设备方案安装或启用。在首次复制前确认目的路径和现有驱动是否需要保留。 [Microsoft PowerShell Direct 文件传输](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/powershell-direct#copy-files-with-new-pssession-and-copy-item) · [PnPUtil 参数](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax)

## 实测效果与回退

正常启动来宾。检查设备管理器里的匹配设备与驱动状态，并在 Edge 打开 `edge://gpu`，核对使用的渲染器和硬件加速状态。需要 AVD 硬件图形时，对同一个已能运行的 AVD 试用 Emulator 当前支持的 `-gpu host`，再核对冷启动、Play 商店和网络。GPU 出现在设备管理器、Edge 实际硬件渲染、AVD 加速和远程桌面硬件编码是不同的证据。

分配 GPU 分区后，某些宿主、来宾和驱动组合会拒绝生产检查点。分配、改动与回退时安排正常关机，保留已记录的原始参数。图形异常时先让来宾回到基础显示，把 AVD 恢复到已验证的软件图形模式。如果确认问题来自本次新加的分区，关机后在**宿主机管理员 PowerShell**只移除当前会话中记录的这个分区对象。若重开过终端，先重新查询，辨认出本次新增的具体适配器后再选择。 [移除 GPU 分区适配器](https://learn.microsoft.com/en-us/powershell/module/hyper-v/remove-vmgpupartitionadapter)

```powershell
Remove-VMGpuPartitionAdapter -VMGpuPartitionAdapter $NewGpuAdapter -ErrorAction Stop
```

仅在本次改过 MMIO 与缓存设置的情况下，在同一个**宿主机**窗口恢复记录值。恢复后重测基本显示和隔离网络。

```powershell
Set-VM -VMName $VmName -LowMemoryMappedIoSpace $VmBefore.LowMemoryMappedIoSpace -HighMemoryMappedIoSpace $VmBefore.HighMemoryMappedIoSpace -GuestControlledCacheTypes $VmBefore.GuestControlledCacheTypes -ErrorAction Stop
```
