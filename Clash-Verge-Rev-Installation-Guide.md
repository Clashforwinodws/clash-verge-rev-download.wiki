# Clash Verge Rev 安装教程

欢迎阅读 Clash Verge Rev 安装指南。

本教程将详细介绍如何在 Windows、macOS 和 Linux 系统上安装 Clash Verge Rev，并完成首次启动前的必要准备工作。

如果你是第一次接触 Clash Verge Rev，建议按照本文顺序阅读，并在安装完成后继续阅读：

* [[How-to-Import-Subscription-Links]]
* [[Enable-TUN-Mode]]
* [[DNS-Leak-Protection-Setup]]

---

# 什么是 Clash Verge Rev？

Clash Verge Rev 是一款基于 Mihomo（Clash Meta）核心开发的现代化代理客户端。

相比传统 Clash 客户端，它提供了更加友好的图形界面、更完善的配置管理能力以及跨平台支持。

主要特点包括：

* 支持 Windows、macOS 和 Linux
* 集成 Mihomo 内核
* 支持 TUN 模式
* 支持规则分流
* 支持 Fake-IP 与 Redir-Host
* 支持 VLESS、Trojan、Shadowsocks、Hysteria2、WireGuard 等协议
* 实时日志与节点测速

对于大多数用户而言，Clash Verge Rev 可以作为日常网络代理与规则管理的统一入口。

---

# 安装前准备

在开始安装之前，请确认以下条件：

## 系统要求

### Windows

支持：

* Windows 10
* Windows 11

建议使用 64 位系统。

---

### macOS

支持：

* macOS 12+
* Intel Mac
* Apple Silicon（M1 / M2 / M3）

---

### Linux

支持：

* Ubuntu
* Debian
* Fedora
* Arch Linux
* 其他主流发行版

---

# 下载 Clash Verge Rev

推荐通过以下渠道获取安装包：
[📦 Download](https://github.com/Clashforwinodws/clash-verge-rev-download/releases)
## GitHub Releases

进入 Releases 页面下载对应系统版本。

选择：

* Windows Installer
* macOS DMG
* Linux AppImage
* Linux Deb
* Linux RPM

请根据自己的操作系统选择对应安装包。

---

# Windows 安装教程

## 第一步：下载安装包

下载 Windows Installer 文件。

通常为：

```text
Clash.Verge.Rev_x.x.x_x64-setup.exe
```

---

## 第二步：运行安装程序

双击安装包。

按照安装向导完成安装。

推荐保持默认安装路径。

---

## 第三步：启动软件

安装完成后：

开始菜单 → Clash Verge Rev

首次启动可能需要数秒时间初始化。

---

## 第四步：允许系统权限

部分环境下：

Windows Defender

或

防火墙

可能弹出网络访问提示。

建议选择：

✔ 允许访问

否则可能影响后续网络代理功能。

---

# macOS 安装教程

## 下载 DMG 文件

下载对应版本：

```text
Clash.Verge.Rev_x.x.x.dmg
```

---

## 安装应用

打开 DMG 文件。

拖动 Clash Verge Rev 至：

Applications

文件夹。

---

## 首次启动

首次运行时：

系统可能提示：

“无法验证开发者”

解决方法：

系统设置

→ 隐私与安全性

→ 仍要打开

即可正常启动。

---

# Linux 安装教程

根据发行版选择：

### AppImage

赋予执行权限：

```bash
chmod +x Clash.Verge.Rev.AppImage
```

运行：

```bash
./Clash.Verge.Rev.AppImage
```

---

### Debian / Ubuntu

安装：

```bash
sudo dpkg -i clash-verge-rev.deb
```

修复依赖：

```bash
sudo apt --fix-broken install
```

---

### Fedora

安装：

```bash
sudo rpm -ivh clash-verge-rev.rpm
```

---

# 首次启动检查

安装成功后建议检查：

## 软件界面是否正常显示

应看到：

* 首页 Dashboard
* Profiles
* Proxies
* Rules
* Logs
* Settings

等功能模块。

---

## Mihomo 内核状态

进入：

Settings

查看 Core 状态。

正常情况下会显示：

Running

---

## 网络权限

确保：

* 防火墙未阻止
* 系统代理权限正常
* 网络连接可用

---

# 安装完成后做什么？

安装只是第一步。

Clash Verge Rev 本身并不会自动连接网络。

接下来需要：

## 导入订阅

继续阅读：

➡ [[How-to-Import-Subscription-Links]]

---

## 开启 TUN 模式

继续阅读：

➡ [[Enable-TUN-Mode]]

---

## 配置 DNS 防泄漏

继续阅读：

➡ [[DNS-Leak-Protection-Setup]]

---

## 学习 Mihomo 配置

继续阅读：

➡ [[Mihomo-Configuration-Guide]]

---

# 常见安装问题

## 软件无法启动

可能原因：

* 系统权限不足
* 杀毒软件拦截
* 安装文件损坏

建议重新下载安装包后再次安装。

---

## Windows 安装后闪退

尝试：

* 以管理员身份运行
* 更新系统运行库
* 暂时关闭第三方安全软件

---

## macOS 提示无法打开

进入：

系统设置 → 隐私与安全性

选择：

仍要打开

即可解决。

---

## Linux 无法运行 AppImage

检查执行权限：

```bash
chmod +x Clash.Verge.Rev.AppImage
```

---

# 下一步阅读

推荐阅读顺序：

1. [[How-to-Import-Subscription-Links]]
2. [[Enable-TUN-Mode]]
3. [[DNS-Leak-Protection-Setup]]
4. [[Mihomo-Configuration-Guide]]
5. [[Fake-IP-vs-Redir-Host]]

通过以上教程，你将完成 Clash Verge Rev 从安装到实际使用的完整配置流程。