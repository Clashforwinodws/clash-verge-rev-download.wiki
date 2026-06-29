# Hysteria2 Configuration Guide

欢迎阅读 Clash Verge Rev Hysteria2 配置指南。

Hysteria2（简称 Hy2）是近年来广受关注的一种代理协议，它基于 UDP 传输，在高延迟、弱网络和复杂网络环境下具有良好的连接稳定性和传输效率。随着越来越多的服务提供商支持 Hysteria2，许多 Clash Verge Rev 用户也开始选择使用该协议。

本教程将介绍 Hysteria2 的基本原理、适用场景、配置流程以及常见问题，帮助你在 Clash Verge Rev 中正确使用 Hysteria2 节点。

如果尚未完成基础配置，请先阅读：

* [[Clash-Verge-Rev-Installation-Guide]]
* [[How-to-Import-Subscription-Links]]
* [[Enable-TUN-Mode]]
* [[DNS-Leak-Protection-Setup]]

---

# 什么是 Hysteria2？

Hysteria2 是一种基于 QUIC（UDP）的现代代理协议。

相比传统 TCP 协议，它能够更灵活地处理网络丢包、延迟波动以及复杂网络环境，因此在跨地区连接时通常具有更好的稳定性。

Hysteria2 并不是简单追求更高速度，而是在保持连接稳定的同时，提高网络利用率和抗干扰能力。

目前，越来越多的代理服务已经开始提供 Hysteria2 节点。

---

# Hysteria2 的优势

相比部分传统协议，Hysteria2 具有以下特点：

* 基于 UDP 传输
* 网络波动时连接更加稳定
* 高延迟环境下表现更好
* 支持现代加密方式
* 兼容 Mihomo 内核
* 能够与 Clash Verge Rev 无缝配合使用

对于需要长期稳定连接的用户来说，Hysteria2 是值得尝试的协议之一。

---

# 哪些场景适合使用 Hysteria2？

Hysteria2 适用于多种网络环境，例如：

* 家庭宽带
* 校园网络
* 办公网
* 公共 Wi-Fi
* 海外网络访问
* 云服务器连接

如果当前网络存在较高延迟或轻微丢包，Hysteria2 通常能够提供更平稳的连接体验。

---

# 配置前准备

开始之前，请确认已经完成以下步骤：

## 已安装 Clash Verge Rev

安装教程：

➡ [[Clash-Verge-Rev-Installation-Guide]]

---

## 已导入订阅

确保订阅中包含 Hysteria2 节点。

教程：

➡ [[How-to-Import-Subscription-Links]]

---

## 已开启 TUN 模式（推荐）

虽然不是必须，但开启 TUN 模式通常能够提升整体兼容性。

教程：

➡ [[Enable-TUN-Mode]]

---

# 如何使用 Hysteria2 节点？

如果你的订阅已经包含 Hysteria2 节点，通常无需手动配置。

更新订阅后：

进入：

```text
Proxies
```

即可查看节点列表。

找到带有：

```text
Hysteria2
```

或：

```text
Hy2
```

标识的节点。

点击即可切换使用。

---

# 如何确认节点已生效？

切换节点后，可以通过以下方式确认：

* 查看当前代理组
* 测试节点延迟
* 打开常用网站
* 查看日志信息

如果能够正常访问网络，说明 Hysteria2 已经成功工作。

---

# 推荐搭配配置

为了获得更加稳定的体验，建议同时开启以下功能：

## TUN 模式

能够接管系统网络，提高代理兼容性。

教程：

➡ [[Enable-TUN-Mode]]

---

## DNS 管理

避免 DNS 泄漏，提高解析稳定性。

教程：

➡ [[DNS-Leak-Protection-Setup]]

---

## Rule 模式

建议使用 Rule（规则模式），让 Mihomo 自动根据规则决定流量走向，而无需频繁切换节点。

详细说明：

➡ [[Mihomo-Configuration-Guide]]

---

# Hysteria2 与其他协议有什么区别？

目前 Mihomo 支持多种协议，例如：

* Shadowsocks（SS）
* Trojan
* VMess
* VLESS
* WireGuard
* Hysteria2

不同协议的实现方式各不相同。

Hysteria2 更注重在复杂网络环境下保持连接稳定，而具体选择哪种协议，还应结合节点质量、网络环境和服务提供方的支持情况综合考虑。

---

# 常见问题

## 找不到 Hysteria2 节点

请检查：

* 当前订阅是否提供 Hysteria2 节点。
* 是否已经更新订阅。
* 是否启用了正确的配置文件。

如果订阅本身不包含 Hysteria2 节点，则不会显示对应协议。

---

## 节点可以测速，但无法连接

建议依次检查：

* 当前网络是否正常。
* 节点是否仍然可用。
* 是否开启 TUN 模式。
* DNS 配置是否正确。

如有需要，可尝试切换其他节点进行测试。

---

## Hysteria2 一定比其他协议更快吗？

不一定。

网络速度受到多个因素影响，包括：

* 节点服务器质量
* 网络延迟
* 带宽限制
* 服务提供方配置
* 本地网络环境

Hysteria2 的优势主要体现在连接稳定性和复杂网络适应能力，而并非在所有环境下都拥有最高速度。

---

## 是否需要修改配置文件？

对于绝大多数用户而言，不需要。

只要服务提供方已经正确生成配置，导入订阅后即可直接使用。

只有在高级自定义场景下，才需要手动修改 Mihomo 配置。

---

# 最佳实践

为了获得更好的使用体验，建议：

* 使用最新版 Clash Verge Rev。
* 定期更新订阅配置。
* 保持 Mihomo 内核为最新版本。
* 开启 TUN 模式。
* 启用 DNS 防泄漏。
* 使用 Rule 模式管理流量。
* 定期测试节点延迟并选择稳定节点。

通过以上配置，Hysteria2 能够更好地发挥其在复杂网络环境下的优势。

---

# 下一步阅读

完成 Hysteria2 配置后，建议继续阅读以下内容：

1. [[VLESS-Reality-Setup]]
2. [[WireGuard-Configuration]]
3. [[Fake-IP-vs-Redir-Host]]
4. [[Clash-Verge-Rev-Not-Working]]

通过这些教程，你将进一步掌握 Clash Verge Rev 与 Mihomo 的高级配置技巧，更灵活地管理不同协议、代理规则和网络连接，打造更加稳定、安全、高效的代理使用环境。
