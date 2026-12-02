# Linux VPS 和宿主机 Clash

预检通过后再购买。VPS 是提供节点的外部 Linux 主机。Hyper-V 来宾和 Android 模拟器都建在使用者自己的电脑上。

## 购买与首次连接

1. 确认用途、费用、所在地的连通性及服务商提供的流量额度。首次搭建可用项目当期推荐的 Ubuntu LTS。若选 Debian 或其他系统，先核对该发行版、架构和包管理器是否受所用脚本版本支持。选择能从宿主机访问的公网 IP，或同时提供可用端口映射。
2. 在服务商面板配置 SSH 公钥或使用其控制台的首次设置。保留能回到控制台的访问路径，记下实际公网地址和 SSH 端口。若本机已有合适密钥，可以用现有公钥。
3. 通过服务商控制台核对首次连接时显示的 SSH 主机指纹。之后使用有权限的账户登录，按需提升为管理员。公网入站规则先保住 SSH；VLESS 的实际端口等配置生成后再确认。

**Windows 宿主机 PowerShell。** 填 VPS 面板给出的真实 SSH 参数。

```powershell
$VpsHost = Read-Host 'VPS 公网地址或域名'; $SshPort = [int](Read-Host '实际 SSH 端口'); $SshUser = Read-Host '实际 SSH 用户'; ssh -p $SshPort ("{0}@{1}" -f $SshUser,$VpsHost)
```

## 部署并确认 VLESS‑REALITY

使用 [233boy/sing-box](https://github.com/233boy/sing-box/releases) 的实际发行版和[作者使用说明](https://233boy.com/sing-box/sing-box-script/)。运行前阅读该发行版的安装脚本，确认支持当前架构、包管理器和服务机制，以及将下载的内容和会修改的防火墙规则。安装器具有管理员权限。已知版本的下载辅助函数关闭了 TLS 证书检查，且安装时可能取其它发布组件。固定安装器版本和固定所有组件版本是不同的操作，以所用版本的实际源码为准。需要更换实现时由使用者决定。 [v1.20 安装器源码](https://github.com/233boy/sing-box/blob/v1.20/install.sh)

**Linux VPS 的 SSH 终端。** 从发布页选一个实际标签，确认该标签里有 `install.sh`。下列地址直接读取该标签的脚本文本。下载后先看开头和正文，确认是所选版本的 shell 安装脚本。缺少 `curl` 或 `less` 时用当前发行版的包管理器准备，或用现有查看器看正文。

```bash
read -r -p '输入已核对的 GitHub 发行版标签 ' InstallerTag; InstallerUrl="https://raw.githubusercontent.com/233boy/sing-box/$InstallerTag/install.sh"
```

```bash
curl --fail --show-error --location "$InstallerUrl" --output install-sing-box.sh
```

```bash
head -n 5 install-sing-box.sh; less install-sing-box.sh
```

```bash
sudo bash ./install-sing-box.sh
```

**Linux VPS。** 将 `sudo` 按实际账户权限调整。在 `sb help` 核对命令，查看已生成的协议。v1.20 安装器预设 Hysteria2，已经安装成功并不能证明 VLESS 已存在。需要 VLESS‑REALITY 且当前没有时，明确添加它。

```bash
sudo sb info
```

```bash
sudo sb add reality
```

```bash
sudo ss -lntup
```

查看该节点实际协议、端口和服务监听状态，按实际端口及传输调整**云防火墙和 VPS 的 Linux 系统防火墙**。普通 REALITY TCP 以 TCP 为准。只开放本次需要的协议端口，并保留可用 SSH。初装额外产生的节点使用自己的实际端口，这些端口无需为 VLESS 放行。若有外部端口映射，客户端用映射后的公网地址和端口。节点地址可用实际公网 IP。REALITY 的握手目标和 SNI 来自生成的配置，按项目要求确认 VPS 能访问握手目标。 [REALITY 服务端字段](https://sing-box.sagernet.org/configuration/shared/tls/#reality)

**Linux VPS。** 选择自己刚确认的配置名称，获取 VLESS 链接。实际终端中自行复制，分享诊断时保留协议、传输、端口等去敏字段。

```bash
read -r -p '实际 VLESS 配置名 ' NodeConfig; sudo sb url "$NodeConfig"
```

## 转成宿主机 Mihomo 配置

1. 默认用指定的 [VLESS 转换网页](https://shipengtao.com/en/tools/proxy-converter/)。使用者在自己的浏览器粘贴实际 `vless://` 链接，选 **Clash / Mihomo**，下载 YAML。网页声明计算在浏览器内完成。转换结果含节点凭据，保存在使用者自己的配置目录。
2. 使用者也可以选择让 Agent 转换。由使用者决定是否提供完整链接，保留实际传输方式并按 [Mihomo VLESS 格式](https://wiki.metacubex.one/config/proxies/vless/)核对。地址、端口、UUID、`flow`、`servername`、客户端指纹、REALITY 公钥与短 ID 都按实际链接。若服务端使用空短 ID，输出可以省略对应字段。转换器或内核不识别某项时，查证后再继续，保持 TLS 校验。
3. 安装 [Clash Verge Rev](https://www.clashverge.dev/install.html) 并导入为本地配置。主机已经有自己要保留的代理配置时，只并入需要的实际出站节点。宿主机可自己选规则、直连或全局。来宾专用入口会在下一阶段单独绑定实际节点。 [本地配置导入](https://www.clashverge.dev/guide/profile.html)
4. 用目标机实际运行的 Mihomo 内核先检查 YAML，再在宿主机选中目标 VLESS 节点，使用经过授权的 HTTPS 或出口 IP 检测地址验证。在 Clash 的「连接」中核对同一次请求的代理链，查看握手错误时用日志。全局模式的日志可能只显示 `GLOBAL`，需要在连接或实际生效的选择中确认叶子节点。配置解析、TCP 端口可达和完成代理请求各自记录。

**Windows 宿主机 PowerShell。** 填实际内核和配置文件路径。检查用目录用于存放内核校验所需的本地文件。

```powershell
$Mihomo = Read-Host '实际 Mihomo 内核 exe 完整路径'; $ProfilePath = Read-Host '待检 YAML 完整路径'; $CheckDir = Read-Host '可写的本地校验目录'
```

```powershell
& $Mihomo -t -d $CheckDir -f $ProfilePath
```

```powershell
$VlessHost = Read-Host 'VLESS 实际公网地址'; $VlessPort = [int](Read-Host 'VLESS 实际公网 TCP 端口'); Test-NetConnection -ComputerName $VlessHost -Port $VlessPort -InformationLevel Quiet
```

如果要明确测试宿主机普通的本地代理，可在宿主机 Clash 中选实际 VLESS 节点进入全局模式，用 Clash 界面上真实的普通本地 SOCKS5或混合端口执行下面的请求。完成后可恢复宿主机的常用模式。来宾用的专用端口将在下一阶段分配。

```powershell
$HostLocalPort = [int](Read-Host '实际宿主机普通 SOCKS5 或混合端口'); $ProbeUrl = Read-Host '授权使用的 HTTPS 出口检测地址'; curl.exe --noproxy 'localhost' --proxy ("socks5h://127.0.0.1:{0}" -f $HostLocalPort) --fail --show-error --max-time 15 $ProbeUrl
```

先解决监听、云侧入站或握手错误。VLESS 验收通过后进入 [内部交换机与来宾 TUN](isolation.md)。
