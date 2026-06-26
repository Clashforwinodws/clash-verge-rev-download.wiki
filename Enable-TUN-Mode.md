# Enable TUN Mode

欢迎阅读 Clash Verge Rev TUN 模式配置教程。

TUN（Network Tunnel）是 Clash Verge Rev 最重要的功能之一。开启 TUN 模式后，软件能够接管系统网络流量，实现更加完整、稳定的代理体验。

本教程将详细介绍 TUN 模式的工作原理、开启方法、常见问题以及最佳实践，帮助你快速完成配置。

如果尚未完成软件安装或订阅导入，请先阅读：

* [[Clash-Verge-Rev-Installation-Guide]]
* [[How-to-Import-Subscription-Links]]

---

# 什么是 TUN 模式？

TUN（Tunnel）是一种系统级虚拟网络接口技术。

开启 TUN 模式后，Clash Verge Rev 会创建一个虚拟网络适配器，将系统流量交由 Mihomo 内核统一处理，再根据规则决定流量的去向。

相比仅开启系统代理，TUN 模式具有以下优势：

* 支持更多应用程序代理
* 提高代理兼容性
* 支持 UDP 流量
* 支持游戏和桌面软件
* 减少代理失效的情况
* 更完整地实现规则分流

对于需要长期使用 Clash Verge Rev 的用户，通常建议开启 TUN 模式。

---

# 开启 TUN 模式前的准备

在配置 TUN 模式之前，请确认以下内容。

## 已成功安装 Clash Verge Rev

如果尚未安装，请参考：

➡ [[Clash-Verge-Rev-Installation-Guide]]

---

## 已导入订阅

确保已有可用节点并成功激活配置。

教程：

➡ [[How-to-Import-Subscription-Links]]

---

## 使用管理员权限

Windows 平台建议以管理员身份运行 Clash Verge Rev。

macOS 和 Linux 可能会要求输入系统密码以授予网络权限。

---

# 如何开启 TUN 模式

## 第一步：打开设置

启动 Clash Verge Rev。

进入：

```text
Settings
```

页面。

---

## 第二步：找到 TUN 设置

在设置页面中找到：

```text
TUN Mode
```

或：

```text
Network
```

相关配置。

---

## 第三步：开启 TUN

将：

```text
Enable TUN
```

开关切换为：

```text
ON
```

首次开启时，系统可能请求网络权限。

请允许软件完成配置。

---

## 第四步：等待初始化

Clash Verge Rev 将自动启动 Mihomo 内核并创建虚拟网卡。

初始化完成后，TUN 状态会显示为：

```text
Running
```

说明配置已经生效。

---

# 如何确认 TUN 已开启？

可以通过以下方式检查。

## 查看软件状态

进入 Settings 页面。

如果显示：

```text
TUN Running
```

说明 TUN 已正常运行。

---

## 查看日志

进入：

```text
Logs
```

页面。

若日志中没有出现 TUN 初始化失败或权限错误，通常表示运行正常。

---

## 测试网络

打开浏览器访问常用网站。

如果能够正常访问并按照代理规则运行，说明 TUN 模式已成功接管网络流量。

---

# TUN 模式的优势

相比传统系统代理模式，TUN 模式具有更多优点。

## 更完整的代理能力

不仅浏览器能够使用代理，许多桌面软件、游戏平台以及开发工具也能够正常工作。

---

## 支持 UDP 流量

许多网络应用依赖 UDP 协议。

开启 TUN 后，这类应用能够获得更好的兼容性。

---

## 更稳定的规则分流

所有流量统一交由 Mihomo 处理。

能够更准确地执行：

* DIRECT
* PROXY
* REJECT
* GEOIP
* RULE-SET

等规则。

---

## 更好的网络兼容性

对于部分无法识别系统代理的软件，TUN 模式通常能够正常接管网络连接。

---

# 推荐搭配配置

开启 TUN 后，建议继续完成以下配置。

## DNS 防泄漏

开启 TUN 后建议同时配置 DNS，避免 DNS 请求绕过代理。

教程：

➡ [[DNS-Leak-Protection-Setup]]

---

## Mihomo 配置优化

进一步优化规则、DNS 与分流策略。

教程：

➡ [[Mihomo-Configuration-Guide]]

---

## Fake-IP 模式

了解 Fake-IP 与 Redir-Host 的区别，根据自己的网络环境选择更合适的模式。

教程：

➡ [[Fake-IP-vs-Redir-Host]]

---

# 常见问题

## 无法开启 TUN

可能原因：

* 软件没有管理员权限
* 系统安全软件阻止
* 网络驱动异常
* Mihomo 内核未正常启动

建议重新启动 Clash Verge Rev，并确认系统权限。

---

## 开启后无法联网

建议检查：

* 是否选择了可用节点
* 订阅是否正常
* DNS 配置是否正确
* 代理规则是否存在冲突

如仍无法解决，请参考：

➡ [[Clash-Verge-Rev-Not-Working]]

---

## TUN 自动关闭

部分系统更新、安全软件或网络驱动异常可能导致 TUN 被关闭。

建议：

* 更新 Clash Verge Rev
* 重启软件
* 检查系统网络权限

---

## CPU 占用较高

在大量规则或复杂网络环境下，TUN 模式可能增加一定资源占用。

建议：

* 保持 Mihomo 为最新版本
* 精简规则集
* 定期更新订阅

---

# 使用建议

为了获得更稳定的网络体验，推荐以下配置方式：

* 使用最新版本的 Clash Verge Rev
* 定期更新订阅配置
* 开启 TUN 模式
* 配置 DNS 防泄漏
* 使用合理的规则集
* 定期检查日志信息

这些配置能够显著提升代理稳定性，并减少网络异常。

---

# 下一步阅读

完成 TUN 配置后，建议继续阅读：

1. [[DNS-Leak-Protection-Setup]]
2. [[Mihomo-Configuration-Guide]]
3. [[Fake-IP-vs-Redir-Host]]
4. [[Clash-Verge-Rev-Not-Working]]

通过以上教程，你可以进一步完善 Clash Verge Rev 的网络配置，充分发挥 Mihomo 内核在规则分流、DNS 管理和系统代理方面的优势。