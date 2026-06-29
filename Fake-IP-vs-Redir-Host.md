# Fake IP vs Redir Host Guide

欢迎阅读 Clash Verge Rev Fake-IP 与 Redir-Host 配置指南。

对于刚开始接触 Mihomo（Clash Meta）或 Clash Verge Rev 的用户来说，**Fake-IP** 和 **Redir-Host** 是最容易混淆的两个 DNS 工作模式。

很多网络连接异常、网站打不开、局域网设备无法访问、游戏连接失败等问题，都可能与 DNS 工作模式有关。

本教程将详细介绍 Fake-IP 与 Redir-Host 的区别、优缺点、适用场景以及推荐配置，帮助你根据自己的网络环境选择更合适的方案。

在阅读本文之前，建议先完成以下基础配置：

* [[Clash-Verge-Rev-Installation-Guide]]
* [[Enable-TUN-Mode]]
* [[DNS-Leak-Protection-Setup]]
* [[Mihomo-Configuration-Guide]]

---

# 什么是 Fake-IP？

Fake-IP（虚拟 IP）是 Mihomo 默认推荐的 DNS 工作模式。

当设备访问一个域名时，Mihomo 不会立即返回真实 IP，而是先返回一个虚拟 IP 地址，再由内核根据代理规则完成真实连接。

整个过程对应用程序来说几乎是透明的，因此能够获得更好的规则匹配效果。

简单理解就是：

```text
域名
    │
Fake-IP
    │
虚拟 IP
    │
Mihomo
    │
真实服务器
```

这种方式能够提高规则处理效率，并减少 DNS 泄漏的风险。

---

# 什么是 Redir-Host？

Redir-Host（真实解析模式）不会创建虚拟 IP。

当应用访问域名时，DNS 会直接解析出真实服务器地址，再根据规则决定是否通过代理连接。

流程更加接近传统网络：

```text
域名
    │
DNS
    │
真实 IP
    │
Mihomo
    │
服务器
```

这种模式兼容性较高，但在复杂规则环境下，代理效率通常不如 Fake-IP。

---

# Fake-IP 与 Redir-Host 的区别

下面是两种模式的主要差异：

| 对比项目     | Fake-IP | Redir-Host |
| -------- | ------- | ---------- |
| DNS 返回结果 | 虚拟 IP   | 真实 IP      |
| 规则匹配效率   | 较高      | 较高         |
| DNS 泄漏风险 | 更低      | 取决于配置      |
| 系统兼容性    | 较好      | 更好         |
| 局域网兼容    | 需要额外规则  | 更自然        |
| 推荐程度     | ⭐⭐⭐⭐⭐   | ⭐⭐⭐⭐       |

对于绝大多数用户而言，Fake-IP 已经能够满足日常需求。

---

# Fake-IP 的优势

开启 Fake-IP 后，可以获得以下优势：

## 更快的规则匹配

由于 DNS 请求统一交由 Mihomo 管理，规则判断更加准确。

---

## 降低 DNS 泄漏风险

Fake-IP 能够减少 DNS 请求绕过代理的情况。

如果已经开启：

* TUN 模式
* DNS 管理

通常可以获得更加完整的代理体验。

---

## 更适合规则分流

Fake-IP 能够更准确地区分：

* 国内网站
* 国外网站
* AI 服务
* 流媒体平台
* 广告域名

因此多数规则集都会默认推荐使用 Fake-IP。

---

# Redir-Host 的优势

Redir-Host 更接近传统网络。

优点包括：

* 更容易理解
* 部分老旧软件兼容性更好
* 局域网访问更加自然
* 某些企业网络更加稳定

如果你的网络环境较为特殊，也可以考虑使用 Redir-Host。

---

# 如何选择？

## 推荐使用 Fake-IP

适合：

* Windows
* macOS
* Linux
* 日常浏览网页
* 视频平台
* AI 服务
* 开发环境
* 游戏代理

这是目前最推荐的配置方式。

---

## 推荐使用 Redir-Host

适合：

* 企业办公网络
* NAS
* 局域网设备
* 打印机
* 智能家居
* 特殊软件兼容

如果发现部分设备无法正常访问，可以尝试切换到 Redir-Host。

---

# 如何切换 DNS 模式？

进入 Clash Verge Rev：

```text
Settings
```

找到 DNS 配置。

根据需要选择：

* Fake-IP
* Redir-Host

保存配置后重新加载即可生效。

部分情况下建议重新启动 Clash Verge Rev，以确保新的 DNS 配置完全应用。

---

# Fake-IP 会影响网络吗？

正常情况下不会。

大多数现代浏览器、开发工具以及桌面软件都能够正常使用 Fake-IP。

如果发现个别软件无法连接，可以尝试：

* 更新规则集
* 更新订阅
* 切换 Redir-Host
* 查看日志信息

---

# Redir-Host 是否更稳定？

并不是。

稳定性主要取决于：

* DNS 配置
* 节点质量
* 网络环境
* 规则集

Redir-Host 只是提供了另一种 DNS 工作方式，并不意味着一定比 Fake-IP 更快或更稳定。

---

# 推荐搭配配置

为了获得最佳体验，建议：

* 使用最新版 Clash Verge Rev
* 使用最新 Mihomo 内核
* 开启 TUN 模式
* 开启 DNS 管理
* 定期更新订阅
* 使用规则模式

相关阅读：

* [[Enable-TUN-Mode]]
* [[DNS-Leak-Protection-Setup]]
* [[Mihomo-Configuration-Guide]]

---

# 常见问题

## Fake-IP 模式下局域网设备无法访问

建议检查：

* 是否开启局域网访问
* 是否存在局域网直连规则
* 是否正确配置绕过规则

---

## 切换模式后网站打不开

建议：

* 更新订阅
* 清理 DNS 缓存
* 重启 Clash Verge Rev
* 检查规则集是否完整

---

## 哪种模式速度更快？

对于大多数用户而言，两者速度差异并不明显。

真正影响网络速度的因素通常包括：

* 节点质量
* 网络延迟
* DNS 配置
* 规则集

因此，建议优先选择兼容性和稳定性更好的配置。

---

# 最佳实践

如果你不知道如何选择，可以参考以下建议：

* 普通用户：**Fake-IP**
* 流媒体与 AI 服务：**Fake-IP**
* 开发环境：**Fake-IP**
* 游戏代理：**Fake-IP**
* 企业办公：**Redir-Host（按需）**
* 局域网设备较多：**Redir-Host（按需）**

对于绝大多数用户而言，保持 Clash Verge Rev 默认配置即可获得良好的代理体验，无需频繁切换 DNS 工作模式。

---

# 下一步阅读

完成 Fake-IP 与 Redir-Host 的配置后，建议继续学习以下内容：

1. [[Hysteria2-Configuration]]
2. [[VLESS-Reality-Setup]]
3. [[WireGuard-Configuration]]
4. [[Clash-Verge-Rev-Not-Working]]

通过以上教程，你将进一步掌握 Clash Verge Rev 的高级网络配置，更灵活地使用 Mihomo 内核提供的规则分流、DNS 管理和多协议支持功能，从而获得更加稳定、安全且高效的网络体验。
