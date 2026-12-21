# Tailscale

Tailscale 是一个基于 WireGuard 协议的现代虚拟组网工具。

代码只有一部分开源。

官网: https://tailscale.com/  
github地址: https://github.com/tailscale/tailscale/

下载安装包地址(特别是APK): https://pkgs.tailscale.com/stable/

我是用github登录的。

## Peer Relay
Peer Relay（对等中继）是 Tailscale 推出的一种中继功能：它允许你 Tailnet 内任意一台已有的设备（比如家里的 NAS、软路由，或者一台国内 VPS）充当私有中继服务器，在设备间无法直连时转发流量，从而替代或补充官方的海外 DERP 中继。

在充当 relay 的那台设备上（需有公网 IP 或可被其他设备访问的 UDP 端口），执行：
```bash
tailscale set --relay-server-port=40000
```

如果充当 relay 的那台设备是云服务器，注意配置允许40000端口的UDP流量

在tailscale网页端，Access controls -> Policies, 添加策略  
假设想让 11.2.3.4、22.2.3.4 通过 33.2.3.4 中转，就配置
```conf
Sources: 11.2.3.4、22.2.3.4
Destination: 33.2.3.4
App: tailscale.com/cap/relay
```
这样就可以走中继了，速度会快很多
