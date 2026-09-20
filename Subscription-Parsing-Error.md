# Subscription Parsing Error：Clash Verge Rev 订阅解析失败完整排查指南

> **适用场景：** Clash Verge Rev 导入订阅失败、订阅解析失败、订阅配置校验失败、更新订阅报错、`error sending request for url`、`invalid yaml`、`remote profile data is invalid yaml`、订阅地址能在浏览器打开但 Clash Verge Rev 无法导入等问题。

在使用 Clash Verge Rev 的过程中，**Subscription Parsing Error（订阅解析错误）** 是一个非常容易被误判的问题。

很多人看到“订阅导入失败”，第一反应是：

> “是不是软件坏了？”
> “是不是订阅失效了？”
> “是不是 YAML 配置写错了？”
> “重新安装 Clash Verge Rev 能不能解决？”

实际上，这几个问题完全可能对应不同的故障位置。

订阅导入并不是简单地把一个 URL 粘贴进软件，然后下载一个文件这么简单。一次完整的订阅导入，至少涉及：

```text
订阅地址
   ↓
DNS 解析
   ↓
建立网络连接
   ↓
TLS / HTTPS
   ↓
HTTP 请求
   ↓
服务器响应
   ↓
重定向 / 身份验证
   ↓
获取响应正文
   ↓
识别订阅格式
   ↓
YAML / JSON / Base64 等内容解析
   ↓
转换为 Clash / Mihomo 配置
   ↓
配置字段校验
   ↓
保存本地配置
   ↓
启动 / 应用 Mihomo Core
```

任何一个环节出现问题，最终都可能表现成一句非常笼统的：

```text
Subscription Parsing Error
```

所以这篇 Guide 不建议采用“重新安装软件、重新复制链接”这种简单处理方式，而是从**错误发生在哪一层**开始定位。

---

## 一、先判断：你遇到的到底是不是“解析错误”？

“订阅导入失败”并不等于“订阅解析失败”。

这是排查时最重要的一点。

Clash Verge Rev 的订阅问题，大致可以分成以下几类：

| 错误类型       | 常见表现                                      | 更可能的问题               |
| ---------- | ----------------------------------------- | -------------------- |
| URL 请求失败   | `error sending request for url`           | 网络、DNS、TLS、客户端请求     |
| HTTP 状态异常  | `301 Moved Permanently`、`403`、`404`、`429` | 服务器、重定向、权限、限流        |
| 响应内容错误     | `invalid yaml`                            | 返回内容不是有效 YAML        |
| 内容格式错误     | 解析失败、节点为空                                 | 订阅格式或转换结果异常          |
| 配置校验失败     | `订阅配置校验失败`                                | 配置结构、字段或运行时验证        |
| Core 通信失败  | `Failed to connect to verge-mihomo`       | Mihomo Core / 服务进程   |
| 首次可以，更新失败  | 第一次导入正常，后续更新失败                            | 更新请求、缓存、服务端响应变化      |
| 浏览器正常，软件失败 | 浏览器能打开，CVR 无法导入                           | 请求方式、UA、重定向、TLS、兼容性等 |
| 更新后突然失败    | 升级版本后所有订阅异常                               | 客户端版本、后端行为或兼容性       |

例如，上游曾出现过 `the remote profile data is invalid yaml` 的实际错误日志，这类情况已经不是单纯的“URL 连不上”，而是**客户端拿到了响应，但响应内容无法按照预期配置格式解析**。

而 `error sending request for url` 则更应该先从网络请求层排查。上游 Issue 中也出现过这种错误，即使用户通过浏览器访问同一订阅地址没有明显问题。

因此：

> **不要看到“订阅失败”就直接修改 YAML。**

先看错误发生在哪一层。

---

# 二、最简单的判断方法：浏览器打开订阅链接

拿到你的订阅 URL 后，可以先做一个非常简单的测试。

把订阅地址复制到浏览器地址栏。

这里不是为了判断“浏览器能不能打开”，而是要观察：

> **浏览器实际拿到的是什么内容？**

可能出现下面几种情况。

### 情况 1：下载的是 YAML 配置

例如：

```yaml
mixed-port: 7890

proxies:
  - name: "Example"
    type: ss
    server: example.com
    port: 443
    cipher: aes-128-gcm
    password: example-password

proxy-groups:
  - name: Proxy
    type: select
    proxies:
      - Example

rules:
  - MATCH,Proxy
```

这种情况下，至少可以说明：

* URL 可以访问；
* 服务器有响应；
* 返回内容看起来像 Clash/Mihomo 配置；
* 下一步应该检查配置兼容性。

但这仍然**不能证明 Clash Verge Rev 一定能够正常使用**。

因为 YAML 能被解析，不代表其中的所有字段都符合当前内核要求。

---

### 情况 2：浏览器显示一串 Base64

例如：

```text
dm1lc3M6Ly9leGFtcGxl...
```

或者是一长串没有明显 YAML 结构的字符。

这种情况并不一定代表订阅错误。

一些订阅服务并不会直接返回完整 YAML，而是返回特定编码格式，再由客户端或转换服务处理。

此时需要确认：

* 订阅服务针对的客户端类型；
* 是否提供 Clash / Mihomo 专用订阅；
* 是否需要订阅转换；
* 当前订阅 URL 是否带有客户端参数；
* 服务商是否已经停止某种旧格式。

---

### 情况 3：打开后出现 HTML 页面

例如：

```html
<!DOCTYPE html>
<html>
<head>
    <title>Login</title>
</head>
...
```

或者：

```html
Access Denied
```

又或者：

```text
Cloudflare
Checking your browser...
```

这就非常关键。

因为：

> **浏览器能打开 ≠ Clash Verge Rev 拿到的是订阅配置。**

浏览器拿到的可能只是：

* 登录页面；
* WAF 验证页面；
* CDN 错误页面；
* 403 页面；
* 404 页面；
* 人机验证页面；
* 网站首页；
* 过期提示页面。

如果客户端把这些 HTML 当成 YAML 解析，自然就会出现类似：

```text
invalid yaml
```

或者：

```text
remote profile data is invalid yaml
```

---

# 三、最常见的问题：订阅 URL 返回的根本不是订阅

这是实际排查中非常值得单独拿出来讲的一类。

假设你认为服务器返回：

```yaml
proxies:
  ...
```

实际上服务器返回：

```html
<!DOCTYPE html>
<html>
...
```

那么 Clash Verge Rev 的解析器看到的就是：

```text
<!DOCTYPE html>
```

这当然不是一个正常的 Clash 配置。

因此，如果错误日志里面出现：

```text
invalid yaml
```

不要立刻认为：

> “我的 YAML 写错了。”

如果这是远程订阅，那么你甚至可能**从来没有编辑过这个 YAML**。

更准确的说法应该是：

> 客户端获取到的远程响应内容，无法作为当前配置格式解析。

这和“本地 YAML 文件语法错误”不是一回事。

---

# 四、如何确认订阅服务器到底返回了什么？

如果你比较熟悉电脑操作，可以进一步检查 HTTP 响应。

Linux / macOS 可以使用：

```bash
curl -I "你的订阅链接"
```

如果希望直接查看正文：

```bash
curl -L "你的订阅链接"
```

Windows PowerShell 可以尝试：

```powershell
Invoke-WebRequest "你的订阅链接"
```

重点观察：

```text
HTTP/1.1 200 OK
```

或者：

```text
301 Moved Permanently
302 Found
403 Forbidden
404 Not Found
429 Too Many Requests
500 Internal Server Error
```

这些状态码的含义完全不同。

---

## 4.1 200 OK 也不代表订阅正确

这是一个非常容易忽略的小细节。

很多人看到：

```text
200 OK
```

就认为：

> “服务器没有问题。”

其实不一定。

例如：

```text
HTTP/2 200
content-type: text/html
```

返回的是 HTML。

或者：

```text
HTTP/2 200
content-type: application/json
```

返回的是一个 API 错误：

```json
{
  "error": "subscription expired"
}
```

HTTP 层面是成功的。

但对于 Clash Verge Rev 来说：

> **内容仍然不是合法的 Clash/Mihomo 配置。**

因此排查订阅时不要只看状态码。

还要看：

```text
HTTP Status
Content-Type
Response Body
```

三个东西一起看。

---

# 五、301 / 302 重定向为什么值得注意？

如果日志出现：

```text
301 Moved Permanently
```

或者：

```text
302 Found
```

不要简单理解成：

> “网站打不开。”

这意味着订阅服务器告诉客户端：

> “你访问的地址已经被转移到另一个地址。”

例如：

```text
https://example.com/sub
```

被转到：

```text
https://example.com/sub/
```

也可能转到：

```text
https://www.example.com/sub
```

甚至可能转到：

```text
https://example.com/login
```

最后一种尤其危险。

因为浏览器会自动处理很多重定向，所以用户肉眼看到的是正常页面。

而不同版本、不同 HTTP 客户端、不同请求方式对重定向的处理可能存在差异。

上游曾有用户报告升级到某个版本后，订阅导入失败并出现：

```text
status 301 Moved Permanently
```

这说明“浏览器能打开”并不能完全排除请求层兼容问题。

---

# 六、订阅地址能打开，但 Clash Verge Rev 仍然报错怎么办？

这是非常常见的一种情况。

建议按照下面顺序检查。

### 第一步：复制原始订阅地址

不要手动重新输入。

确认：

```text
https://
```

没有变成：

```text
http://
```

同时检查 URL 后面的参数。

例如：

```text
?token=xxxxx
```

不要漏掉。

有些订阅 URL 的核心认证信息就在：

```text
token=
```

后面。

---

### 第二步：不要把订阅链接改成网站首页

例如服务商给你：

```text
https://example.com/api/v1/client/subscribe?token=xxxx
```

不要只复制：

```text
https://example.com
```

也不要只复制：

```text
https://example.com/api/
```

订阅接口通常不是普通网页。

---

### 第三步：检查 URL 是否经过短链

例如：

```text
https://short.example/abc123
```

短链可能继续跳转到：

```text
https://example.com/subscription?id=xxx
```

甚至跳到登录页面。

如果 Clash Verge Rev 无法正确处理该链路，可以尝试使用最终订阅地址。

---

# 七、为什么“浏览器正常，Clash Verge Rev 不正常”？

这是 Subscription Parsing Error 中最容易让人困惑的地方。

浏览器和 Clash Verge Rev 并不是同一种 HTTP 客户端。

它们可能在以下方面存在差异：

* User-Agent；
* DNS 解析方式；
* TLS 实现；
* IPv4 / IPv6；
* HTTP 重定向；
* 代理环境；
* Cookie；
* 登录状态；
* HTTPS 证书处理；
* 网络栈；
* 请求头；
* 连接超时；
* 服务器对客户端的访问策略。

所以：

```text
浏览器可以访问
```

只能证明：

> **浏览器这条访问路径可以得到某种响应。**

不能直接证明：

> **Clash Verge Rev 的订阅请求一定能得到同样的响应。**

---

# 八、一个非常容易忽略的问题：订阅服务要求登录

有些服务商把订阅接口放在账号体系下面。

浏览器打开时，因为浏览器已经保存了 Cookie：

```text
session=xxxx
```

所以服务器知道：

> 这个用户已经登录。

但 Clash Verge Rev 发出的订阅请求没有这个 Cookie。

于是服务器返回：

```text
302 → /login
```

或者：

```text
401 Unauthorized
```

甚至：

```text
403 Forbidden
```

如果最终客户端拿到的是登录 HTML 页面，那么继续解析当然会失败。

因此：

> **不要用“浏览器能打开”作为订阅有效性的唯一证明。**

尤其是那些需要登录才能访问的订阅地址。

---

# 九、403 Forbidden：服务器拒绝了请求

如果看到：

```text
403 Forbidden
```

通常应该优先考虑服务器侧限制。

常见原因包括：

* IP 被限制；
* User-Agent 被限制；
* 请求频率过高；
* CDN/WAF 拦截；
* 地区限制；
* 防盗链；
* 需要特定请求头；
* 订阅权限发生变化；
* Token 无效。

这种情况下反复修改 Clash Verge Rev 本地 YAML，通常没有意义。

因为：

> 请求根本没有拿到正常订阅内容。

---

# 十、404 Not Found：订阅链接可能已经失效

如果返回：

```text
404 Not Found
```

重点检查：

1. 订阅 URL 是否复制完整；
2. Token 是否发生变化；
3. 服务商是否更换订阅地址；
4. 原来的订阅接口是否已经下线；
5. 是否误删了 URL 参数；
6. 是否使用了旧订阅链接。

有些服务商会在重置订阅后生成新的 Token。

这种情况下：

```text
旧 URL
```

即使之前使用了一年，也可能突然失效。

---

# 十一、429 Too Many Requests：不要疯狂点击“更新订阅”

如果服务器返回：

```text
429 Too Many Requests
```

意思通常是请求过于频繁。

例如你连续点击：

```text
更新
更新
更新
更新
更新
```

可能进一步触发限流。

正确做法反而是：

> **停止重复更新，等待限流窗口结束。**

然后检查：

* 自动更新间隔；
* 是否同时运行多个客户端；
* 是否多个设备共享同一订阅 Token；
* 是否脚本频繁请求；
* 是否短时间内进行了大量节点测试。

---

# 十二、`invalid yaml` 到底是什么意思？

这是 Subscription Parsing Error 中非常典型的一条错误。

例如：

```text
the remote profile data is invalid yaml
```

它通常意味着：

> 客户端获取到了响应正文，但无法将正文解析成有效的 YAML 配置。

注意：

**这不一定是你本地配置文件的问题。**

如果订阅是远程 URL，那么首先应该检查远程响应。

---

## 12.1 正常 YAML 的基本结构

例如：

```yaml
mixed-port: 7890

mode: rule

proxies:
  - name: Example
    type: ss
    server: example.com
    port: 443
    cipher: aes-128-gcm
    password: example-password

proxy-groups:
  - name: Proxy
    type: select
    proxies:
      - Example

rules:
  - MATCH,Proxy
```

这是一个非常简化的示例。

实际订阅可能包含：

```yaml
dns:
proxy-providers:
proxy-groups:
rule-providers:
rules:
tun:
sniffer:
experimental:
```

等更多内容。

---

# 十三、YAML 能解析，不代表配置一定能用

这是第二个很重要的区别。

假设 YAML 语法没有错误：

```yaml
proxy-groups:
  - name: Proxy
    type: select
    proxies:
      - Example
```

解析器可以读懂。

但是如果：

```text
Example
```

实际上不存在于当前代理列表中，那么配置运行时仍然可能出现问题。

因此需要区分：

```text
YAML Syntax
```

和：

```text
Configuration Validation
```

以及：

```text
Runtime
```

三个阶段。

---

# 十四、订阅解析失败的三层模型

排查时可以直接使用这个模型：

```text
第一层：能不能拿到数据？
        ↓
第二层：拿到的数据能不能解析？
        ↓
第三层：解析后的配置能不能运行？
```

对应关系：

| 层级     | 主要问题           | 典型错误                           |
| ------ | -------------- | ------------------------------ |
| 网络层    | 请求失败           | error sending request          |
| HTTP 层 | 状态异常           | 301 / 403 / 404 / 429          |
| 内容层    | 内容不是预期格式       | invalid yaml                   |
| 配置层    | 字段/结构不符合要求     | validation failed              |
| Core 层 | Mihomo 无法启动或通信 | verge-mihomo connection failed |

这个划分比单纯搜索“Clash 订阅失败怎么办”更有价值，因为每一种错误的处理方式完全不同。

---

# 十五、Base64、URI、YAML：不要把订阅格式混在一起

一些用户会遇到这样的情况：

```text
vmess://...
vless://...
ss://...
trojan://...
hysteria2://...
```

这类内容本身并不是完整的 Clash YAML。

它们属于不同的节点 URI 表示方式。

如果你把一个面向其他客户端的订阅地址直接放进 Clash Verge Rev，最终可能出现：

```text
无法解析
```

或者：

```text
没有节点
```

或者：

```text
配置校验失败
```

这时应该确认服务商是否提供：

> **Clash / Clash Meta / Mihomo 格式订阅**

而不是单纯看“这个 URL 能不能打开”。

---

# 十六、为什么订阅转换也可能造成解析失败？

如果使用了订阅转换服务，中间实际上多了一层：

```text
原始订阅
   ↓
订阅转换服务
   ↓
转换后的 YAML
   ↓
Clash Verge Rev
```

于是问题可能出现在：

```text
原始订阅
```

也可能出现在：

```text
转换器
```

还可能出现在：

```text
转换后的 YAML
```

例如：

```text
原始节点正常
↓
转换器版本变化
↓
生成新的配置
↓
Clash Verge Rev 无法识别某个字段
```

所以如果你最近刚修改：

* 订阅转换参数；
* 节点筛选规则；
* 排除规则；
* 代理组；
* DNS；
* TUN；
* Rule Provider；

不要忽略转换链路。

---

# 十七、一个很实用的办法：保存一次“正常订阅”和一次“异常订阅”

如果你的订阅以前正常，现在突然失败，建议不要立即删除旧配置。

可以保留：

```text
正常版本
异常版本
```

然后比较：

```text
proxies
proxy-groups
proxy-providers
rule-providers
dns
tun
rules
```

发生变化的位置。

例如原来：

```yaml
proxy-groups:
  - name: Proxy
    type: select
```

现在变成：

```yaml
proxy-groups:
  - name: Proxy
    type: select
    include-all: true
    filter: "..."
```

如果恰好在配置更新后出现错误，那么就有一个明确的排查方向。

---

# 十八、不要一上来就删除所有配置

遇到：

```text
订阅解析失败
```

很多人会直接：

```text
卸载 Clash Verge Rev
↓
删除 AppData
↓
重新安装
↓
重新导入
```

这个方法有时候有效，但并不适合作为第一步。

原因很简单：

如果真正的问题是：

```text
订阅服务器返回 HTML
```

你重装十次也不会改变服务器返回内容。

如果问题是：

```text
订阅 URL 已过期
```

重装也没有意义。

如果问题是：

```text
服务器返回 403
```

重新安装仍然是 403。

如果问题是：

```text
当前版本存在兼容性问题
```

甚至可能重新安装后还是同一个版本。

因此建议：

> **先确定故障层级，再决定是否清理配置。**

---

# 十九、检查 Clash Verge Rev 本身是否异常

如果：

```text
所有订阅都失败
```

而不是：

```text
某一个订阅失败
```

那么客户端本身的可能性就需要提高。

尤其是以下情况：

* 更新 Clash Verge Rev 后立即出现；
* 多个不同订阅同时失败；
* 浏览器访问均正常；
* curl / PowerShell 获取内容正常；
* 换其他订阅仍然失败；
* 日志在请求之前就直接报错；
* 同一订阅在旧版本正常。

上游历史 Issue 中就存在“升级某个版本后无法更新订阅”的案例，例如 v2.0.3 曾有用户报告多个不同订阅均出现请求错误，而在此前版本没有这个问题。

也存在版本升级后首次导入失败、浏览器正常而客户端失败的报告。

因此：

> **“最新版”不等于“当前环境下一定没有兼容性问题”。**

---

# 二十、如何判断是不是版本问题？

不要凭感觉判断。

可以做一个非常简单的 A/B Test。

假设：

```text
当前版本：v2.5.x
```

测试：

```text
订阅 A
订阅 B
订阅 C
```

如果：

```text
A ❌
B ❌
C ❌
```

然后：

```text
旧版本 A ✅
```

那么“版本相关性”就明显提高。

如果：

```text
A ❌
B ❌
C ❌
```

但所有客户端都失败，则应该优先怀疑：

```text
订阅服务器
网络环境
DNS
TLS
服务端接口
```

而不是直接归咎于 Clash Verge Rev。

---

# 二十一、特别注意 DNS

有时候订阅 URL 本身没有问题，但域名无法正常解析。

例如：

```text
https://sub.example.com/xxxx
```

浏览器通过系统 DNS 能解析：

```text
sub.example.com
↓
1.2.3.4
```

而 Clash Verge Rev 当前网络环境使用了另一套 DNS 路径。

于是可能出现：

```text
DNS resolution failed
```

或者最终表现为：

```text
error sending request for url
```

这时可以继续阅读：

[[DNS-Configuration-Guide]]

如果你正在使用复杂的 DNS、Fake-IP 或 TUN 配置，还可以结合：

[[DNS-Leak-Protection-Setup]]

以及：

[[DoH-vs-DoT]]

一起检查。

---

# 二十二、IPv6 也是一个经常被忽略的变量

有些域名同时存在：

```text
A
AAAA
```

也就是：

```text
IPv4
IPv6
```

如果当前网络的 IPv6 路由质量很差，就可能出现一种非常奇怪的现象：

```text
浏览器偶尔正常
Clash Verge Rev 请求失败
```

或者：

```text
Windows 正常
某些 Linux 环境失败
```

或者：

```text
移动网络正常
家庭宽带失败
```

因此在排查订阅请求时，可以分别验证：

```text
IPv4
IPv6
```

而不是只测试：

```text
域名是否能打开
```

---

# 二十三、HTTPS 证书问题

如果订阅地址使用：

```text
https://
```

还涉及 TLS。

例如服务器证书：

* 已过期；
* 域名不匹配；
* 证书链异常；
* 中间证书缺失；
* CDN 配置错误；
* 系统时间异常。

浏览器有时会给出非常明显的提示，而程序端可能只显示：

```text
request failed
```

所以如果是：

```text
error sending request for url
```

不要只盯着 Clash 配置。

---

# 二十四、系统时间错误也值得检查

这是一个非常小、但实际排障中容易漏掉的细节。

如果电脑系统时间明显错误：

```text
2026 年
```

却被设置成：

```text
2024 年
```

HTTPS TLS 证书有效期判断可能受到影响。

因此：

> 如果所有 HTTPS 订阅突然无法请求，顺手检查一下系统时间并不浪费时间。

尤其是：

* 新装系统；
* 虚拟机；
* 双系统；
* BIOS 电池异常；
* 手动修改过系统时间；

这些环境更值得检查。

---

# 二十五、订阅 Token 失效

很多订阅地址看起来只是一个普通 URL：

```text
https://example.com/api/sub?token=abcdef
```

实际上：

```text
token=abcdef
```

可能就是身份凭证。

如果：

* 重置订阅；
* 更换套餐；
* 重新生成订阅；
* 管理后台刷新 Token；
* 服务商封禁旧 Token；

旧 URL 就可能失效。

常见表现：

```text
403
401
404
```

或者返回：

```json
{
  "message": "invalid token"
}
```

此时不应该修改 Clash Verge Rev 配置。

应该从订阅提供方重新获取有效地址。

---

# 二十六、订阅过期和订阅解析失败不是同一个问题

服务商可能返回：

```text
subscription expired
```

或者：

```text
traffic exhausted
```

或者：

```text
account disabled
```

从人的角度看：

> “订阅导入失败。”

但从技术角度看：

> HTTP 请求可能成功，只是服务端返回了一个业务错误。

这类问题属于：

```text
服务端业务状态
```

而不是：

```text
YAML 解析器
```

---

# 二十七、首次导入成功，后续更新失败怎么办？

这种情况值得单独排查。

例如：

```text
第一次导入       ✅
第二天更新       ❌
第三天更新       ❌
```

首先不要认为配置突然坏了。

应该问三个问题：

### 1. 原来的订阅 URL 有没有变化？

有些服务商会更新订阅接口。

### 2. 服务器返回内容有没有变化？

以前返回：

```yaml
proxies:
```

现在可能返回：

```html
subscription expired
```

### 3. 当前版本的请求是否发生变化？

如果：

```text
旧版本更新成功
当前版本更新失败
```

就需要进一步考虑客户端版本因素。

---

# 二十八、订阅配置校验失败怎么办？

如果看到：

```text
订阅配置校验失败
```

不要马上把它理解成：

> “订阅链接失效。”

因为“校验失败”可能发生在更靠后的阶段。

建议先确认：

```text
订阅是否成功下载
        ↓
响应内容是否正确
        ↓
YAML 是否可以解析
        ↓
配置结构是否完整
        ↓
字段是否符合当前 Core
        ↓
Core 是否能够应用配置
```

例如上游近期就有 v2.5.2 用户报告“订阅配置校验失败”的问题。Issue 中给出了具体订阅 URL 和运行环境，但从单条 Issue 本身不能直接推出所有用户都是同一个原因。

这也是为什么排查时需要日志，而不是只看错误标题。

---

# 二十九、`verge-mihomo` 连接失败不要和订阅解析混为一谈

例如日志出现：

```text
Failed to connect to named pipe:
\\.\pipe\verge-mihomo
```

这类错误更偏向：

```text
Clash Verge Rev GUI
        ↓
Mihomo Core
```

之间的通信问题。

它和：

```text
订阅服务器
        ↓
Clash Verge Rev
```

是两个不同方向。

如果 Core 根本没有正常运行，即使订阅内容完全正确，也可能无法正常应用。

这时候应该继续查看：

[[Mihomo-Configuration-Guide]]

以及：

[[Troubleshooting]]

---

# 三十、不要把“订阅解析”和“节点不可用”混在一起

如果订阅成功导入：

```text
订阅 ✅
节点列表 ✅
代理组 ✅
```

但节点：

```text
全部超时
```

那么已经不是 Subscription Parsing Error。

这属于：

```text
节点连接问题
```

应该转向：

[[Proxy-Node-Latency-Test]]

以及：

[[Hysteria2-UDP-Diagnostics]]

等网络层排查。

这一区分非常重要。

否则你会在 YAML 里面折腾半天，但真正的问题可能只是：

```text
节点服务器不可达
```

---

# 三十一、一个完整的订阅排查实验

如果你现在正好遇到 Subscription Parsing Error，可以按照下面的实验执行。

## 实验 A：浏览器测试

```text
订阅 URL
↓
浏览器打开
```

记录：

```text
是否打开
是否下载
返回什么内容
是否需要登录
是否跳转
```

---

## 实验 B：命令行测试

```bash
curl -L "订阅链接"
```

观察：

```text
HTTP 状态
重定向
最终内容
```

---

## 实验 C：换一个网络

例如：

```text
当前网络 ❌
手机热点 ✅
```

如果出现这种结果：

> 问题更可能与当前网络、DNS、出口、运营商链路或访问策略有关。

如果：

```text
两个网络都 ❌
```

继续看订阅服务器和客户端。

---

## 实验 D：换一个订阅

```text
订阅 A ❌
订阅 B ❌
```

说明：

> 客户端/网络因素的优先级提高。

如果：

```text
订阅 A ❌
订阅 B ✅
```

说明：

> 更应该调查 A 的服务器、格式或订阅参数。

---

## 实验 E：换版本

如果条件允许：

```text
当前版本 ❌
旧版本 ✅
```

记录：

```text
Clash Verge Rev 版本
Mihomo Core 版本
操作系统
```

不要只写：

> “最新版不能用。”

这种信息对后续排查价值很低。

---

# 三十二、建议建立一个“订阅问题诊断表”

遇到问题时，可以直接填写：

| 项目                 | 结果                           |
| ------------------ | ---------------------------- |
| Clash Verge Rev 版本 | v2.x.x                       |
| 操作系统               | Windows / macOS / Linux      |
| Mihomo Core        | v1.x.x                       |
| 订阅数量               | 1 / 多个                       |
| 所有订阅失败             | 是 / 否                        |
| 浏览器打开              | 成功 / 失败                      |
| curl 请求            | 成功 / 失败                      |
| HTTP 状态            | 200 / 301 / 403 / 404 / 429  |
| Content-Type       | YAML / JSON / HTML / Unknown |
| 是否需要登录             | 是 / 否                        |
| 是否发生跳转             | 是 / 否                        |
| 手机热点测试             | 成功 / 失败                      |
| 旧版本测试              | 成功 / 失败                      |
| 错误关键词              | xxx                          |
| 日志时间               | xxxx-xx-xx xx:xx             |

这张表比：

> “我的订阅不能用了怎么办？”

有用得多。

---

# 三十三、如果你需要提交 Issue，应该提供什么？

如果最后仍然无法确定原因，再提交 Issue。

推荐提供：

```text
Clash Verge Rev Version:
Operating System:
OS Version:
Architecture:
Mihomo Core Version:

Problem:
Subscription import/update failed.

Error:
粘贴完整错误信息

Reproduction:
1. Open Clash Verge Rev
2. Add subscription
3. Click Update
4. Error appears

Browser:
Subscription URL can/cannot be opened.

curl:
Can/cannot retrieve response.

Network:
Wi-Fi / Ethernet / Mobile Hotspot

Other clients:
Works / Does not work
```

但是：

> **不要直接公开完整订阅 URL。**

因为订阅地址里面很可能包含：

```text
token
uuid
user id
access key
```

如果必须提供 URL，应该脱敏。

例如：

```text
https://example.com/api/subscribe?token=REDACTED
```

不要公开真实 Token。

---

# 三十四、最容易犯的 10 个错误

## 错误 1：看到失败就重装

如果服务器返回 403，重装软件不会让服务器变成 200。

---

## 错误 2：只测试浏览器

浏览器能打开不代表程序拿到的是同样响应。

---

## 错误 3：只看 HTTP 200

200 可能对应 HTML、JSON 错误页面或登录页面。

---

## 错误 4：看到 invalid yaml 就修改本地 YAML

远程订阅返回 HTML，也会触发 YAML 解析失败。

---

## 错误 5：不停点击更新

遇到 429 时反复点击可能让问题更加明显。

---

## 错误 6：直接删除全部配置

这样可能丢失：

* 代理组；
* 自定义规则；
* DNS；
* TUN 设置；
* 本地配置。

---

## 错误 7：忽略版本变化

如果升级后才出现问题，版本因素应该进入排查范围。

---

## 错误 8：把 Core 问题当成订阅问题

`verge-mihomo` 无法运行时，即使订阅内容正确，也可能无法应用。

---

## 错误 9：公开完整订阅 URL

订阅 Token 往往相当于访问凭证。

---

## 错误 10：只说“不能用”

真正有价值的信息应该是：

```text
什么版本
什么系统
哪个订阅
什么错误
什么时候发生
浏览器是否正常
命令行是否正常
其他网络是否正常
其他版本是否正常
```

---

# 三十五、快速判断表

如果你不想看完整排查流程，可以直接看这里。

| 现象                                    | 优先检查             |
| ------------------------------------- | ---------------- |
| `error sending request for url`       | DNS、网络、TLS、客户端请求 |
| `301 Moved Permanently`               | 重定向、订阅 URL       |
| `302 Found`                           | 登录页、重定向          |
| `401 Unauthorized`                    | Token、认证         |
| `403 Forbidden`                       | 权限、IP、WAF、Token  |
| `404 Not Found`                       | URL 是否失效         |
| `429 Too Many Requests`               | 请求频率             |
| `invalid yaml`                        | 返回内容、YAML 格式     |
| `remote profile data is invalid yaml` | 远程响应不是有效配置       |
| `订阅配置校验失败`                            | 配置结构、字段、Core     |
| `verge-mihomo connection failed`      | Mihomo Core      |
| 浏览器正常、CVR 失败                          | 请求链路差异           |
| 所有订阅都失败                               | 客户端/网络优先         |
| 只有一个订阅失败                              | 订阅服务优先           |
| 手机热点正常、Wi-Fi 失败                       | 当前网络/DNS         |
| 旧版本正常、新版本失败                           | 版本兼容性            |

---

# 三十六、推荐的实际排查顺序

如果是我自己遇到这个问题，我不会一上来改配置。

我会按照：

```text
① 看完整错误
      ↓
② 浏览器访问订阅
      ↓
③ 看返回内容
      ↓
④ 检查 HTTP 状态
      ↓
⑤ curl / PowerShell 测试
      ↓
⑥ 换网络
      ↓
⑦ 换另一个订阅
      ↓
⑧ 判断是否只有当前版本出现
      ↓
⑨ 检查 YAML / 配置结构
      ↓
⑩ 检查 Mihomo Core
```

这样做的好处是：

> 每一步都在缩小问题范围。

而不是：

```text
重装
↓
还是失败
↓
改 DNS
↓
还是失败
↓
改 TUN
↓
还是失败
↓
删除配置
↓
还是失败
```

这种排查方式很容易把简单问题变成复杂问题。

---

# 三十七、一个最小化测试配置

如果你已经确认订阅返回的是 YAML，但不确定到底是订阅内容还是自己的复杂配置出了问题，可以建立一个最小测试环境。

例如：

```yaml
mixed-port: 7890

mode: rule

log-level: info

proxies:
  - name: Test
    type: socks5
    server: 127.0.0.1
    port: 1080

proxy-groups:
  - name: Proxy
    type: select
    proxies:
      - Test

rules:
  - MATCH,Proxy
```

这里的目的不是让这份配置直接成为你的生产配置。

而是建立一个：

> **最小可验证环境。**

如果最小配置能够正常运行，而原订阅无法应用，那么问题范围就进一步缩小到了：

```text
原订阅内容
复杂规则
Provider
Proxy Group
DNS
TUN
或其他高级字段
```

如果最小配置也无法运行，那么应该进一步检查：

```text
客户端
Core
系统环境
网络
```

---

# 三十八、订阅 Provider 和直接订阅 URL不是一回事

当配置比较复杂时，还可能使用：

```yaml
proxy-providers:
```

例如：

```yaml
proxy-providers:
  my-provider:
    type: http
    url: "https://example.com/sub"
    interval: 86400
    path: ./proxy-providers/my-provider.yaml
```

这种方式下，订阅数据是作为 Provider 被管理，而不是简单地把所有节点直接塞进主配置。

如果 Provider 更新异常，可能出现：

```text
Provider 更新失败
```

但主配置本身仍然存在。

因此：

> 订阅失败时一定要确认你使用的是“远程配置订阅”，还是“proxy-provider”。

这两种结构的排查位置并不完全相同。

如果你需要深入理解 Provider，可以继续阅读：

[[Proxy-Providers]]

---

# 三十九、为什么订阅内容越复杂，排查越需要分层？

现在很多订阅已经不只是：

```yaml
proxies:
proxy-groups:
rules:
```

还可能包含：

```yaml
proxy-providers:
rule-providers:
dns:
tun:
sniffer:
geodata-mode:
experimental:
hosts:
listeners:
```

当所有东西都塞进一份配置时，一个错误可能看起来像：

> “订阅导入失败。”

实际上可能只是某一个高级字段不符合当前环境。

因此比较复杂的配置，建议把问题拆成：

```text
远程订阅
↓
Provider
↓
Proxy Group
↓
Rule Provider
↓
DNS
↓
TUN
↓
Runtime
```

如果你正在维护复杂的 Mihomo 配置，可以继续参考：

[[Mihomo-Configuration-Guide]]

---

# 四十、订阅解析失败和 TUN 无法使用是两个阶段

很多用户会这样描述：

> “订阅导入失败，所以 TUN 不能用。”

严格来说，两者并没有直接的因果关系。

正常流程应该是：

```text
订阅成功
   ↓
配置生成
   ↓
配置验证
   ↓
Mihomo Core 启动
   ↓
TUN 启动
```

如果订阅在第一阶段已经失败：

```text
订阅 ❌
```

后面的：

```text
TUN
DNS
规则
代理组
```

都还没有真正进入正常运行状态。

所以不要在订阅尚未成功导入时，先花大量时间修改 TUN。

如果已经确认订阅正常，但 TUN 仍然不能工作，再阅读：

[[Enable-TUN-Mode]]

和：

[[TUN-Mode-Not-Working]]

---

# 四十一、如果订阅导入成功，但节点不显示

这又是另外一种情况。

例如：

```text
订阅导入成功
↓
配置成功
↓
Proxy Groups 出现
↓
节点数量为 0
```

这时候不应该继续搜索：

```text
Subscription Parsing Error
```

更应该检查：

* 节点筛选；
* Provider；
* `filter`；
* `exclude-filter`；
* 代理组引用；
* 节点类型；
* 配置转换结果。

可以继续查看：

[[Nodes-Not-Displayed]]

以及：

[[Proxy-Groups]]

---

# 四十二、如果只有某一个节点不能连接

假设：

```text
订阅导入 ✅
节点显示 ✅
代理组正常 ✅
```

但是：

```text
节点 A ❌
节点 B ❌
节点 C ✅
```

这已经不是订阅解析问题。

这时候应该转向：

[[Proxy-Node-Latency-Test]]

如果是 Hysteria2 等 UDP 类协议，则可以进一步检查：

[[Hysteria2-UDP-Diagnostics]]

---

# 四十三、为什么这篇 Guide 不建议给出“一键修复”？

因为 Subscription Parsing Error 并不存在一个通用的一键修复方案。

例如：

```text
A 用户：
订阅 URL 过期

B 用户：
DNS 无法解析

C 用户：
服务器返回 HTML

D 用户：
YAML 字段不兼容

E 用户：
HTTP 301

F 用户：
429 限流

G 用户：
Mihomo Core 没启动

H 用户：
升级版本后出现兼容问题
```

它们全部可能被用户描述为：

> “Clash Verge Rev 订阅导入失败。”

如果给所有人一个：

```text
删除配置 → 重装软件
```

实际上是在浪费排查时间。

更好的方式是：

> **先找到错误发生的位置，再处理对应的问题。**

---

# 四十四、一个适合长期使用的订阅健康检查习惯

如果你长期使用 Clash Verge Rev，可以建立一个很简单的习惯。

每次修改订阅后记录：

```text
日期
Clash Verge Rev 版本
Mihomo Core 版本
订阅数量
节点数量
Provider 数量
规则数量
DNS 模式
TUN 状态
```

例如：

```text
2026-09-20

Clash Verge Rev: v2.x.x
Mihomo: v1.x.x

Subscriptions: 2
Providers: 4
Nodes: 186
Rule Providers: 8

DNS: Fake-IP
TUN: Enabled
Mode: Rule
```

以后出现问题时，你就知道：

> “到底是什么发生变化了。”

这比凭记忆判断：

> “好像昨天还正常。”

可靠很多。

---

# 四十五、最终排查清单

如果现在屏幕上正显示：

```text
Subscription Parsing Error
```

按照下面这张清单逐项确认。

### URL

* [ ] URL 是否完整
* [ ] `https://` 是否正确
* [ ] Token 是否完整
* [ ] URL 是否过期
* [ ] 是否使用短链
* [ ] 是否需要登录

### 网络

* [ ] DNS 能否解析
* [ ] IPv4 是否正常
* [ ] IPv6 是否异常
* [ ] HTTPS 是否正常
* [ ] 系统时间是否正确
* [ ] 换网络是否正常

### HTTP

* [ ] 是否返回 200
* [ ] 是否 301 / 302
* [ ] 是否 401
* [ ] 是否 403
* [ ] 是否 404
* [ ] 是否 429
* [ ] 是否 5xx

### 内容

* [ ] 返回的是 YAML 吗？
* [ ] 返回的是 JSON 吗？
* [ ] 返回的是 HTML 吗？
* [ ] 是否为 Base64 / URI 格式？
* [ ] 是否经过订阅转换？
* [ ] 转换结果是否有效？

### Clash Verge Rev

* [ ] 当前版本是多少？
* [ ] 是否刚升级？
* [ ] 所有订阅都失败吗？
* [ ] 只有一个订阅失败吗？
* [ ] 旧版本是否正常？
* [ ] 日志具体报什么？

### Mihomo

* [ ] Core 是否正常启动？
* [ ] 配置是否验证通过？
* [ ] Provider 是否正常？
* [ ] Proxy Group 是否正常？
* [ ] Rule Provider 是否正常？

---

# 四十六、最终结论

**Subscription Parsing Error 并不是一个单一错误，而是一整个订阅处理链上的问题集合。**

最有效的排查方式不是反复点击“更新订阅”，也不是看到错误就删除配置，而是把整个过程拆成：

```text
URL
 ↓
DNS
 ↓
网络
 ↓
TLS
 ↓
HTTP
 ↓
Response
 ↓
Format
 ↓
YAML
 ↓
Configuration Validation
 ↓
Mihomo Core
 ↓
Runtime
```

只要能够确定：

> **错误究竟发生在哪一层**

后面的处理就会简单很多。

可以把下面这条判断逻辑记下来：

```text
所有订阅都失败？
    ↓
是
    ↓
检查客户端 / 网络 / Core

只有一个订阅失败？
    ↓
是
    ↓
检查订阅服务 / URL / Token / 格式

浏览器也打不开？
    ↓
检查 URL / DNS / 网络 / 服务端

浏览器能打开，但返回 HTML？
    ↓
检查登录 / WAF / 重定向 / 权限

HTTP 200，但 invalid yaml？
    ↓
检查 Response Body

301 / 302？
    ↓
检查最终 URL / 重定向

403？
    ↓
检查权限 / Token / IP / WAF

429？
    ↓
停止重复更新，检查请求频率

YAML 正常，但配置校验失败？
    ↓
检查字段 / 结构 / Core

配置正常，但 Core 无法应用？
    ↓
检查 Mihomo 服务和运行环境
```

这也是为什么处理 Clash Verge Rev 订阅问题时，**“能打开订阅链接”只是第一步，不是最终结论。**

如果你已经确认订阅内容本身没有问题，那么下一步应该进入客户端、Mihomo Core、DNS 或网络层，而不是继续修改订阅 YAML。

---

## 相关 Wiki

### 订阅与配置

* [[Import-Subscription]]
* [[Clash-Verge-Rev-Configuration]]
* [[Mihomo-Configuration-Guide]]
* [[Proxy-Providers]]
* [[Proxy-Groups]]
* [[Rule-Provider-Configuration]]

### DNS 与网络

* [[DNS-Configuration-Guide]]
* [[DNS-Leak-Protection-Setup]]
* [[DoH-vs-DoT]]
* [[DNS-Performance]]
* [[Proxy-Node-Latency-Test]]

### TUN 与运行环境

* [[Enable-TUN-Mode]]
* [[TUN-Mode-Not-Working]]
* [[Fake-IP-vs-Redir-Host]]
* [[Clash-Verge-Rev-Startup-Optimization]]
* [[Clash-Verge-Rev-Performance-Optimization]]

### 协议与高级配置

* [[Hysteria2-Server-Setup]]
* [[Hysteria2-UDP-Diagnostics]]
* [[Reality-Configuration-Tutorial]]
* [[Rule-Based-Proxy-Configuration]]

### 故障排查

* [[Nodes-Not-Displayed]]
* [[Clash-Verge-Rev-Not-Working]]
* [[Troubleshooting]]
* [[FAQ]]

---

## 一句话记忆

> **订阅导入失败，先查“拿到了什么”，再查“能不能解析”，最后才查“能不能运行”。**

不要把：

```text
网络错误
```

当成：

```text
YAML 错误
```

也不要把：

```text
YAML 错误
```

当成：

```text
Mihomo Core 错误
```

更不要把：

```text
节点连接失败
```

重新归类成：

```text
订阅解析失败
```

把故障分层之后，Clash Verge Rev 的绝大多数订阅问题都会比想象中容易定位。