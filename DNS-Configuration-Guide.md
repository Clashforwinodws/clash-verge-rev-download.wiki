# DNS Configuration Guide：Clash Verge Rev DNS 配置与深度排查指南

> **适用场景：** Clash Verge Rev DNS 配置、DNS 覆写、DNS 泄漏、Fake-IP、Redir-Host、DoH、DoT、DNS 污染、DNS 解析失败、TUN 模式 DNS、国内外域名分流、代理节点解析失败、DNS 速度优化以及 Clash Verge Rev DNS 异常排查。

DNS 是 Clash Verge Rev 里最容易被低估、同时也最容易配置过头的一部分。

很多人第一次配置 Clash Verge Rev，只关注：

```text
节点
代理组
规则
TUN
```

等到出现：

```text
Google 打不开
某些网站偶尔打不开
节点显示正常但无法连接
国内网站变慢
国外网站解析到奇怪的 IP
TUN 开启后部分软件失效
浏览器可以访问，其他程序不行
```

才开始怀疑 DNS。

实际上，DNS 并不是简单地填写一个：

```yaml
nameserver:
  - 8.8.8.8
```

就结束了。

在 Mihomo 环境里，DNS 还涉及：

* 系统 DNS；
* Mihomo 内置 DNS；
* `nameserver`；
* `fallback`；
* `nameserver-policy`；
* `proxy-server-nameserver`；
* `direct-nameserver`；
* Fake-IP；
* Redir-Host；
* TUN；
* DNS 劫持；
* 路由规则；
* IPv4 / IPv6；
* DoH / DoT；
* DNS 缓存；
* Hosts；
* Rule Provider；
* 节点域名解析；
* 直连域名解析。

当前 Mihomo 官方文档也明确区分了默认 DNS、代理节点域名解析、直连出口域名解析以及按域名匹配的 DNS Policy。

所以真正值得研究的问题不是：

> “哪个 DNS 最快？”

而是：

> **“什么域名，在什么场景下，应该由哪个 DNS 解析？”**

这才是 Clash Verge Rev DNS 配置的核心。

---

# 一、先理解：DNS 到底在 Clash Verge Rev 里负责什么？

DNS 的基础任务非常简单：

```text
example.com
    ↓
DNS
    ↓
93.184.216.34
```

浏览器实际上无法直接连接：

```text
example.com
```

而是需要先得到 IP 地址。

所以最基本的访问过程是：

```text
输入域名
   ↓
DNS 查询
   ↓
得到 IP
   ↓
建立连接
   ↓
HTTP / HTTPS
```

问题在于，Clash Verge Rev 并不是一个普通浏览器。

当你开启代理、规则模式、Fake-IP 或 TUN 后，DNS 已经进入整个流量处理链。

可以理解成：

```text
应用程序
   ↓
域名请求
   ↓
Clash / Mihomo DNS
   ↓
DNS Policy
   ├── 国内 DNS
   ├── DoH
   ├── DoT
   ├── Fallback
   └── 指定 DNS
   ↓
得到解析结果
   ↓
规则判断
   ↓
DIRECT / PROXY / REJECT
   ↓
建立连接
```

所以：

> **DNS 配置实际上会影响后面的代理路由。**

这也是为什么 DNS 配错后，表现经常不是“DNS 报错”，而是：

```text
网页打不开
```

或者：

```text
节点超时
```

甚至：

```text
TUN 某些应用无法连接
```

---

# 二、Clash Verge Rev 的 DNS 和系统 DNS 有什么区别？

这是新手最容易混淆的问题。

电脑本身就有 DNS。

例如：

```text
Windows
    ↓
网络适配器
    ↓
DNS Server
```

可能来自：

* 路由器；
* DHCP；
* 手工设置；
* VPN；
* 企业网络；
* 移动网络。

而 Mihomo 也可以运行自己的 DNS 模块。

例如：

```yaml
dns:
  enable: true
```

这意味着：

> Mihomo 自己参与域名解析。

官方文档中，`enable` 控制 Mihomo DNS 是否启用；关闭时则会使用系统 DNS。

因此：

```text
系统 DNS
```

和：

```text
Mihomo DNS
```

并不是同一个东西。

---

# 三、为什么打开 DNS 后，有时候感觉“什么都没变化”？

因为 DNS 配置是否真正影响流量，取决于整个网络模式。

例如：

```text
系统代理
```

和：

```text
TUN
```

处理方式并不完全一样。

系统代理通常只影响支持 HTTP / SOCKS 代理的应用。

而 TUN 的目标是接管更广泛的系统流量。

因此：

```text
浏览器
```

可能正常使用代理。

但：

```text
某个游戏
某个命令行程序
某个 Electron 应用
某个系统服务
```

仍然可能走自己的 DNS。

这也是为什么：

> **“Clash Verge Rev 里 DNS 已经配置好了”并不自动等于“整个操作系统所有 DNS 请求都已经按照你的预期走了”。**

近期 Clash Verge Rev 社区讨论中也有人专门询问“DNS 覆写”和“启用 DNS”的区别。相关答复指出，GUI 中的 DNS 覆写主要涉及是否让 GUI 配置覆盖配置文件，而“启用 DNS”则关系到 Mihomo DNS 服务本身是否开启，尤其与 TUN 场景有关。

---

# 四、DNS Configuration Guide：先确定你想解决什么问题

不要一上来复制一份所谓“万能 DNS 配置”。

先判断自己的目标。

常见目标其实有很多：

| 目标          | 应该重点关注                         |
| ----------- | ------------------------------ |
| 国内网站正常      | nameserver / nameserver-policy |
| 国外域名稳定      | fallback / DoH / DoT           |
| 防 DNS 污染    | 加密 DNS / Policy                |
| 减少 DNS 泄漏   | TUN / DNS 接管 / 路由              |
| 节点域名解析      | proxy-server-nameserver        |
| DIRECT 域名解析 | direct-nameserver              |
| Fake-IP     | enhanced-mode                  |
| 局域网设备       | fake-ip-filter                 |
| 某些域名指定 DNS  | nameserver-policy              |
| DNS 速度      | 缓存 / 服务器距离 / 查询链路              |
| TUN 应用无法访问  | DNS 接管 / Fake-IP / 系统 DNS      |
| IPv6 问题     | ipv6 / A / AAAA                |
| 企业内网        | Hosts / 内部 DNS / Policy        |

所以最合理的思路是：

> **先定义 DNS 的任务，再决定配置。**

---

# 五、Mihomo DNS 最重要的几个字段

一份比较完整的 DNS 配置可能长这样：

```yaml
dns:
  enable: true
  cache-algorithm: arc
  prefer-h3: false
  listen: 0.0.0.0:1053
  ipv6: false

  default-nameserver:
    - 223.5.5.5

  enhanced-mode: fake-ip

  fake-ip-range: 198.18.0.1/16

  nameserver:
    - https://doh.pub/dns-query
    - https://dns.alidns.com/dns-query

  fallback:
    - tls://1.1.1.1
    - tls://8.8.8.8

  proxy-server-nameserver:
    - https://doh.pub/dns-query

  direct-nameserver:
    - system
```

官方 Mihomo DNS 示例中同样包含 `default-nameserver`、`nameserver`、`fallback`、`proxy-server-nameserver`、`direct-nameserver`、`nameserver-policy` 等字段。

但不要看到配置长就觉得越专业。

DNS 最怕的就是：

> **每个字段都打开，但没人知道它到底解决什么问题。**

下面逐个拆。

---

# 六、`default-nameserver`：它不是普通的主 DNS

很多人第一次看到：

```yaml
default-nameserver:
  - 223.5.5.5
```

会认为：

> “这是默认 DNS。”

其实不应该这么简单理解。

Mihomo 文档说明，`default-nameserver` 用于解析 DNS 服务器本身的域名，而且要求配置 IP，也可以使用加密 DNS。

比如：

```yaml
nameserver:
  - https://dns.example.com/dns-query
```

这里：

```text
dns.example.com
```

本身也是一个域名。

程序需要先知道：

```text
dns.example.com
↓
IP
```

才能去连接 DoH 服务。

于是：

```text
default-nameserver
```

就有了意义。

这也是 DNS 配置里一个很容易被忽略的“套娃”问题：

```text
解析 DNS 服务器
        ↓
才能访问 DNS 服务器
        ↓
才能解析其他域名
```

---

# 七、`nameserver`：最基础的 DNS 查询入口

最常见的写法：

```yaml
nameserver:
  - 223.5.5.5
  - 119.29.29.29
```

或者：

```yaml
nameserver:
  - https://doh.pub/dns-query
```

它可以理解为：

> **普通域名查询默认使用的 DNS。**

但“默认”不代表所有域名永远都会使用它。

因为后面还有：

```yaml
nameserver-policy:
```

---

# 八、`fallback`：不是简单的“第二 DNS”

例如：

```yaml
fallback:
  - tls://1.1.1.1
  - tls://8.8.8.8
```

很多教程会简单说：

> “这是备用 DNS。”

这句话不算错，但太粗糙。

Mihomo 的 `fallback` 配合 `fallback-filter` 可以根据解析结果进行筛选。官方文档说明，配置 `fallback` 后会涉及 `fallback-filter`，其中可以通过 GEOIP、GeoSite、IP 网段和域名等条件判断是否采用 fallback 结果。

因此它更适合被理解为：

> **另一套 DNS 解析来源，用于在特定条件下获得更合适的结果。**

---

# 九、为什么不要把所有 DNS 都塞进 `fallback`？

例如有人会写：

```yaml
fallback:
  - 223.5.5.5
  - 119.29.29.29
  - 1.1.1.1
  - 8.8.8.8
  - 9.9.9.9
  - 208.67.222.222
```

看起来非常豪华。

实际上未必。

DNS 服务器越多，并不代表：

```text
速度越快
```

也不代表：

```text
结果越准确
```

更不代表：

```text
故障越少
```

因为最终真正重要的是：

* 查询路径；
* 响应时间；
* 地理位置；
* 网络可达性；
* 返回结果；
* Policy；
* fallback-filter。

配置几十个 DNS，往往只是让故障排查变得困难。

---

# 十、`nameserver-policy`：真正值得花时间学习的部分

如果你只记住 DNS 配置里的一个高级字段，我更建议记：

```yaml
nameserver-policy:
```

因为它解决了一个非常现实的问题：

> **不同域名，不一定应该使用同一个 DNS。**

例如：

```yaml
nameserver-policy:
  "geosite:cn":
    - https://doh.pub/dns-query

  "+.google.com":
    - https://1.1.1.1/dns-query

  "+.youtube.com":
    - https://1.1.1.1/dns-query
```

官方文档说明，`nameserver-policy` 可以针对域名指定解析服务器，支持域名通配，而且优先于普通的 `nameserver/fallback` 查询。

这就是 DNS 分流。

---

# 十一、为什么 DNS 分流比“找一个万能 DNS”更实用？

假设你访问：

```text
example.cn
```

和：

```text
example.com
```

两者的最佳解析路径可能不同。

如果强行：

```text
所有域名
↓
同一个 DNS
```

就会产生很多不必要的问题。

更合理的是：

```text
国内域名
   ↓
国内解析

海外域名
   ↓
另一套解析

内网域名
   ↓
内网 DNS

特殊域名
   ↓
指定 DNS
```

这才是成熟的 DNS 架构。

---

# 十二、域名通配符怎么写？

常见形式：

```yaml
nameserver-policy:
  "+.example.com":
    - https://dns.example.com/dns-query
```

`+.example.com` 的目的，是匹配：

```text
example.com
www.example.com
api.example.com
cdn.example.com
```

实际使用时，建议把 Policy 做得有目的，而不是：

```text
每个网站写一条
```

如果有大量域名，应该考虑：

* GeoSite；
* Rule Set；
* 规则集；
* 更高层级的域名分类。

否则配置很快就会变成：

```text
几百行 DNS Policy
```

最后连自己都不想维护。

---

# 十三、`proxy-server-nameserver`：很多“节点连不上”其实应该看这里

这是 DNS 配置中非常值得单独拿出来的一项。

假设你的节点：

```yaml
proxies:
  - name: Singapore
    type: ss
    server: sg.example.com
    port: 443
```

那么 Mihomo 首先需要知道：

```text
sg.example.com
↓
IP
```

才能连接节点。

这个解析过程和：

```text
用户访问 google.com
```

不是完全同一个场景。

Mihomo 官方文档明确说明，`proxy-server-nameserver` 专门用于**解析代理节点域名**。如果没有配置，它会跟随 `nameserver-policy`、`nameserver` 和 `fallback`。

因此，如果出现：

```text
节点全部超时
```

但：

```text
DNS 普通查询正常
```

就应该检查：

```yaml
proxy-server-nameserver:
```

---

# 十四、为什么会出现“鸡生蛋”问题？

这是 DNS + Proxy 最有意思的地方。

假设：

```text
节点服务器：
proxy.example.com
```

你想通过代理去访问 DNS。

但是：

```text
连接代理
↓
需要先解析 proxy.example.com
↓
解析 DNS
↓
又想通过代理
```

于是：

```text
代理需要 DNS
DNS 又需要代理
代理又没建立
```

形成：

```text
DNS → Proxy → DNS → Proxy
```

这就是典型的循环依赖。

Mihomo 官方文档也专门提醒，如果 DNS 查询需要通过代理，应配置 `proxy-server-nameserver`，避免这种问题。

所以：

> **代理节点的域名解析最好有一条独立、明确的路径。**

---

# 十五、`direct-nameserver`：给 DIRECT 出口准备的 DNS

假设：

```text
国内网站
↓
DIRECT
```

那么这个域名最终由直连出口建立连接。

此时可以使用：

```yaml
direct-nameserver:
  - system
```

或者指定其他 DNS。

Mihomo 官方文档将它定义为：

> 用于 direct 出口的域名解析 DNS。

如果没有配置，则会跟随 `nameserver-policy`、`nameserver` 和 `fallback`。

这个字段对于复杂的：

```text
国内直连
海外代理
内网直连
```

环境尤其有用。

---

# 十六、`direct-nameserver-follow-policy` 是什么？

例如：

```yaml
direct-nameserver:
  - system

direct-nameserver-follow-policy: true
```

它决定直连 DNS 是否遵循：

```yaml
nameserver-policy:
```

官方文档说明，该选项只有在 `direct-nameserver` 已配置时才生效，默认是不遵循 Policy。

这个地方非常容易产生误会。

如果你发现：

```text
我明明写了 nameserver-policy
```

但某些 DIRECT 请求却没有按照你想象的 DNS 走，

就应该检查：

```text
direct-nameserver
direct-nameserver-follow-policy
```

而不是不断增加 DNS 服务器。

---

# 十七、DoH 和 DoT：不是“越加密越快”

常见的 DNS 加密方式包括：

```text
DNS
DoH
DoT
```

简单理解：

### 普通 DNS

```text
客户端
 ↓
UDP/TCP 53
 ↓
DNS Server
```

### DoT

```text
客户端
 ↓
TLS
 ↓
DNS Server
```

### DoH

```text
客户端
 ↓
HTTPS
 ↓
DNS Server
```

DoH / DoT 的核心价值是：

> **改变 DNS 查询的传输方式，并提高传输过程的隐私与抗篡改能力。**

但：

> **加密 ≠ 自动更快。**

如果 DoH 服务器距离很远，网络质量差，那么普通 DNS 反而可能更快。

如果 DoH 服务器就在附近，并且网络稳定，DoH 也可能表现很好。

因此 DNS 优化应该测试：

```text
解析延迟
失败率
结果质量
稳定性
```

而不是只看：

```text
服务器名字听起来是不是高级
```

---

# 十八、一个简单的 DoH 配置

例如：

```yaml
dns:
  enable: true

  default-nameserver:
    - 223.5.5.5

  nameserver:
    - https://doh.pub/dns-query
    - https://dns.alidns.com/dns-query
```

这类写法属于比较容易理解的基础配置。

如果你的网络环境对某些 DoH 地址访问不稳定，可以测试不同服务，但不要一次添加十几个。

---

# 十九、DoT 配置

例如：

```yaml
dns:
  enable: true

  default-nameserver:
    - 223.5.5.5

  nameserver:
    - tls://1.1.1.1
    - tls://8.8.8.8
```

DoT 和 DoH 的选择没有必要变成“谁更先进”的争论。

更实际的判断方法是：

```text
当前网络
↓
哪个稳定
↓
哪个解析结果符合预期
↓
哪个延迟合理
↓
哪个更容易维护
```

---

# 二十、不要忘记 `default-nameserver`

如果使用：

```yaml
nameserver:
  - https://dns.example.com/dns-query
```

那么：

```text
dns.example.com
```

本身需要解析。

所以建议确保：

```yaml
default-nameserver:
  - 223.5.5.5
```

这样的基础解析路径是可用的。

如果：

```text
default-nameserver
```

本身不可用，就可能出现：

```text
DoH 配了
↓
DoH 连不上
↓
因为 DoH 域名自己都解析不了
```

这是非常典型的 DNS 配置死循环。

---

# 二十一、Fake-IP 到底是什么？

Fake-IP 是 Clash/Mihomo DNS 体系里非常重要的一种增强模式。

例如应用请求：

```text
www.example.com
```

正常情况下：

```text
www.example.com
↓
真实 IP
↓
连接
```

Fake-IP 模式下，Mihomo 可以返回一个虚拟地址，例如：

```text
www.example.com
↓
198.18.x.x
```

之后 Mihomo 根据自己的映射关系知道：

```text
198.18.x.x
=
www.example.com
```

官方 Mihomo DNS 配置中将 `enhanced-mode: fake-ip` 与 `fake-ip-range`、`fake-ip-filter` 等参数放在同一体系中。

---

# 二十二、为什么 Fake-IP 很适合 TUN？

TUN 的一个重要目标是：

> 接管普通应用的网络流量。

很多应用不会主动使用：

```text
HTTP Proxy
SOCKS5
```

但它们仍然会进行：

```text
DNS
TCP
UDP
```

Fake-IP 可以让 Mihomo 更容易建立：

```text
域名
↓
Fake-IP
↓
Mihomo
↓
原始域名
↓
规则匹配
↓
代理 / 直连
```

因此 Fake-IP 经常与：

```text
TUN
```

一起使用。

但要注意：

> **Fake-IP 不是开启 TUN 的唯一条件，也不是所有应用都适合无条件使用。**

---

# 二十三、Fake-IP 最重要的配置之一：`fake-ip-filter`

例如：

```yaml
fake-ip-filter:
  - '*.lan'
```

为什么需要排除？

因为局域网里有大量本地服务：

```text
router.lan
nas.local
printer.local
```

这些域名不一定应该被映射成：

```text
198.18.x.x
```

而应该保持正常的局域网解析。

官方 Mihomo 配置示例中也包含 `fake-ip-filter`，并以 `*.lan` 作为示例。

---

# 二十四、Fake-IP 不应该“无脑加白名单”

网上经常能看到：

```yaml
fake-ip-filter:
  - '*'
  - '*.lan'
  - '*.local'
  - ...
```

最后过滤了一大堆。

问题是：

> 你到底还剩多少域名在使用 Fake-IP？

如果过滤规则过宽，Fake-IP 的作用会越来越弱。

正确思路是：

```text
遇到明确兼容问题
↓
定位域名
↓
加入 filter
↓
测试
```

而不是：

```text
不知道哪里有问题
↓
把一大堆域名都加入 filter
```

---

# 二十五、`fake-ip-filter-mode`：Blacklist 和 Whitelist 怎么理解？

常见：

```yaml
fake-ip-filter-mode: blacklist
```

可以理解为：

> 默认使用 Fake-IP，匹配到过滤规则的域名除外。

这通常比较适合大多数需要广泛使用 Fake-IP 的环境。

而：

```text
whitelist
```

思路则完全不同：

> 只有符合条件的域名使用 Fake-IP。

两者不要混着理解。

如果切换模式，原来的 filter 含义也会随之发生变化。

---

# 二十六、为什么某些局域网设备突然访问不了？

典型情况：

```text
开启 Fake-IP
↓
局域网设备域名解析异常
↓
NAS 打不开
```

例如：

```text
nas.local
printer.local
router.lan
```

这时先不要怀疑节点。

应该检查：

```yaml
fake-ip-filter:
```

以及：

```text
use-hosts
use-system-hosts
```

Mihomo 官方 DNS 配置默认支持 Hosts 和系统 Hosts。

---

# 二十七、Hosts 在 DNS 里有什么意义？

例如：

```text
192.168.1.10 nas.local
```

这是一条本地映射。

如果配置允许使用 Hosts，那么 DNS 模块可以优先使用这些静态映射。

对于：

```text
NAS
打印机
路由器
开发环境
公司内网
```

非常实用。

如果你发现：

```text
浏览器能访问 IP
域名访问不了
```

可以检查：

```text
Hosts
系统 Hosts
内部 DNS
Fake-IP Filter
```

---

# 二十八、DNS 污染到底是什么？

简单理解：

你查询：

```text
example.com
```

理论上应该得到：

```text
1.2.3.4
```

但某个 DNS 路径返回：

```text
5.6.7.8
```

或者：

```text
NXDOMAIN
```

又或者：

```text
超时
```

这可能导致：

```text
网站打不开
连接到错误服务器
HTTPS 错误
```

但需要注意：

> **不是所有“解析结果不一样”都叫污染。**

CDN、GeoDNS、运营商线路、用户位置、EDNS Client Subnet 都可能让不同 DNS 得到不同 IP。

因此判断 DNS 异常时，不能只看：

```text
两个 DNS 返回的 IP 不一样
```

就下结论。

---

# 二十九、为什么 Google / Cloudflare / CDN 网站经常返回不同 IP？

例如：

```text
DNS A
→ 1.1.1.1

DNS B
→ 2.2.2.2
```

这不一定有问题。

大型服务通常有：

```text
CDN
GeoDNS
Anycast
区域节点
负载均衡
```

不同地区拿到不同 IP 很正常。

真正应该关注：

```text
能不能连接
TLS 是否正常
延迟是否合理
是否频繁失败
是否进入错误地区
```

而不是：

> “为什么 IP 不一样？”

---

# 三十、`fallback-filter` 应该怎么理解？

例如：

```yaml
fallback-filter:
  geoip: true
  geoip-code: CN
```

官方文档中说明，`fallback-filter` 用来筛选 fallback 结果，支持 GEOIP、GeoSite、IP 网段和域名等条件。

它的目的不是：

> “把所有 DNS 都查两遍。”

而是：

> **根据结果判断是否应该采用 fallback。**

因此：

```text
nameserver
↓
得到结果
↓
检查结果
↓
符合条件？
├── 是 → 使用
└── 否 → fallback
```

---

# 三十一、为什么 `geosite` 不是现在所有场景都应该继续照搬？

一些旧配置大量使用：

```yaml
fallback-filter:
  geosite:
    - gfw
```

但当前 Mihomo 官方 DNS 文档已经说明，`fallback-filter.geosite` 已被弃用，更推荐使用：

```yaml
nameserver-policy
```

来处理域名分类。

所以如果你正在维护老配置，看到：

```yaml
fallback-filter:
  geosite:
```

不要机械复制。

可以重新考虑：

```yaml
nameserver-policy:
```

这样的结构。

---

# 三十二、DNS 分流应该怎么设计？

一个比较容易维护的架构可以是：

```text
                    DNS
                     │
          ┌──────────┼──────────┐
          │          │          │
       国内域名    海外域名    内网域名
          │          │          │
       国内 DNS    加密 DNS    内部 DNS
          │          │          │
       DIRECT     PROXY       DIRECT
```

对应配置：

```yaml
dns:
  enable: true

  default-nameserver:
    - 223.5.5.5

  nameserver:
    - https://doh.pub/dns-query

  nameserver-policy:
    "geosite:cn":
      - https://doh.pub/dns-query

    "+.google.com":
      - https://1.1.1.1/dns-query

    "+.youtube.com":
      - https://1.1.1.1/dns-query

  direct-nameserver:
    - system

  proxy-server-nameserver:
    - https://doh.pub/dns-query
```

这只是架构示例，不应该直接认为所有网络环境都应该复制这份配置。

---

# 三十三、为什么 DNS Policy 要和 Rule 分流一起设计？

很多人会把：

```text
DNS 分流
```

和：

```text
Rule 分流
```

完全分开。

其实两者最好一起考虑。

例如：

```text
google.com
```

规则：

```text
PROXY
```

那么 DNS 最好也要有一个稳定的解析路径。

否则可能出现：

```text
DNS 先得到一个不合适的 IP
↓
Rule 再决定 PROXY
↓
最终连接仍然失败
```

所以成熟的配置通常是：

```text
DNS Policy
+
Rule
+
Proxy Group
```

三者一起设计。

---

# 三十四、DNS 和 Rule 并不是完全相同的分流

这是一个容易混淆的概念。

Rule 决定：

```text
这个连接最终走哪里
```

DNS Policy 决定：

```text
这个域名由谁解析
```

所以：

```text
DNS = 解析路径
Rule = 流量路径
```

二者有关联，但职责不同。

如果你希望系统性理解规则，可以继续：

[[Rule-Based-Proxy-Configuration]]

如果正在配置规则集，则继续：

[[Rule-Provider-Configuration]]

---

# 三十五、DNS 泄漏是什么？

所谓 DNS Leak，简单说就是：

> 你以为 DNS 查询经过了 Clash/Mihomo，但实际上部分 DNS 请求仍然直接发送给系统 DNS、路由器或其他 DNS 服务。

例如：

```text
浏览器流量
↓
Clash
↓
PROXY
```

但：

```text
DNS
↓
192.168.1.1
```

这就出现了：

```text
代理走代理
DNS 却走本地
```

因此：

> **“网页走代理”不代表“DNS 一定走代理”。**

---

# 三十六、为什么 TUN 模式更容易遇到 DNS 问题？

因为 TUN 接管的是更广泛的系统流量。

如果：

```text
TUN
```

已经接管：

```text
TCP
UDP
```

但 DNS 仍然：

```text
系统 DNS
```

那么可能出现：

```text
应用
↓
DNS
↓
系统路由器
↓
真实 DNS
```

而不是：

```text
应用
↓
Mihomo DNS
↓
Policy
↓
对应 DNS
```

近期 Clash Verge Rev 的 macOS Issue #7100 就报告过一种相关情况：TUN + Fake-IP 场景下，Mihomo 本地 DNS 本身正常，但普通应用仍使用系统/路由器 DNS，最终导致部分应用连接失败。该 Issue 记录的是特定版本和 macOS 环境，不能直接推导所有平台都会出现同样问题，但它说明了“DNS 模块正常”和“系统 DNS 已经被正确接管”是两个不同问题。

---

# 三十七、DNS 覆写和 DNS 启用不要混淆

在 Clash Verge Rev GUI 里，如果看到：

```text
DNS 覆写
```

以及：

```text
启用 DNS
```

不要把两个开关理解成同一件事情。

相关社区讨论中给出的解释是：

```text
DNS 覆写
=
GUI 的 DNS 设置是否覆盖配置文件中的 DNS 设置

启用 DNS
=
Mihomo DNS 服务是否启用
```

尤其是在 TUN 场景中，两者作用不同。

因此如果你修改 GUI 后发现：

> “我明明设置了 DNS，配置文件为什么还是原来的？”

首先检查是不是开启了相应的覆写逻辑。

---

# 三十八、为什么 DNS 配置改完却“不生效”？

常见原因有：

### 原因 1：配置文件被 GUI 覆盖

你修改：

```yaml
dns:
```

但 Clash Verge Rev GUI 又生成了一份覆盖配置。

---

### 原因 2：订阅本身带 DNS

你的订阅配置可能已经包含：

```yaml
dns:
```

然后本地 Override 再进行修改。

最终真正运行的配置不一定等于你看到的某一个文件。

---

### 原因 3：Core 没有重新应用配置

有时候配置文件已经修改：

```text
文件变了
```

但运行中的 Core：

```text
还没有重新加载
```

---

### 原因 4：系统 DNS 没有改变

Mihomo DNS 正常：

```text
127.0.0.1
```

但系统应用仍然使用：

```text
192.168.1.1
```

---

### 原因 5：应用自己有 DNS

部分软件会：

* 自带 DNS；
* 使用 DoH；
* 使用自己的网络栈；
* 忽略系统代理；
* 自己管理解析。

这种情况下，仅仅修改系统 DNS 未必能够影响它。

---

# 三十九、DNS 配置后网页打不开，应该先查什么？

不要马上改十个字段。

建议：

```text
① 关闭复杂 DNS Policy
② 保留一个基础 nameserver
③ 测试普通域名
④ 测试代理域名
⑤ 测试国内域名
⑥ 再逐步增加 Policy
```

例如先使用：

```yaml
dns:
  enable: true

  nameserver:
    - 223.5.5.5
```

确认基础 DNS 工作。

再加入：

```yaml
fallback:
```

然后：

```yaml
nameserver-policy:
```

最后再加入：

```text
Fake-IP
TUN
代理节点 DNS
```

这种方式叫：

> **逐层增加复杂度。**

比一次复制几百行配置更容易找到问题。

---

# 四十、一个非常实用的 DNS 最小测试配置

如果你正在排查 DNS，而不是追求最终配置，可以先建立一个简单版本：

```yaml
dns:
  enable: true

  cache-algorithm: arc

  ipv6: false

  default-nameserver:
    - 223.5.5.5

  nameserver:
    - https://doh.pub/dns-query

  enhanced-mode: fake-ip

  fake-ip-range: 198.18.0.1/16

  fake-ip-filter-mode: blacklist

  fake-ip-filter:
    - '*.lan'
    - '*.local'

  proxy-server-nameserver:
    - https://doh.pub/dns-query
```

这份配置的价值不是“万能”。

它的价值是：

> **变量少，容易测试。**

先确认：

```text
DNS 正常
↓
Fake-IP 正常
↓
节点域名正常
↓
TUN 正常
```

再增加：

```text
Policy
Fallback
Direct DNS
高级规则
```

---

# 四十一、为什么不建议一开始就使用极其复杂的 DNS？

例如一开始就配置：

```yaml
dns:
  nameserver:
  fallback:
  nameserver-policy:
  proxy-server-nameserver:
  proxy-server-nameserver-policy:
  direct-nameserver:
  direct-nameserver-follow-policy:
  fallback-filter:
  fake-ip-filter:
  ...
```

如果最终出现：

```text
某个网站打不开
```

你甚至不知道是：

```text
nameserver
```

还是：

```text
fallback
```

还是：

```text
policy
```

还是：

```text
fake-ip
```

导致的。

因此实际维护时：

> **能用简单配置解决的问题，不要为了“看起来专业”增加复杂度。**

---

# 四十二、DNS 速度到底怎么测试？

不要只看：

```text
Ping DNS Server
```

因为：

```text
Ping
```

测试的是 ICMP。

DNS 测试应该关注：

```text
DNS Query
```

例如：

```bash
nslookup example.com
```

或者：

```bash
dig example.com
```

测试多个 DNS。

重点观察：

```text
Query time
```

以及：

```text
Answer
```

但还要注意：

> DNS 查询快，不代表最终网页一定快。

因为网页访问还有：

```text
TCP
TLS
HTTP
CDN
代理节点
```

等环节。

---

# 四十三、为什么 DNS 只快 10ms，网页却没有明显变化？

假设：

```text
DNS A：20ms
DNS B：50ms
```

你可能认为：

```text
A 一定更快
```

但整个网页请求可能是：

```text
DNS：20ms
TCP：100ms
TLS：150ms
服务器：200ms
```

DNS 只占其中很小一部分。

因此：

> **不要为了 20～30ms 的 DNS 差异，牺牲稳定性和正确性。**

尤其是代理网络。

真正影响体验的往往是：

```text
DNS 稳定
+
节点稳定
+
规则正确
+
连接复用
+
CDN
```

---

# 四十四、DNS 缓存为什么重要？

Mihomo 支持 DNS Cache。

例如：

```yaml
cache-algorithm: arc
```

官方文档列出了 `lru` 和 `arc` 两种缓存算法。

缓存的意义很简单：

```text
第一次：
example.com
↓
DNS 查询

后续：
example.com
↓
Cache
```

这样可以减少重复查询。

不过：

> DNS Cache 不是越大越好，也不是出现 DNS 问题后就应该不停清缓存。

如果缓存中的结果本身没有问题，缓存实际上是在减少无意义的重复请求。

---

# 四十五、什么时候应该考虑清 DNS Cache？

比较典型的场景：

```text
网站刚更换 IP
```

或者：

```text
DNS 记录刚修改
```

或者：

```text
解析结果明显异常
```

或者：

```text
服务商刚切换服务器
```

这时候旧缓存可能让你继续看到旧结果。

但如果每次遇到网络问题都：

```text
清缓存
重启 Clash
重启电脑
```

却不判断根因，也没有太大意义。

---

# 四十六、IPv6 要不要关闭？

这是一个非常容易争论的问题。

不要简单地说：

> “IPv6 一定要关闭。”

也不要说：

> “IPv6 一定要打开。”

正确答案取决于：

```text
你的网络
+
节点
+
DNS
+
TUN
+
IPv6 路由
```

如果 IPv6：

```text
稳定
```

并且整个代理链路支持良好，可以保留。

如果出现：

```text
AAAA 解析成功
↓
应用优先 IPv6
↓
IPv6 路由不可用
↓
连接超时
```

那么关闭 IPv6 或限制 AAAA 查询，可能成为排障手段。

Mihomo DNS 本身提供 `ipv6` 等相关控制项，也提供禁用 IPv4 / IPv6 查询类型的高级参数。

---

# 四十七、为什么“DNS 正常，但网站还是打不开”？

这非常常见。

因为：

```text
DNS 正常
```

只意味着：

```text
域名 → IP
```

这一步成功。

后面还有：

```text
IP
↓
TCP / UDP
↓
TLS
↓
HTTP
```

例如：

```text
DNS：成功
TCP：失败
```

你仍然打不开。

所以：

> **不要把所有网络问题都归结为 DNS。**

如果：

```text
nslookup 正常
```

但：

```text
curl https://example.com
```

失败，

应该继续查：

* 节点；
* 路由；
* TLS；
* 代理协议；
* 防火墙；
* MTU；
* TUN；
* UDP。

---

# 四十八、DNS 正常但代理节点无法连接怎么办？

首先测试节点服务器域名。

例如：

```text
proxy.example.com
```

检查：

```text
DNS 能否解析
```

然后检查：

```text
proxy-server-nameserver
```

再检查：

```text
节点端口
协议
TLS
SNI
```

如果是 Hysteria2：

[[Hysteria2-UDP-Diagnostics]]

如果是 Reality：

[[Reality-Configuration-Tutorial]]

如果只是节点测速异常：

[[Proxy-Node-Latency-Test]]

---

# 四十九、DNS 与 Reality / TLS 有什么关系？

Reality、TLS 节点通常需要连接：

```text
server
```

而这个 server 可能是：

```text
domain
```

例如：

```yaml
server: example.com
```

那么首先还是需要：

```text
example.com
↓
IP
```

所以：

```text
DNS
```

异常可能最终表现成：

```text
Reality 节点连接失败
```

但不要因此认为：

> “Reality 配置错了。”

应该先验证：

```text
节点域名是否能正常解析
```

---

# 五十、DNS 与订阅更新也有关系

这一点经常被忽略。

订阅本身就是一个 URL：

```text
https://sub.example.com/xxx
```

客户端更新订阅时：

```text
sub.example.com
↓
DNS
↓
服务器
↓
HTTP
↓
订阅内容
```

如果 DNS 出问题，最终用户看到的可能只是：

```text
订阅更新失败
```

因此如果你刚好在排查：

[[Subscription-Parsing-Error]]

也应该考虑：

```text
DNS
```

尤其是：

```text
error sending request for url
```

这一类网络请求错误。

---

# 五十一、DNS 与 Fake-IP 的关系

可以把它理解成：

```text
传统模式：

Domain
 ↓
Real IP
 ↓
Connection
```

Fake-IP：

```text
Domain
 ↓
Fake IP
 ↓
Mihomo
 ↓
根据域名映射
 ↓
Proxy / Direct
```

Fake-IP 的价值不仅是“换一个 IP”。

真正重要的是：

> **保留域名信息，让 Mihomo 在后续流量处理中仍然能够知道原始访问目标。**

这对于规则分流非常重要。

---

# 五十二、Fake-IP 为什么有时候会导致兼容性问题？

因为并不是所有应用都喜欢：

```text
198.18.x.x
```

这样的虚拟地址。

一些软件可能：

* 自己检查 IP；
* 进行特殊 DNS 行为；
* 使用 UDP；
* 使用自定义网络协议；
* 缓存真实 IP；
* 不遵守系统 DNS；
* 自带 DoH。

于是可能出现：

```text
浏览器正常
某个应用异常
```

这时候不要立即关闭整个 DNS。

可以先定位：

```text
具体域名
具体应用
```

然后考虑：

```text
fake-ip-filter
```

---

# 五十三、不要把所有应用都加入 Fake-IP 排除

例如有人遇到一个应用异常：

```text
App A
```

然后直接：

```yaml
fake-ip-filter:
  - "*"
```

这样确实可能“恢复正常”。

但代价是：

> Fake-IP 基本失去了意义。

正确方法是：

```text
App A
↓
找到实际域名
↓
加入最小范围的 filter
↓
重新测试
```

这是配置长期可维护性的关键。

---

# 五十四、DNS 与局域网的特殊处理

家庭网络里经常存在：

```text
192.168.1.1
192.168.1.10
192.168.1.100
```

以及：

```text
router.lan
nas.local
printer.local
```

这些资源不应该简单套用公网 DNS。

比较合理的架构是：

```text
公网域名
↓
公网 DNS

局域网域名
↓
路由器 / 内网 DNS

公司域名
↓
公司 DNS
```

这也是 `nameserver-policy` 很有价值的原因。

---

# 五十五、企业内网应该怎么设计 DNS？

如果有：

```text
internal.example.com
```

可以指定：

```yaml
nameserver-policy:
  "+.internal.example.com":
    - 10.0.0.53
```

这样：

```text
internal.example.com
```

走：

```text
10.0.0.53
```

而其他域名继续使用公网 DNS。

这比把：

```text
10.0.0.53
```

作为所有域名的默认 DNS 更合理。

---

# 五十六、DNS 与代理节点域名应该分开考虑

一个比较清晰的结构：

```text
普通域名
↓
nameserver-policy
↓
nameserver / fallback

代理节点域名
↓
proxy-server-nameserver

DIRECT 域名
↓
direct-nameserver
```

这三个概念分开以后，很多复杂问题都会变得容易理解。

---

# 五十七、DNS 配置中的一个常见错误：服务器写成域名却没有考虑启动依赖

例如：

```yaml
nameserver:
  - https://dns.example.com/dns-query
```

而：

```text
dns.example.com
```

又需要通过一个不稳定的 DNS 才能解析。

最终：

```text
启动
↓
解析 DNS Server
↓
失败
↓
DNS 服务不可用
```

所以基础 DNS 要尽量：

```text
稳定
简单
可直达
```

不要给 DNS 本身制造过多依赖。

---

# 五十八、DNS 配置与 TUN 的组合建议

如果你的目标是：

```text
TUN
+
Fake-IP
+
Rule
```

那么建议先把这四件事情单独确认：

```text
① Mihomo DNS 正常
② Fake-IP 正常
③ 系统 DNS 接管正常
④ TUN 路由正常
```

不要一次修改：

```text
DNS
TUN
Rule
Proxy Group
```

然后发现：

```text
网页打不开
```

却不知道到底是哪一层造成的。

如果 TUN 本身有问题，可以继续：

[[Enable-TUN-Mode]]

以及：

[[TUN-Mode-Not-Working]]

---

# 五十九、macOS 用户尤其要注意系统 DNS 接管

macOS 的 DNS 和网络服务管理方式与 Windows 不完全一样。

如果你发现：

```text
Mihomo DNS 查询正常
```

但：

```text
普通应用仍然使用路由器 DNS
```

不要直接认定：

> “Fake-IP 坏了。”

当前 Clash Verge Rev 上游就存在 macOS TUN + Fake-IP + 系统 DNS 未正确接管的实际 Issue。该问题涉及特定版本和环境，目前应当结合自己的版本验证，不能简单套用为所有 macOS 用户的通用结论。

因此 macOS 排查时建议分别测试：

```bash
scutil --dns
```

以及：

```bash
dig example.com
```

如果你知道 Mihomo 本地 DNS 监听地址，还可以直接查询对应监听端口。

---

# 六十、Windows 用户的 DNS 排查思路

Windows 可以先看：

```powershell
ipconfig /all
```

确认：

```text
DNS Servers
```

然后：

```powershell
nslookup example.com
```

如果使用 TUN，再检查 Clash Verge Rev 当前运行状态。

重点不是单纯看：

```text
DNS Server = 8.8.8.8
```

而是确认：

> **实际发出的 DNS 查询到底经过了谁。**

---

# 六十一、Linux 用户可以检查什么？

可以使用：

```bash
resolvectl status
```

查看当前系统 DNS。

再测试：

```bash
resolvectl query example.com
```

或者：

```bash
dig example.com
```

如果使用 systemd-resolved，还要特别注意：

```text
127.0.0.53
```

这并不一定意味着真正的上游 DNS 就是：

```text
127.0.0.53
```

它可能只是本地 stub resolver。

所以继续往上追：

```text
stub
↓
systemd-resolved
↓
upstream DNS
```

才能知道真正的解析路径。

---

# 六十二、如何判断 DNS 是否泄漏？

不要只依赖所谓：

> “DNS Leak Test 网站”。

更可靠的方法是从自己的配置和实际查询路径入手。

例如：

```text
应用
↓
DNS Query
↓
Mihomo
↓
指定 DNS
```

检查：

```text
系统 DNS
```

是否仍然出现大量查询。

尤其是在：

```text
TUN
Fake-IP
```

环境下。

---

# 六十三、DNS 泄漏最容易出现在什么地方？

### 情况 1：TUN 没有正确接管

```text
应用
↓
系统 DNS
```

---

### 情况 2：某个应用自带 DoH

```text
应用
↓
自己的 HTTPS DNS
```

---

### 情况 3：浏览器开启 Secure DNS

例如浏览器自己管理：

```text
DoH
```

那么系统 DNS 配置并不一定能控制浏览器的所有解析。

---

### 情况 4：系统服务自己解析

某些系统组件不完全遵循普通应用的代理路径。

---

# 六十四、浏览器 DoH 会不会影响 Clash Verge Rev？

会。

如果浏览器自己直接连接：

```text
https://dns.example.com/dns-query
```

那么：

```text
浏览器
↓
DoH
```

可能绕开你原本设计的：

```text
Mihomo DNS
```

这就是为什么：

> DNS 配置不仅要看 Clash Verge Rev，也要看应用本身。

---

# 六十五、为什么“浏览器能打开，命令行打不开”？

因为两个程序可能使用不同的：

```text
代理
DNS
IPv4/IPv6
TLS
网络栈
```

例如：

```text
Chrome
↓
代理
↓
Mihomo

curl
↓
系统网络
↓
系统 DNS
```

于是：

```text
Chrome ✅
curl ❌
```

并不矛盾。

---

# 六十六、为什么“命令行正常，浏览器打不开”？

反过来也一样。

如果 Chrome 自带：

```text
Secure DNS
```

而系统 / curl 使用：

```text
Mihomo DNS
```

那么二者可能获得不同结果。

所以 DNS 故障排查时最好：

> **用至少两个不同客户端验证。**

例如：

```text
浏览器
+
nslookup / dig
```

---

# 六十七、DNS 配置为什么会影响启动速度？

如果启动阶段需要大量解析：

```text
订阅
Provider
Rule Provider
节点域名
DNS Server
```

那么 DNS 本身就会成为启动链路的一部分。

尤其是：

```text
大量 Provider
+
大量域名
+
复杂 DNS Policy
```

会让启动过程更加复杂。

如果你发现：

```text
Clash Verge Rev 启动越来越慢
```

可以结合：

[[Clash-Verge-Rev-Startup-Optimization]]

检查 DNS、Provider 和配置规模。

---

# 六十八、DNS 配置为什么会影响内存？

DNS 本身不是“配置越多内存一定越高”。

但以下因素可能增加运行时状态：

```text
大量 DNS 查询
大量缓存
大量域名
Fake-IP 映射
复杂 Rule Provider
大量 Provider
```

所以如果你正在处理：

```text
Clash Verge Rev Memory Usage
```

可以结合：

[[Memory-Usage-Optimization]]

从运行时间、节点数量、Provider、规则和 DNS 状态一起观察。

不要简单认为：

> “Fake-IP 一开，内存就一定爆。”

---

# 六十九、DNS 配置为什么会影响规则命中？

这是一个非常容易被忽略的小细节。

某些规则依赖：

```text
DOMAIN
DOMAIN-SUFFIX
GEOSITE
GEOIP
```

如果 DNS 行为发生变化，后续连接的目标 IP、域名信息和处理方式也可能变化。

特别是：

```text
Fake-IP
```

模式下，Mihomo 保留域名与 Fake-IP 的映射关系。

所以 DNS 和 Rule 是互相影响的。

这也是为什么：

```text
DNS
Rule
TUN
Fake-IP
```

最好作为一个整体理解。

---

# 七十、一个比较完整的 DNS 配置模板

下面给出一个偏向“结构清晰”的模板。

不要直接把它当成所有环境的最终答案。

```yaml
dns:
  enable: true

  cache-algorithm: arc

  prefer-h3: false

  use-hosts: true

  use-system-hosts: true

  respect-rules: false

  listen: 0.0.0.0:1053

  ipv6: false

  default-nameserver:
    - 223.5.5.5

  enhanced-mode: fake-ip

  fake-ip-range: 198.18.0.1/16

  fake-ip-filter-mode: blacklist

  fake-ip-filter:
    - '*.lan'
    - '*.local'

  nameserver:
    - https://doh.pub/dns-query
    - https://dns.alidns.com/dns-query

  fallback:
    - tls://1.1.1.1
    - tls://8.8.8.8

  proxy-server-nameserver:
    - https://doh.pub/dns-query

  direct-nameserver:
    - system

  direct-nameserver-follow-policy: false

  nameserver-policy:
    '+.lan':
      - system
```

这个模板体现的是：

```text
默认 DNS
+
加密 DNS
+
Fallback
+
节点 DNS
+
DIRECT DNS
+
Fake-IP
+
局域网排除
+
Policy
```

而不是单纯堆 DNS 地址。

---

# 七十一、不要盲目复制网上的“神配置”

网上很容易找到：

```yaml
dns:
  enable: true
  ipv6: false
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  nameserver:
    - ...
  fallback:
    - ...
  fallback-filter:
    ...
```

复制以后可能：

```text
A 用户正常
B 用户变慢
C 用户打不开局域网
D 用户 TUN 异常
E 用户订阅更新失败
```

原因是：

```text
网络环境不同
```

DNS 配置没有真正意义上的：

> “全球通用最佳答案”。

更应该关注：

```text
你的网络
你的节点
你的系统
你的用途
你的应用
你的规则
```

---

# 七十二、DNS 排障：第一步永远是简化

如果当前配置非常复杂：

```text
nameserver-policy：几十条
fallback：十几个
fake-ip-filter：上百条
```

不要继续加。

反而应该：

```text
删到最小
↓
测试
↓
逐步恢复
```

例如：

```yaml
dns:
  enable: true

  nameserver:
    - 223.5.5.5
```

如果正常：

```text
加入 DoH
```

再正常：

```text
加入 fallback
```

再正常：

```text
加入 Policy
```

最后：

```text
Fake-IP / TUN
```

这就是最实用的二分排查思路。

---

# 七十三、DNS 故障排查实验一：只测试解析

先不要开复杂代理。

测试：

```bash
nslookup example.com
```

或者：

```bash
dig example.com
```

观察：

```text
是否返回 IP
响应时间
返回地址
```

如果这里已经失败：

> 先解决 DNS。

---

# 七十四、DNS 故障排查实验二：测试指定 DNS

例如：

```bash
nslookup example.com 223.5.5.5
```

再测试另一 DNS。

对比：

```text
成功率
响应时间
返回结果
```

这样比“我感觉这个 DNS 快”可靠得多。

---

# 七十五、DNS 故障排查实验三：测试 HTTPS

如果 DNS 正常，再：

```bash
curl -I https://example.com
```

如果：

```text
DNS ✅
HTTPS ❌
```

说明问题已经进入：

```text
TCP
TLS
Proxy
```

不要继续修改 DNS。

---

# 七十六、DNS 故障排查实验四：测试代理节点

如果：

```text
普通域名正常
```

但是：

```text
所有代理节点失败
```

检查：

```yaml
proxy-server-nameserver:
```

以及节点：

```text
server
port
TLS
SNI
```

这一步可以有效区分：

```text
普通 DNS
```

和：

```text
代理节点 DNS
```

---

# 七十七、DNS 故障排查实验五：测试 TUN

如果：

```text
浏览器代理正常
```

但：

```text
其他应用失败
```

检查：

```text
TUN
DNS 接管
Fake-IP
系统 DNS
```

如果关闭 TUN 后：

```text
应用恢复
```

说明应该重点调查：

```text
TUN + DNS
```

而不是普通代理配置。

---

# 七十八、DNS 故障排查实验六：测试 Fake-IP

如果：

```text
Fake-IP 开启
↓
某应用异常
```

可以暂时切换：

```text
Redir-Host
```

进行 A/B Test。

如果：

```text
Fake-IP ❌
Redir-Host ✅
```

那么问题范围就已经明显缩小到：

```text
Fake-IP 兼容性
DNS 接管
应用自身 DNS 行为
```

关于两种增强模式的具体差异，可以继续阅读：

[[Fake-IP-vs-Redir-Host]]

---

# 七十九、DNS 故障排查实验七：逐个关闭高级功能

如果问题依然存在，可以按照：

```text
关闭 nameserver-policy
↓
测试

关闭 fallback
↓
测试

关闭 Fake-IP
↓
测试

关闭 TUN
↓
测试
```

而不是全部关闭。

每次只改一个变量。

这样最终才能回答：

> **到底是哪一项导致问题？**

---

# 八十、DNS 常见症状与对应方向

| 症状             | 优先检查                       |
| -------------- | -------------------------- |
| 所有网站打不开        | DNS 基础配置                   |
| 国内网站慢          | nameserver / Policy        |
| 国外网站打不开        | fallback / 加密 DNS / 代理     |
| 节点全部超时         | proxy-server-nameserver    |
| DIRECT 网站异常    | direct-nameserver          |
| 局域网打不开         | fake-ip-filter / Hosts     |
| TUN 下应用异常      | DNS 接管 / Fake-IP           |
| 浏览器正常，App 异常   | App 自带 DNS / TUN           |
| IPv6 网站异常      | ipv6 / AAAA                |
| DNS 偶尔超时       | DNS 服务质量 / 网络              |
| DNS 修改后不生效     | GUI Override / Core reload |
| 订阅更新失败         | DNS / HTTPS / URL          |
| Fake-IP 下某应用异常 | fake-ip-filter             |
| 开启 DNS 后系统网络异常 | 系统 DNS 覆写 / TUN            |
| 网站 IP 看起来不对    | CDN / GeoDNS / fallback    |

---

# 八十一、DNS 配置的几个“不要”

## 不要 1：DNS 越多越好

```text
10 个 DNS
```

不等于：

```text
10 倍稳定
```

---

## 不要 2：看到慢就疯狂换 DNS

先确认慢在哪里：

```text
DNS
TCP
TLS
代理节点
服务器
```

---

## 不要 3：所有域名都走海外 DNS

国内服务不一定因此更快。

---

## 不要 4：所有域名都走国内 DNS

海外域名可能出现：

```text
错误
超时
不理想的结果
```

---

## 不要 5：Fake-IP Filter 写成 `*`

除非你明确知道自己为什么这么做。

---

## 不要 6：复制几十个 fallback-filter

先理解每条规则到底解决什么。

---

## 不要 7：修改 DNS 后不重载配置

文件改了：

```text
≠
运行中的 Core 已经使用新配置
```

---

## 不要 8：把 DNS 问题和节点问题混为一谈

DNS 正常：

```text
≠
节点一定正常
```

---

# 八十二、一个更适合长期维护的 DNS 架构

如果是个人电脑，我更推荐：

```text
                    Mihomo DNS
                         │
              ┌──────────┼──────────┐
              │          │          │
           普通域名    节点域名    DIRECT
              │          │          │
       nameserver    proxy-server   direct
              │      nameserver     nameserver
              │          │          │
              └────── Policy ──────┘
                         │
                    Fake-IP / Host
                         │
                       TUN
```

核心思想不是配置越来越复杂。

而是：

> **每一种 DNS 请求都有明确的归属。**

---

# 八十三、如果你的配置越来越复杂怎么办？

可以把配置拆成几个逻辑区域：

```yaml
dns:
  # 基础
  enable: true

  # 缓存
  cache-algorithm: arc

  # IPv6
  ipv6: false

  # Fake-IP
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16

  # 基础 DNS
  default-nameserver:
    - 223.5.5.5

  nameserver:
    - https://doh.pub/dns-query

  # Fallback
  fallback:
    - tls://1.1.1.1

  # 节点
  proxy-server-nameserver:
    - https://doh.pub/dns-query

  # DIRECT
  direct-nameserver:
    - system

  # Policy
  nameserver-policy:
    ...
```

这样以后出了问题：

```text
DNS
```

你可以直接从五个区域定位，而不是面对一整块混乱 YAML。

---

# 八十四、DNS 和配置覆盖的关系

Clash Verge Rev 实际使用的配置可能来自：

```text
订阅配置
+
本地配置
+
Merge
+
Script
+
GUI Override
```

所以如果你发现：

```text
我修改了 dns:
```

但运行结果没变化，

首先不要怀疑 Mihomo。

先确认：

> **最终运行配置到底是哪一份。**

尤其是订阅配置。

如果订阅本身带：

```yaml
dns:
```

本地配置可能并不是最终结果。

这也是为什么理解：

[[Clash-Verge-Rev-Configuration]]

非常重要。

---

# 八十五、为什么 DNS 问题经常“重启以后突然好了”？

因为重启可能同时清理了：

```text
DNS Cache
Fake-IP Mapping
Core Runtime
Network Connection
```

所以：

```text
重启后正常
```

只能说明：

> 某些运行时状态被重置后恢复了。

不能直接证明：

> “DNS 配置本身没有问题。”

如果问题经常复发，就应该继续找：

```text
缓存
Provider
Fake-IP
系统 DNS
TUN
网络
```

真正原因。

---

# 八十六、DNS 配置的最佳实践

如果你希望配置长期稳定，我更建议遵循下面几条。

### 1. DNS 数量控制在合理范围

不要为了“看起来完整”添加十几个。

### 2. 基础 DNS 与高级 DNS 分开

```text
default-nameserver
```

负责基础解析。

```text
nameserver
```

负责普通域名。

### 3. 节点 DNS 单独考虑

```text
proxy-server-nameserver
```

### 4. DIRECT 单独考虑

```text
direct-nameserver
```

### 5. Policy 只解决真正需要分流的域名

不要写成巨型黑名单。

### 6. Fake-IP Filter 从最小范围开始

遇到兼容性问题再加。

### 7. TUN 开启后重新测试 DNS

因为网络路径已经发生变化。

### 8. 修改一次只测试一个变量

这样最容易找到问题。

---

# 八十七、推荐的排障顺序

如果你的 DNS 已经乱了，我建议不要继续往里面堆配置。

直接重新建立一个测试基线：

```text
第一阶段
↓
最简单 nameserver
```

确认：

```text
DNS 正常
```

然后：

```text
第二阶段
↓
DoH / DoT
```

确认：

```text
加密 DNS 正常
```

然后：

```text
第三阶段
↓
fallback
```

确认：

```text
备用解析正常
```

然后：

```text
第四阶段
↓
nameserver-policy
```

确认：

```text
分流正常
```

然后：

```text
第五阶段
↓
Fake-IP
```

确认：

```text
Fake-IP 正常
```

最后：

```text
第六阶段
↓
TUN
```

确认：

```text
系统应用正常
```

如果每一步都正常，那么最终配置出了问题也很好定位。

---

# 八十八、DNS 配置完整检查清单

## 基础配置

* [ ] `dns.enable` 是否开启
* [ ] `nameserver` 是否可访问
* [ ] `default-nameserver` 是否正常
* [ ] DNS Server 本身的域名能否解析
* [ ] DNS 是否存在循环依赖

## 加密 DNS

* [ ] DoH 是否正常
* [ ] DoT 是否正常
* [ ] TLS 证书是否正常
* [ ] 网络是否能够访问 DNS Server
* [ ] 是否真的需要 H3

## Policy

* [ ] `nameserver-policy` 是否有必要
* [ ] 通配符是否正确
* [ ] 是否覆盖了预期域名
* [ ] 是否写得过于复杂

## Proxy

* [ ] `proxy-server-nameserver` 是否配置
* [ ] 节点域名能否解析
* [ ] 是否存在 DNS / Proxy 循环依赖

## DIRECT

* [ ] `direct-nameserver` 是否合理
* [ ] 是否需要 `direct-nameserver-follow-policy`
* [ ] 国内域名是否正常

## Fake-IP

* [ ] `enhanced-mode` 是否符合需求
* [ ] `fake-ip-range` 是否冲突
* [ ] `fake-ip-filter` 是否合理
* [ ] 局域网域名是否排除
* [ ] 特定应用是否需要排除

## TUN

* [ ] TUN 是否正常
* [ ] 系统 DNS 是否被正确接管
* [ ] 普通应用是否使用 Mihomo DNS
* [ ] 是否存在应用自带 DoH

## IPv6

* [ ] IPv6 是否真的可用
* [ ] AAAA 查询是否正常
* [ ] IPv6 路由是否稳定
* [ ] 是否存在 IPv6 优先导致的超时

---

# 八十九、DNS 故障快速判断表

如果只想快速定位，可以直接看下面：

```text
国内网站打不开
→ nameserver / Policy

国外网站打不开
→ fallback / 加密 DNS / 代理

节点全部打不开
→ proxy-server-nameserver

只有 DIRECT 网站异常
→ direct-nameserver

局域网打不开
→ fake-ip-filter / Hosts

TUN 开启后异常
→ DNS 接管 / Fake-IP

浏览器正常，其他程序异常
→ 应用自身 DNS / TUN

IPv6 网站异常
→ ipv6 / AAAA

DNS 修改没有效果
→ GUI Override / 最终配置 / Core reload

订阅更新失败
→ DNS / HTTPS / 订阅服务器

Fake-IP 开启后某应用异常
→ fake-ip-filter

DNS 查询很快但网页很慢
→ 不要继续优化 DNS，检查节点和连接链路
```

---

# 九十、最后：一套真正值得长期维护的 DNS 思路

如果你只想记住这一篇 Guide 的核心，不需要记住所有 YAML 字段。

记住下面这个模型就够了：

```text
                    DNS Request
                         │
                         ▼
                  ┌─────────────┐
                  │ Mihomo DNS  │
                  └──────┬──────┘
                         │
              ┌──────────┼──────────┐
              ▼          ▼          ▼
          普通域名     节点域名    DIRECT
              │          │          │
              ▼          ▼          ▼
        nameserver    proxy-server  direct
              │        nameserver   nameserver
              │          │          │
              └──────────┼──────────┘
                         ▼
                  nameserver-policy
                         │
                         ▼
                    Fake-IP / Host
                         │
                         ▼
                       TUN
                         │
                         ▼
                 Proxy / Direct
```

DNS 配置真正难的地方，从来不是：

> “找到一个最快的 DNS。”

而是：

> **让 DNS、规则、代理节点、DIRECT、Fake-IP、TUN 和系统网络之间形成一条没有循环、没有明显旁路、出了问题也容易定位的路径。**

一个稳定的 Clash Verge Rev DNS 配置，应该满足几个条件：

```text
简单
可解释
可测试
可回滚
可维护
```

而不是：

```text
配置很长
DNS 很多
参数很多
看起来很专业
```

如果一个配置你自己都无法解释：

```text
为什么这个域名走这里？
为什么节点域名走那里？
为什么局域网要排除？
为什么这个 DNS 放在 fallback？
为什么 TUN 开启后还需要这一项？
```

那么它就还不是一个真正成熟的配置。

---

# 九十一、相关 Wiki：建议形成 DNS 内容集群

如果正在维护 Clash Verge Rev Wiki，DNS 不建议只放这一篇。

可以围绕不同搜索意图继续建设：

### DNS 基础

* [[DNS-Configuration-Guide]]
* [[DoH-vs-DoT]]
* [[DNS-Performance]]
* [[DNS-Leak-Protection-Setup]]

### Fake-IP

* [[Fake-IP-vs-Redir-Host]]
* [[Fake-IP-Configuration]]
* [[Fake-IP-Filter-Guide]]

### TUN

* [[Enable-TUN-Mode]]
* [[TUN-Mode-Not-Working]]
* [[TUN-DNS-Configuration]]

### 代理与节点

* [[Proxy-Server-Namespace-Resolution]]
* [[Proxy-Node-Latency-Test]]
* [[Nodes-Not-Displayed]]

### 规则

* [[Rule-Based-Proxy-Configuration]]
* [[Rule-Provider-Configuration]]
* [[Proxy-Groups]]

### 配置

* [[Clash-Verge-Rev-Configuration]]
* [[Mihomo-Configuration-Guide]]
* [[Import-Subscription]]
* [[Subscription-Parsing-Error]]

### 性能

* [[DNS-Performance]]
* [[Clash-Verge-Rev-Startup-Optimization]]
* [[Memory-Usage-Optimization]]
* [[Clash-Verge-Rev-Performance-Optimization]]

### 故障排查

* [[Clash-Verge-Rev-Not-Working]]
* [[Troubleshooting]]
* [[FAQ]]

---

# 九十二、最终总结

Clash Verge Rev 的 DNS 配置不要理解成：

```text
找几个 DNS
↓
粘贴进去
↓
结束
```

更合理的理解是：

```text
域名是谁？
↓
应该由谁解析？
↓
DNS 请求从哪里出去？
↓
得到什么结果？
↓
这个结果是否符合预期？
↓
连接最终走 DIRECT 还是 PROXY？
```

如果只是个人日常使用，简单稳定的 DNS 配置通常比一份几百行的“神配置”更容易维护。

如果需要更复杂的网络环境，则可以逐步增加：

```text
DoH / DoT
↓
Fallback
↓
nameserver-policy
↓
proxy-server-nameserver
↓
direct-nameserver
↓
Fake-IP
↓
TUN
```

每增加一层，都应该做一次测试。

这样即使以后出现：

```text
DNS 泄漏
DNS 污染
节点无法连接
TUN 应用异常
Fake-IP 不兼容
订阅更新失败
国内外网站解析异常
```

也能很快判断问题属于：

```text
DNS
网络
规则
代理
TUN
还是应用本身
```

**DNS 配置的最终目标不是让 YAML 看起来复杂，而是让每一次域名解析都走一条你知道、能够验证、出了问题也能定位的路径。**