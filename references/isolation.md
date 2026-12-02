# 内部交换机与来宾 TUN

在宿主机可用指定 VLESS 节点出网、来宾 Clash 已准备好、VMConnect 能登录目标 VM 后开始。先完成明确的地址计划，随后用内部交换机切断初装的外部出口。

## 选地址和端口

**Windows 宿主机管理员 PowerShell，只读。** 开一个管理员窗口，把后续宿主机命令和变量都留在这个窗口。同时查看物理网络、VPN、WSL、容器和其它虚拟交换机正在使用的地址。选一个未占用的 RFC 1918 网段，用两个不同静态 IPv4 分配给宿主机和来宾。按现有路由前缀覆盖的实际地址范围判断重叠。`0.0.0.0/0` 是通用默认路由，判断占用网段时跳过。若宿主机 TUN 生成了捕获公网的覆盖路由，创建后核对这个内网仍走内部 vEthernet。来宾用的监听端口与宿主机的普通 HTTP 或 SOCKS 监听端口分开。

```powershell
Get-NetRoute -AddressFamily IPv4 | Select-Object DestinationPrefix,NextHop,InterfaceAlias,RouteMetric
```

```powershell
Get-VMSwitch | Select-Object Name,SwitchType
```

**同一个 Windows 宿主机管理员 PowerShell。** 用上一步实际选定的值建立本窗口的变量，来宾窗口稍后独立赋值。

```powershell
$VmName = Read-Host '实际虚拟机名称'; $SwitchName = Read-Host '新内部交换机名称'; $HostIP = Read-Host '宿主机内部 IPv4'; $GuestIP = Read-Host '来宾内部 IPv4'; $Prefix = [int](Read-Host '共同 IPv4 前缀长度'); $ProxyPort = [int](Read-Host '宿主机专用代理端口')
```

```powershell
Get-NetTCPConnection -State Listen -LocalPort $ProxyPort -ErrorAction SilentlyContinue; Get-NetUDPEndpoint -LocalPort $ProxyPort -ErrorAction SilentlyContinue
```

已有监听时选空闲端口。特别留意绑定全部地址的进程，它也会占用该端口。并记录使用该链路的真实 VM、现有网卡和交换机，切换前确认 VMConnect 可用。

## 建内部交换机并切换

**Windows 宿主机管理员 PowerShell。** 创建 Internal 交换机。已有同名对象时先确认类型与归属，再决定使用它还是给新交换机换名。

```powershell
New-VMSwitch -Name $SwitchName -SwitchType Internal -ErrorAction Stop
```

```powershell
Get-NetAdapter -IncludeHidden | Select-Object Name,ifIndex,InterfaceDescription,Status
```

选对与该交换机关联的宿主机 vEthernet。它的常见名称是 `vEthernet (交换机名)`，实际可能改过名。给它设固定 IP，原来负责上网的宿主机网络接口继续提供 VPS 的外网路由。

```powershell
$HostIf = Read-Host '实际宿主 vEthernet 接口名'; New-NetIPAddress -InterfaceAlias $HostIf -AddressFamily IPv4 -IPAddress $HostIP -PrefixLength $Prefix -ErrorAction Stop
```

```powershell
Get-NetIPAddress -InterfaceAlias $HostIf -AddressFamily IPv4 | Select-Object IPAddress,PrefixLength,PrefixOrigin,AddressState
```

等待地址变为 `Preferred`。如果已存在，读取现有地址确认它与地址计划一致。使用下面的只读检查，结合 Windows 网卡属性里的「共享」、网络桥接和已有 NAT 配置，验证这条内网没有被当作外网网关。`Get-NetNat` 的输出只覆盖 WinNAT。 [交换机类型](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/plan/plan-hyper-v-networking-in-windows-server) · [Hyper-V NAT](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/setup-nat-network)

```powershell
Get-NetIPInterface -InterfaceAlias $HostIf | Select-Object AddressFamily,Forwarding,Dhcp; Get-NetNat | Select-Object Name,InternalIPInterfaceAddressPrefix
```

在 Hyper-V 管理器的目标 VM「网络适配器」把初装用的交换机改为新 Internal。来宾只保留一块已连接的 Hyper-V 网卡，初装网卡及其它外网路径应断开。用 VMConnect 在**来宾**中打开 `ncpa.cpl`，把该以太网网卡设为计划的固定 IP 和掩码，默认网关与 DNS 都留空。

**Windows 宿主机 PowerShell，只读。** 确认 VM 的连接。

```powershell
Get-VMNetworkAdapter -VMName $VmName | Select-Object Name,SwitchName,Status
```

在**来宾 Windows PowerShell**确认实际地址和路由。此时先不开 TUN，IPv4 和 IPv6 都应没有可通往公网的默认路线或额外外网路由。发现第二块网卡、转发或其它出口时先处理，验收保护后再继续。

```powershell
Get-NetIPConfiguration; Get-NetRoute -AddressFamily IPv4; Get-NetRoute -AddressFamily IPv6
```

## 设置两端代理

1. **宿主机。** 用 [host-listener.yaml](../assets/host-listener.yaml) 的条目配置 SOCKS 监听器，后续使用 SOCKS5。填入实际内网 IPv4、空闲端口、唯一的入口名称和有效 VLESS 出站名称。Clash Verge 从「订阅」找到已启用的本地配置并打开它的编辑入口；导入时软件会复制文件。合并到活动配置的顶层 `listeners`，已有数组就加条目。订阅扩展中的数组可能整体替换，保存后查看最终配置并确认需要的入口仍在。`proxy` 指到已验证的实际代理节点，宿主机 UI 的直连、规则和全局切换继续服务其自身流量。 [Mihomo 监听器说明](https://wiki.metacubex.one/config/inbound/listeners/#proxy) · [模式选择源码](https://github.com/MetaCubeX/mihomo/blob/Meta/tunnel/tunnel.go#L299-L387) · [Clash Verge 配置优先级](https://www.clashverge.dev/guide/extend.html)
2. 确认主机监听了实际的内部地址与端口。宿主机普通的代理入口应保持在环回地址，或通过监听范围和防火墙排除这台来宾。特别核对绑定所有地址的代理和其它能转发到公网的服务，避免来宾通过它们使用宿主机的直连出站。如果 Windows 防火墙阻拦专用入口，只对本 vEthernet 上从来宾 IP 到宿主内部 IP 和代理端口放行 TCP。若需要 UDP 并已确认节点可以转发，再配两端 `udp: true` 和等范围的 UDP 放行规则。其余情况下把模板的两处 UDP 占位符都填 `false`。
3. **来宾。** 先测下面的显式 SOCKS5。验证后用 [guest-tun.yaml](../assets/guest-tun.yaml) 创建来宾的本地配置。若该监听器启用了认证，由使用者在本机给来宾 SOCKS5 节点填入对应的 `username` 和 `password`，并使用同一认证测试。选择一个支持 IP 字面量、TLS 校验正常且能经目标节点连接的 HTTPS DoH URL。Mihomo 文档给出的 `https://8.8.8.8/dns-query` 可作为候选，以实际代理和证书测试为准。IPv4 上游和 DoH 都用 IP，可避免启用 TUN 前还要解析主机名。把同一上游名称全量替换到 `proxies`、`GLOBAL`、`rules` 和 DoH 的 `#` 后缀。两份模板的端口和 UDP 值填为不加引号的整数和布尔值。 [SOCKS 入站](https://wiki.metacubex.one/config/inbound/listeners/socks/) · [SOCKS 出站](https://wiki.metacubex.one/config/proxies/socks/)
4. 来宾关闭 Windows 手动代理、Clash 系统代理及会替换 DNS 的应用覆写。启用本地配置，模式选 Global，`GLOBAL` 组只选该 SOCKS5，开启 TUN。核对生效的配置保留了到宿主机的 `/32` 排除、自动路由、DNS 接管和禁用公网 IPv6 的基线。Clash Verge 的设置页可能覆盖配置文件中的 TUN 开关和参数，要检查运行配置。用普通权限登录时可配置客户端服务模式，再确认 TUN 确实启动。 [Mihomo TUN](https://wiki.metacubex.one/config/inbound/tun/) · [Mihomo DNS](https://wiki.metacubex.one/config/dns/#dns-指定-代理接口-进行连接) · [Clash Verge 服务模式](https://www.clashverge.dev/guide/term.html#服务模式)

**Windows 宿主机管理员 PowerShell，按需放行。** 仅当证据显示该端口由 Windows 防火墙拦截时执行。保持入站范围为来宾到指定内部地址。

```powershell
New-NetFirewallRule -DisplayName "Guest proxy TCP on $SwitchName" -Direction Inbound -Action Allow -Protocol TCP -LocalPort $ProxyPort -LocalAddress $HostIP -RemoteAddress $GuestIP -InterfaceAlias $HostIf -ErrorAction Stop
```

```powershell
New-NetFirewallRule -DisplayName "Guest proxy UDP on $SwitchName" -Direction Inbound -Action Allow -Protocol UDP -LocalPort $ProxyPort -LocalAddress $HostIP -RemoteAddress $GuestIP -InterfaceAlias $HostIf -ErrorAction Stop
```

## 验收与重启

**Windows 宿主机 PowerShell，只读。** 找出绑定内部接口和所有地址的监听器。结合 `OwningProcess`、Clash 生效配置以及防火墙范围，确认来宾只能使用专用入口出公网。临时切换宿主机模式后也可用这行复查。

```powershell
$LanAddresses = @('0.0.0.0','::') + @(Get-NetIPAddress -InterfaceAlias $HostIf | Select-Object -ExpandProperty IPAddress); Get-NetTCPConnection -State Listen | Where-Object LocalAddress -in $LanAddresses | Select-Object LocalAddress,LocalPort,OwningProcess; Get-NetUDPEndpoint | Where-Object LocalAddress -in $LanAddresses | Select-Object LocalAddress,LocalPort,OwningProcess
```

**Windows 来宾 PowerShell。** 选择一个经允许使用、在宿主机已验证可用且能返回出口 IP 的 HTTPS URL。先测试显式 SOCKS5，再开启 TUN 并用不走应用代理的请求测试。

```powershell
$HostIP = Read-Host '实际宿主机内部 IPv4'; $ProxyPort = [int](Read-Host '实际代理端口'); $ProbeUrl = Read-Host 'HTTPS 出口 IP 检测地址'
```

```powershell
Test-NetConnection -ComputerName $HostIP -Port $ProxyPort -InformationLevel Quiet
```

```powershell
curl.exe --noproxy 'localhost' --proxy ("socks5h://{0}:{1}" -f $HostIP,$ProxyPort) --fail --show-error --max-time 15 $ProbeUrl
```

监听器启用认证时，在**同一个来宾窗口**用这一行替代上面的 SOCKS5 请求。只传用户名，按 curl 提示在本机输入密码。 [curl 代理认证](https://curl.se/docs/manpage.html#--proxy-user)

```powershell
$SocksUser = Read-Host '实际 SOCKS5 用户名'; curl.exe --noproxy 'localhost' --proxy ("socks5h://{0}:{1}" -f $HostIP,$ProxyPort) --proxy-user $SocksUser --fail --show-error --max-time 15 $ProbeUrl
```

开启 TUN 后仍在**同一个来宾窗口**验收。

```powershell
curl.exe --noproxy '*' --fail --show-error --max-time 15 $ProbeUrl
```

| 条件 | 预期和证据 |
|---|---|
| 来宾 TUN 尚未开，宿主入口运行 | 显式 SOCKS5 成功，宿主 Clash 连接记录走指定 VLESS |
| 来宾 TUN 尚未开，宿主普通代理运行 | 来宾通往普通代理的端口应不可达，专用入口仍可访问 |
| 两端开启 | 无应用代理的 HTTPS 成功。宿主机依次切换直连、规则和全局，专用入口仍走同一节点 |
| 退出宿主机 Clash 内核 | 来宾 TUN 开着，无应用代理的 HTTPS 和实际公网 IP 的 TCP 探测失败。通过托盘退出后确认端口不再监听 |
| 恢复宿主机 Clash，关闭来宾 TUN | 无应用代理的 HTTPS 和实际公网 IP 的 TCP 探测失败。仍开放的专用 SOCKS 可接受显式代理请求，这类请求继续经过固定的 VLESS |
| 要在关闭来宾 TUN 时切断所有外网访问 | 通过 VMConnect 管理来宾，先在 Hyper-V 设置断开其唯一网卡，再关 TUN。普通请求和显式 SOCKS 均失败。恢复时接回同一内部交换机，启动 TUN 后重测 |
| 重启并登录 | 两端静态地址和网卡正确，宿主入口、来宾 TUN 重新就绪后复测。需要自动恢复的那一端启用 Clash 登录自启 |

失败场景应同时测试一个已知可达的公网字面 IP 和端口，以排除仅 DNS 报错。**Windows 来宾 PowerShell。** 填入在宿主机确认可达的公网测试端点。

```powershell
$PublicTestIP = Read-Host '实际公网测试 IPv4'; $PublicTestPort = [int](Read-Host '实际公网 TCP 测试端口'); Test-NetConnection -ComputerName $PublicTestIP -Port $PublicTestPort -InformationLevel Quiet
```

**Windows 来宾 PowerShell。** 来宾 TUN 关闭时，对上面确认过的宿主机普通代理端口逐一测试。端口如果可达，按实际协议对同一 HTTPS URL 再做一次显式代理探测。下面的协议输入 `http` 或 `socks5h`，对应实际端口。IPv6 字面地址在代理 URL 中加方括号。测试宿主的 `fe80::` 链路本地地址时，在地址后附上 `%` 和这块来宾网卡的 `InterfaceIndex`，可用来宾 `Get-NetIPInterface -AddressFamily IPv6` 查询。 [Windows IPv6 作用域](https://learn.microsoft.com/en-us/windows/win32/winsock/link-local-and-site-local-addresses-2)

来宾可访问普通代理端口时，先收窄监听或防火墙范围。只供宿主自用的普通入口可以绑定环回，仍有其它设备依赖的入口只收窄其在内部接口上的范围。复测普通端口已隔离、专用入口仍可用，再继续。

```powershell
$OtherProxyHost = Read-Host '来宾可达的实际宿主地址'; $OtherProxyPort = [int](Read-Host '宿主普通代理实际端口'); Test-NetConnection -ComputerName $OtherProxyHost -Port $OtherProxyPort -InformationLevel Quiet
```

```powershell
$OtherProxyScheme = Read-Host '普通代理的实际协议 http 或 socks5h'; $OtherProxyUrlHost = if ($OtherProxyHost.Contains(':')) { '[' + $OtherProxyHost + ']' } else { $OtherProxyHost }; curl.exe --noproxy 'localhost' --proxy ("{0}://{1}:{2}" -f $OtherProxyScheme,$OtherProxyUrlHost,$OtherProxyPort) --fail --show-error --max-time 15 $ProbeUrl
```

停止宿主机 Clash 或断开来宾网卡后若还能访问公网，检查来宾额外网卡、网关、NAT、共享、转发和宿主的其它公网转发入口，再重新测试。DNS 验收用来宾查询新的域名并核对代理连接中的 DoH 出口，停止后复测，区分缓存和新查询。用 IPv6 路由和探测确认不存在 IPv6 旁路。若开启 UDP，使用实际需要的 UDP 应用并核对相应代理链。HTTPS、DNS、IPv6 和 UDP 的测试结果分别记录。 [微软 TCP 连接测试](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)
