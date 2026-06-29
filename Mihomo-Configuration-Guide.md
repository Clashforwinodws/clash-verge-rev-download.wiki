# Mihomo Configuration Guide

欢迎阅读 Clash Verge Rev Mihomo 配置指南。

Mihomo（原 Clash Meta）是 Clash Verge Rev 默认使用的核心组件，负责代理连接、规则分流、DNS 管理、流量转发以及多协议支持。对于大多数用户来说，了解 Mihomo 的基本配置能够帮助提升网络稳定性、优化代理体验，并更好地管理不同的网络环境。

本教程将介绍 Mihomo 的核心功能、常见配置项目以及推荐的使用方式，帮助你建立更加稳定、高效的代理环境。

如果尚未完成基础配置，请先阅读：

* [[Clash-Verge-Rev-Installation-Guide]]
* [[How-to-Import-Subscription-Links]]
* [[Enable-TUN-Mode]]
* [[DNS-Leak-Protection-Setup]]

---

# 什么是 Mihomo？

Mihomo 是一个兼容 Clash 配置格式的现代代理核心。

它负责处理所有网络请求，并根据配置文件中的规则决定每个连接应该：

* 直接连接（DIRECT）
* 通过代理（PROXY）
* 拒绝访问（REJECT）
* 自动选择节点（Auto Select）

相比传统代理核心，Mihomo 在协议支持、规则管理以及网络兼容性方面进行了持续优化，因此已成为 Clash Verge Rev 的默认核心。

---

# Mihomo 可以完成哪些工作？

Mihomo 不只是一个代理程序，它还是整个代理系统的控制中心。

主要包括：

* 节点管理
* 规则分流
* DNS 管理
* 系统代理
* TUN 模式
* Fake-IP 管理
* 多协议支持
* 日志记录
* 流量统计

这些功能共同决定了 Clash Verge Rev 的网络行为。

---

# 配置文件组成

一个典型的 Mihomo 配置通常包括以下几个部分。

## Proxies（代理节点）

保存所有代理服务器信息。

例如：

* Shadowsocks
* Trojan
* VMess
* VLESS
* Hysteria2
* WireGuard

所有节点都会显示在 Clash Verge Rev 的代理列表中。

---

## Proxy Groups（代理组）

代理组用于组织多个节点。

例如：

* Auto Select
* Manual Select
* Global Proxy
* Streaming
* AI Services

通过代理组可以快速切换节点，而无需修改配置文件。

---

## Rules（规则）

规则决定网络请求的处理方式。

例如：

* 国内网站直连
* 国外网站代理
* 广告域名拦截
* AI 服务走代理
* 局域网保持直连

合理的规则能够提高访问速度，并减少不必要的代理流量。

---

## DNS

DNS 配置负责域名解析。

合理配置 DNS 能够：

* 提高解析速度
* 防止 DNS 泄漏
* 提高规则匹配准确率
* 改善网络稳定性

详细配置请参考：

➡ [[DNS-Leak-Protection-Setup]]

---

## TUN

TUN 模式用于接管系统网络流量。

建议大多数用户开启。

详细教程：

➡ [[Enable-TUN-Mode]]

---

# 推荐配置方式

对于日常使用，建议保持以下配置：

* 使用最新版本的 Mihomo 内核
* 启用 TUN 模式
* 开启 DNS 管理
* 定期更新订阅
* 使用规则分流模式

这些配置能够兼顾速度、稳定性与兼容性。

---

# 如何更新配置？

如果服务商更新了节点信息，只需更新订阅即可。

进入：

```text
Profiles
```

选择对应配置后点击：

```text
Update
```

即可同步最新配置，无需重新导入。

教程：

➡ [[How-to-Import-Subscription-Links]]

---

# 如何切换代理模式？

Clash Verge Rev 常见的代理模式包括：

## Rule（规则模式）

推荐大多数用户使用。

根据规则自动决定：

* DIRECT
* PROXY
* REJECT

无需手动切换节点。

---

## Global（全局代理）

所有流量均通过代理服务器。

适用于测试网络或特殊需求。

---

## Direct（直连模式）

所有流量直接访问网络。

代理功能暂时关闭。

---

# 如何选择节点？

进入：

```text
Proxies
```

页面。

根据需要选择：

* 自动选择
* 手动节点
* 地区节点
* 专用节点

建议优先使用延迟较低且连接稳定的节点。

---

# Fake-IP 与 Redir-Host

Mihomo 支持多种 DNS 工作模式。

其中：

* Fake-IP
* Redir-Host

是最常见的两种配置。

不同模式适用于不同网络环境。

详细介绍请参考：

➡ [[Fake-IP-vs-Redir-Host]]

---

# 多协议支持

Mihomo 支持目前主流代理协议，包括：

* Shadowsocks（SS）
* Trojan
* VMess
* VLESS
* Hysteria2
* WireGuard
* SOCKS5
* HTTP

用户无需单独安装多个客户端，即可统一管理不同类型的代理节点。

---

# 日志功能

Logs 页面能够记录：

* 网络请求
* DNS 查询
* 节点连接
* 规则匹配
* 错误信息

当出现连接异常时，建议首先查看日志，以便快速定位问题。

---

# 常见问题

## 配置更新后没有生效

建议：

* 更新订阅
* 保存配置
* 重启 Clash Verge Rev
* 检查当前是否启用了正确的配置文件

---

## 规则没有按照预期运行

请检查：

* 当前代理模式是否为 Rule
* 规则集是否最新
* DNS 是否正常工作
* TUN 是否已开启

---

## 节点全部无法连接

建议依次检查：

* 网络连接
* 订阅是否过期
* 节点状态
* 系统时间是否正确

如仍无法解决，请参考：

➡ [[Clash-Verge-Rev-Not-Working]]

---

# 最佳实践

为了获得更加稳定的代理体验，建议：

* 使用最新版 Clash Verge Rev
* 保持 Mihomo 内核更新
* 定期更新订阅
* 开启 TUN 模式
* 配置 DNS 防泄漏
* 使用规则模式
* 定期查看日志信息

通过这些配置，可以有效提升代理稳定性，并减少连接异常。

---

# 下一步阅读

完成 Mihomo 基础配置后，建议继续学习以下内容：

1. [[Fake-IP-vs-Redir-Host]]
2. [[Hysteria2-Configuration]]
3. [[VLESS-Reality-Setup]]
4. [[WireGuard-Configuration]]
5. [[Clash-Verge-Rev-Not-Working]]

通过以上教程，你将进一步掌握 Clash Verge Rev 与 Mihomo 的高级配置技巧，更灵活地管理代理节点、规则分流和网络连接，从而构建更加高效、安全的网络使用环境。