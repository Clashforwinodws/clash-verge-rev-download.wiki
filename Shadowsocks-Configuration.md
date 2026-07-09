# Shadowsocks Configuration Guide

欢迎阅读 Clash Verge Rev Shadowsocks（SS）配置指南。

Shadowsocks（简称 SS）是目前应用最广泛的代理协议之一，也是 Mihomo 内核长期支持的重要协议。由于部署简单、兼容性良好、生态成熟，许多代理服务仍然提供 Shadowsocks 节点，并且可以直接在 Clash Verge Rev 中使用。

本指南将介绍 Shadowsocks 的基本原理、适用场景、配置方法、常见问题以及优化建议，帮助你更全面地了解并正确使用 Shadowsocks 节点。

如果尚未完成基础配置，建议先阅读以下内容：

* [[System-Requirements]]
* [[Clash-Verge-Rev-Installation-Guide]]
* [[How-to-Import-Subscription-Links]]
* [[Enable-TUN-Mode]]

---

# 什么是 Shadowsocks？

Shadowsocks 是一种轻量级代理协议。

它通过加密客户端与服务器之间的通信，提高数据传输的安全性，并广泛应用于各种网络代理场景。

对于大多数用户来说，并不需要手动填写服务器信息。只要订阅已经包含 Shadowsocks 节点，Clash Verge Rev 即可自动完成配置。

---

# Shadowsocks 的特点

Shadowsocks 具有以下特点：

* 协议成熟，应用广泛。
* 配置简单，容易维护。
* 与 Mihomo 内核兼容良好。
* 支持多平台使用。
* 支持多种加密方式。
* 能够与 Rule 模式、TUN 模式和 DNS 管理配合使用。

这些特点使其成为许多用户长期使用的代理协议之一。

---

# Shadowsocks 适合哪些场景？

Shadowsocks 可以满足大多数日常网络需求，例如：

* 浏览网页。
* 在线办公。
* 视频会议。
* 流媒体访问。
* 软件开发。
* 云服务器管理。
* AI 工具访问。

如果你的订阅提供 Shadowsocks 节点，可以根据网络情况自由切换使用。

---

# 配置前准备

开始配置之前，请确认以下内容已经完成。

## 已安装 Clash Verge Rev

安装教程：

➡ [[Clash-Verge-Rev-Installation-Guide]]

---

## 已导入订阅

确保当前订阅已经包含 Shadowsocks 节点。

教程：

➡ [[How-to-Import-Subscription-Links]]

---

## 已开启 TUN 模式（推荐）

虽然不是必须，但开启 TUN 模式可以提升整体兼容性，使更多应用程序能够正常通过代理访问网络。

教程：

➡ [[Enable-TUN-Mode]]

---

# 如何使用 Shadowsocks 节点？

如果订阅已经包含 Shadowsocks 节点，一般无需手动输入服务器地址、端口、密码或加密方式。

更新订阅后：

进入：

```text
Proxies
```

在节点列表中找到标记为：

```text
Shadowsocks
```

或：

```text
SS
```

的节点。

点击即可切换使用。

Clash Verge Rev 会自动调用 Mihomo 内核建立连接。

---

# 如何确认 Shadowsocks 已正常工作？

完成节点切换后，可以通过以下方式检查：

* 查看节点延迟。
* 打开常用网站测试访问。
* 查看 Logs 页面是否存在连接错误。
* 确认代理组已经切换到当前节点。

如果网页能够正常打开，并且日志没有明显异常，则说明配置已经成功生效。

---

# 推荐搭配配置

为了获得更加稳定的使用体验，建议配合以下功能使用。

## 使用 Rule 模式

Rule（规则模式）能够自动判断哪些流量需要代理，哪些流量直接连接。

教程：

➡ [[Rule-Based-Proxy-Configuration]]

---

## 配置 DNS 管理

正确配置 DNS 可以提高域名解析速度，并减少 DNS 泄漏风险。

教程：

➡ [[DNS-Leak-Protection-Setup]]

---

## 开启 TUN 模式

TUN 模式能够统一管理系统网络流量，提高代理兼容性。

教程：

➡ [[Enable-TUN-Mode]]

---

# Shadowsocks 与其他协议有什么区别？

目前 Mihomo 支持多种代理协议，包括：

* Shadowsocks（SS）
* Trojan
* VMess
* VLESS Reality
* Hysteria2
* WireGuard

这些协议都可以在 Clash Verge Rev 中统一管理。

对于普通用户来说，更重要的是节点质量、网络环境以及规则配置，而不是协议名称本身。

如果当前 Shadowsocks 节点运行稳定，没有必要因为协议类型而频繁切换。

---

# 是否需要手动配置节点？

通常不需要。

如果订阅已经提供完整节点信息，Clash Verge Rev 会自动加载对应配置。

只有在高级自定义场景下，才需要编辑 Mihomo 配置文件。

---

# 常见问题

## 为什么没有 Shadowsocks 节点？

建议检查：

* 当前订阅是否提供 Shadowsocks 节点。
* 是否已经更新订阅。
* 是否加载了正确的配置文件。

如果订阅本身不包含 SS 节点，则不会显示相关内容。

---

## Shadowsocks 节点无法连接

建议依次检查：

* 当前网络是否正常。
* 节点是否仍然有效。
* 是否开启 TUN 模式。
* DNS 是否正常解析。
* 当前代理模式是否正确。

如果只有个别节点无法连接，通常与节点状态有关。

---

## Shadowsocks 一定比其他协议更快吗？

不一定。

实际连接速度主要受到以下因素影响：

* 节点服务器性能。
* 网络延迟。
* 带宽限制。
* 服务提供商线路。
* 当前网络环境。

协议只是影响因素之一，并不能决定最终的访问速度。

---

## 更新软件后需要重新配置吗？

一般不需要。

正常升级 Clash Verge Rev 后，以下内容通常都会保留：

* 配置文件。
* 节点列表。
* 订阅信息。
* Rule 配置。

升级完成后，建议重新更新订阅并测试节点。

教程：

➡ [[How-to-Update-Clash-Verge-Rev]]

---

# 使用建议

如果长期使用 Shadowsocks，建议保持以下习惯：

* 定期更新订阅。
* 保持 Mihomo 内核为最新版本。
* 使用 Rule 模式。
* 开启 TUN 模式。
* 启用 DNS 管理。
* 定期测试节点延迟。
* 删除长期不可用节点。

这些做法能够帮助保持良好的代理体验。

---

# 最佳实践

为了获得稳定、安全且高效的网络连接，建议：

* 使用最新版 Clash Verge Rev。
* 保持 Mihomo 内核更新。
* 定期更新软件和订阅。
* 使用 Rule 模式进行智能分流。
* 配置 DNS 防泄漏。
* 开启 TUN 模式。
* 定期检查日志，及时发现异常。
* 根据实际网络环境选择稳定节点，而不是仅依据协议类型。

通过以上配置，大多数用户都能够获得更加稳定的代理体验。

---

# 下一步阅读

完成 Shadowsocks 配置后，建议继续阅读以下内容：

1. [[Trojan-Configuration]]
2. [[VMess-Configuration]]
3. [[VLESS-Reality-Setup]]
4. [[Hysteria2-Configuration]]
5. [[WireGuard-Configuration]]
6. [[Rule-Based-Proxy-Configuration]]
7. [[Fake-IP-vs-Redir-Host]]
8. [[Clash-Verge-Rev-FAQ]]

通过以上教程，你可以进一步掌握 Clash Verge Rev 与 Mihomo 的高级配置方法，深入了解不同代理协议的特点，并结合规则分流、DNS 管理、TUN 模式和故障排查技巧，根据自己的网络环境持续优化代理配置，获得更加稳定、安全且高效的网络使用体验。