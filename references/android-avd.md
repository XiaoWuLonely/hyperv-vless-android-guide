# 在 Hyper-V Windows 来宾里用命令行创建 Google Play AVD

先完成 [来宾隔离与 TUN 验收](isolation.md)。工具与模拟器进程均运行在这台来宾里，SDK 下载和 Android 的外连继续使用来宾的代理。`emulator` 负责启动 Android 虚拟设备，`adb` 用于选择、连接及查看 Android 设备。

## 排查嵌套虚拟化和 WHPX

Microsoft 的 Android 加速文档允许有嵌套虚拟化的 Windows VM 尝试硬件加速，Google 的通用加速文档写明加速 Emulator 需在物理宿主机。把这套组合当作需要目标机实测的路径。Android 主线采用 Windows Hypervisor Platform（WHPX）。GPU-P 是另一项图形能力，配置它不能让 CPU 嵌套虚拟化变得可用。 [Microsoft Android 加速](https://learn.microsoft.com/en-us/dotnet/maui/android/emulator/hardware-acceleration) · [Google 加速限制](https://developer.android.com/studio/run/emulator-acceleration#restrictions) · [Hyper-V 嵌套条件](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/enable-nested-virtualization#prerequisites)

**Windows 宿主机管理员 PowerShell。** 记下目标 VM 和现有设置，安排来宾正常关机。在已核对 Intel 或 AMD、固件、主机版本、VM 配置版本满足条件后才暴露虚拟化扩展。

```powershell
$VmName = Read-Host '实际 Hyper-V 虚拟机名'; Get-VM -Name $VmName | Select-Object Name,State,Generation,Version; Get-VMProcessor -VMName $VmName | Select-Object ExposeVirtualizationExtensions
```

```powershell
Set-VMProcessor -VMName $VmName -ExposeVirtualizationExtensions $true -ErrorAction Stop
```

**Windows 来宾管理员 PowerShell。** VM 启动后查询或启用「Windows 虚拟机监控程序平台」。启用后正常重启来宾，登录后确认 TUN 已恢复。

```powershell
Get-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform
```

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform -All -NoRestart
```

## 安装精简 SDK 工具

在**来宾**选择一个有写权限且空间足够的 SDK 目录。只下载官方命令行工具和运行所需的 Java。若还没有 JDK，可从 [Microsoft OpenJDK 下载页](https://learn.microsoft.com/en-us/java/openjdk/download) 取得适合来宾架构、符合当前 SDK 工具要求的 Windows JDK。将 ZIP 内 `cmdline-tools` 下的 `bin`、`lib` 等内容放在 `SDK根目录\cmdline-tools\latest`，让 `sdkmanager.bat` 实际位于下方命令的位置。Google 某些版本会引导到新的 Android CLI，参考当期官方命令。以下步骤适用于仍提供 `sdkmanager` 与 `avdmanager` 的版本。 [仅命令行工具下载](https://developer.android.com/studio#command-line-tools-only) · [sdkmanager](https://developer.android.com/tools/sdkmanager) · [avdmanager](https://developer.android.com/tools/avdmanager)

**Windows 来宾 PowerShell。** 以下变量留在同一个窗口，填实际 SDK/JDK 路径。

```powershell
$SdkRoot = Read-Host '来宾 SDK 根目录完整路径'; $env:ANDROID_HOME = $SdkRoot; $SdkManager = Join-Path $SdkRoot 'cmdline-tools\latest\bin\sdkmanager.bat'; $AvdManager = Join-Path $SdkRoot 'cmdline-tools\latest\bin\avdmanager.bat'; $Emulator = Join-Path $SdkRoot 'emulator\emulator.exe'; $Adb = Join-Path $SdkRoot 'platform-tools\adb.exe'
```

```powershell
Test-Path -LiteralPath $SdkManager; Test-Path -LiteralPath $AvdManager
```

有需要时在**同一个来宾窗口**设置适配版本的 JDK，或用该行核对现有 Java。

```powershell
$env:JAVA_HOME = Read-Host '匹配工具版本的实际 JDK 根目录'; & (Join-Path $env:JAVA_HOME 'bin\java.exe') -version
```

在**来宾**确认 `sdkmanager` 能启动，然后安装 Emulator 与 Platform-Tools。操作许可提示由使用者阅读并选择。镜像较大，CPU 加速检查通过后再下载。

```powershell
& $SdkManager "--sdk_root=$SdkRoot" --version
```

```powershell
& $SdkManager "--sdk_root=$SdkRoot" --install 'platform-tools' 'emulator'
```

若安装器要求单独处理许可证，在**来宾**执行并按实际提示操作，然后重新检查包状态。

```powershell
& $SdkManager "--sdk_root=$SdkRoot" --licenses
```

## 建立和冷启动 AVD

**Windows 来宾 PowerShell。** 用实际 SDK 路径下的 Emulator 验证 WHPX。若系统已能运行另一个 `emulator` 命令，对照实际文件路径和版本，确保在检查这一份 SDK。

```powershell
Test-Path -LiteralPath $Emulator; Get-Command emulator -ErrorAction SilentlyContinue | Select-Object Source
```

```powershell
& $Emulator -version; & $Emulator -accel-check
```

加速检查失败时，回查宿主 `ExposeVirtualizationExtensions`、VM 配置版本和来宾功能状态，确认来宾在启用功能后确实重启过。可在**来宾管理员 PowerShell**只读查看启动时间和当前启动项。如果 `hypervisorlaunchtype` 显示为 `Off`，核对它是否由用户或组织策略设置，按实际系统处理后再次调用 `-accel-check`。保留完整的错误与 Emulator 版本。仍失败时保留已验收的代理和隔离，Android 分支停在来宾内。

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object LastBootUpTime; bcdedit.exe /enum '{current}'
```

WHPX 可用后，回到**设置了 SDK 变量的来宾 PowerShell**查看稳定渠道列表。系统镜像从列表抄完整的 `system-images;android-API;google_apis_playstore;ABI` ID，选实际可运行的 ABI。在 x64 Windows 来宾通常选当前支持的 `x86_64`。Google APIs 标签表示 Google Play services，创建带商店的手机要选 Google Play 标签并用包名实测。 [Google Play 与 Google APIs 镜像](https://developer.android.com/studio/run/managing-avds#hardware-profile)

```powershell
& $SdkManager "--sdk_root=$SdkRoot" --list --channel=0
```

```powershell
$ImageId = Read-Host '稳定渠道列表里的完整 Google Play 镜像 ID'; & $SdkManager "--sdk_root=$SdkRoot" --install $ImageId
```

在**同一个来宾窗口**从设备列表确定对应 Phone 预设 ID。

```powershell
& $AvdManager list device
```

核对安装的镜像和设备 ID。取一个独立 AVD 名称。若当前 `create avd` 的设备选项有变，用 `avdmanager --help` 和 Google 的当前命令说明核对。已有同名 AVD 时保留其数据并给新实例改名。

```powershell
$AvdName = Read-Host '新 AVD 名称'; $DeviceId = Read-Host '设备列表里的实际手机预设 ID'; & $AvdManager create avd -n $AvdName -k $ImageId -d $DeviceId
```

```powershell
& $Emulator -list-avds
```

**Windows 来宾 PowerShell。** 第一次用软件图形渲染冷启动，隔离 GPU-P 带来的变量。`-gpu software` 只选择图形渲染。`-accel on` 依然要求 CPU 虚拟化加速。若当前 Emulator 不支持图形参数，先用该版本的 `-help-gpu` 查询可用模式。避免将 CPU 软件模拟当作保证能跑的后备方案。 [图形加速模式](https://developer.android.com/studio/run/emulator-acceleration#configure-graphics-acceleration) · [命令行选项](https://developer.android.com/studio/run/emulator-commandline)

```powershell
& $Emulator -avd $AvdName -accel on -gpu software -no-snapshot
```

## 验收 Android 和断网行为

另开**来宾 PowerShell**，从 ADB 列表选本次 AVD 的实际序列号。`adb devices` 显示 `device` 只说明连接通了，继续核对 Android 开机完成，并在模拟器窗口看到桌面和实际 Play Store。

```powershell
$SdkRoot = Read-Host '来宾 SDK 根目录完整路径'; $Adb = Join-Path $SdkRoot 'platform-tools\adb.exe'; & $Adb devices -l
```

```powershell
$Serial = Read-Host '本次 AVD 的实际 adb 序列号'; & $Adb -s $Serial shell getprop sys.boot_completed; & $Adb -s $Serial shell pm path com.android.vending
```

系统开机完成应返回 `1`，商店包应返回 APK 路径。打开 Play Store 确认页面可以加载。仅当需要账户下载时，由使用者自己在模拟器界面登录。来宾断网时重复已经成功的未缓存验证动作，商店的静态页面和离线缓存可以仍显示。 [ADB](https://developer.android.com/tools/adb) · [Android 模拟器网络](https://developer.android.com/studio/run/emulator-networking)

在 AVD 的浏览器打开已被允许使用的 HTTPS 出口检测页，核对宿主机专用入口的连接记录。

退出宿主机 Clash 内核时重试新的公网请求，预期失败。恢复宿主机后再关闭来宾 TUN，检查使用默认网络设置的 AVD 也无法访问公网。需要停用来宾 TUN 并切断所有显式代理时，按 [隔离验收](isolation.md#验收与重启) 先断开唯一网卡。恢复后再验证可用。若桌面或商店无法启动，回看 WHPX、ABI、选中的 Play 镜像和启动日志。若仅网络失败，先复核来宾的 TUN 和 DNS，再核对 AVD 内的网络状态与 Android 私人 DNS。任何异常分支都继续在来宾中诊断，保持来宾的公网隔离。
