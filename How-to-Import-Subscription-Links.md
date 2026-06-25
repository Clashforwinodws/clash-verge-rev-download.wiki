# How to Import Subscription Links

欢迎阅读 Clash Verge Rev 订阅链接导入教程。

订阅链接是 Clash Verge Rev 获取节点信息、代理规则以及配置更新的主要方式。对于大多数用户而言，在完成软件安装后，导入订阅链接是开始使用 Clash Verge Rev 的第一步。

本教程将详细介绍如何添加订阅、更新订阅以及管理多个配置文件。

> 如果尚未安装 Clash Verge Rev，请先阅读：
>
> ➡ [[Clash-Verge-Rev-Installation-Guide]]

---

# 什么是订阅链接？

订阅链接（Subscription URL）是服务商提供的专属配置地址。

通过订阅链接，Clash Verge Rev 可以自动获取：

* 节点服务器信息
* 代理配置
* 分流规则
* DNS 设置
* 节点更新内容

相比手动添加节点，订阅方式更加高效，后续维护也更加方便。

当服务商新增节点或更新配置时，只需更新订阅即可同步最新内容。

---

# 导入订阅前准备

在开始之前，请确保以下条件已经满足。

## 已成功安装 Clash Verge Rev

软件能够正常启动并进入主界面。

如果尚未安装，请参考：

➡ [[Clash-Verge-Rev-Installation-Guide]]

---

## 获取订阅链接

订阅链接通常由服务商后台提供。

示例：

```text
https://example.com/api/v1/client/subscribe?token=xxxxxxxxxxxx
```

每个用户的订阅链接通常是唯一的，请妥善保管，不要公开分享。

---

# 导入订阅链接

## 第一步：打开 Profiles 页面

启动 Clash Verge Rev。

在左侧菜单栏进入：

```text
Profiles
```

这里用于管理所有配置文件和订阅。

---

## 第二步：添加配置

点击右上角：

```text
Import
```

或者：

```text
New Profile
```

按钮。

---

## 第三步：选择 URL 导入

在弹出的菜单中选择：

```text
Import From URL
```

---

## 第四步：填写订阅地址

将服务商提供的订阅链接粘贴到输入框。

例如：

```text
https://example.com/api/v1/client/subscribe?token=xxxxxxxxxxxx
```

---

## 第五步：设置配置名称

建议填写容易识别的名称。

例如：

```text
Main Subscription
HK Premium
JP Streaming
Office Network
```

方便后续管理多个订阅。

---

## 第六步：完成导入

点击：

```text
Import
```

等待几秒钟后，新的配置文件将出现在 Profiles 列表中。

至此，订阅导入完成。

---

# 激活订阅配置

导入成功后，需要启用配置。

进入：

```text
Profiles
```

找到刚刚导入的配置。

点击：

```text
Activate
```

或：

```text
Use
```

将其设置为当前配置。

---

# 查看节点是否加载成功

进入：

```text
Proxies
```

页面。

如果订阅导入正常，你将看到：

* 节点列表
* 自动选择组
* 手动选择组
* 地区分类节点

这说明 Clash Verge Rev 已成功读取订阅内容。

---

# 更新订阅

随着服务商不断调整节点，建议定期更新订阅。

## 手动更新

进入：

```text
Profiles
```

找到对应配置。

点击：

```text
Update
```

即可同步最新节点信息。

---

## 自动更新

进入：

```text
Settings
```

找到：

```text
Profile Update
```

设置。

开启：

```text
Auto Update
```

推荐设置：

* 每 12 小时更新一次
* 每天更新一次

这样能够自动获取最新节点和配置。

---

# 管理多个订阅

Clash Verge Rev 支持同时导入多个订阅。

例如：

* 主力机场
* 备用机场
* 测试节点
* 企业网络

都可以分别保存和切换。

---

## 推荐命名方式

建议使用：

```text
HK Premium
JP Streaming
US Backup
Office VPN
```

避免：

```text
Profile 1
Profile 2
New Config
```

这样后期管理会更加方便。

---

# 导入订阅后推荐配置

成功导入订阅后，建议继续完成以下设置。

## 开启 TUN 模式

TUN 模式能够实现系统级代理。

教程：

➡ [[Enable-TUN-Mode]]

---

## 配置 DNS 防泄漏

避免 DNS 请求绕过代理。

教程：

➡ [[DNS-Leak-Protection-Setup]]

---

## 学习 Mihomo 配置

深入了解规则分流与网络优化。

教程：

➡ [[Mihomo-Configuration-Guide]]

---

# 常见问题

## 订阅导入失败

可能原因：

* 订阅链接填写错误
* 网络连接异常
* 订阅已失效
* 服务商服务器故障

建议重新复制完整链接后再次尝试。

---

## 更新订阅失败

请检查：

* 网络是否正常
* 订阅是否过期
* 服务商后台是否可访问

---

## 节点数量显示为 0

通常表示：

* 订阅内容为空
* 配置解析失败
* 服务商配置异常

建议重新更新订阅。

---

## 导入成功但无法连接

请检查：

* 节点是否可用
* 是否开启系统代理
* 是否启用 TUN 模式
* DNS 配置是否正确

详细排查请参考：

➡ [[Clash-Verge-Rev-Not-Working]]

---

# 安全建议

为了保障账户安全，建议：

* 不公开分享订阅链接
* 定期更新订阅
* 使用可信来源的配置文件
* 开启 DNS 防泄漏保护
* 保持 Clash Verge Rev 为最新版本

---

# 下一步阅读

推荐按照以下顺序继续配置：

1. [[Enable-TUN-Mode]]
2. [[DNS-Leak-Protection-Setup]]
3. [[Mihomo-Configuration-Guide]]
4. [[Fake-IP-vs-Redir-Host]]
5. [[Clash-Verge-Rev-Not-Working]]

完成以上配置后，你将能够更稳定、更高效地使用 Clash Verge Rev 与 Mihomo 内核提供的全部功能。
