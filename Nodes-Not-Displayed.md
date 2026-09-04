# Nodes Not Displayed：Clash Verge Rev 节点不显示完整排查指南

> **Guide / Troubleshooting**
>
> 当 Clash Verge Rev 打开以后，发现代理节点列表是空的、只有部分节点、订阅更新后节点消失，或者节点明明已经写进配置文件却没有出现在代理组中，问题不一定出在“节点本身”。
>
> 很多时候，节点已经被下载到了本地，但没有通过配置解析、Provider 加载、代理组引用、过滤条件或者界面展示这一系列环节。
>
> 本文从 Clash Verge Rev + Mihomo 的实际工作流程出发，把“Nodes Not Displayed”拆成多个可以单独验证的小问题，帮助你判断：
>
> * 是订阅没有下载；
> * 是订阅下载了但解析失败；
> * 是 `proxies` 没有加载；
> * 是 `proxy-providers` 没有加载；
> * 是代理组没有引用 Provider；
> * 是 `filter` 把节点过滤掉了；
> * 是 YAML 格式存在问题；
> * 是节点名称导致显示异常；
> * 是 Mihomo 内核没有正确启动；
> * 还是 Clash Verge Rev UI 本身没有刷新。
>
> 最重要的一点：
>
> **“节点不显示”不是一个具体错误，而是一种最终表现。**
>
> 真正排查时，必须先确定节点到底消失在哪一层。

---

# 一、先理解：一个节点为什么“能够显示”？

在 Clash Verge Rev 中看到一个代理节点，并不是简单地：

```text
写进 YAML
↓
出现在界面
```

实际过程通常更接近：

```text
订阅地址 / 本地配置
        ↓
配置文件读取
        ↓
YAML / URI / Base64 解析
        ↓
Proxy Provider
        ↓
生成代理节点
        ↓
过滤节点
        ↓
代理组引用
        ↓
Mihomo 内核加载
        ↓
Clash Verge Rev UI
        ↓
用户看到节点
```

因此：

```text
节点不显示
```

可能发生在任意一个环节。

例如：

```text
订阅下载成功
        ↓
解析失败
        ↓
0 个节点
```

也可能：

```text
订阅下载成功
        ↓
解析成功
        ↓
100 个节点
        ↓
filter 过滤
        ↓
5 个节点
```

甚至：

```text
Provider 中有 50 个节点
        ↓
Proxy Group 没有 use Provider
        ↓
代理组里仍然看不到节点
```

这也是为什么只检查订阅链接，往往解决不了问题。

---

# 二、先判断是哪一种“节点不显示”

遇到问题以后，第一件事不要改配置。

先确认属于下面哪一种。

## 情况 A：所有节点都没有

例如：

```text
Clash Verge Rev
↓
代理页面
↓
空白
```

这通常需要检查：

* 主配置是否加载；
* Mihomo 是否启动；
* Provider 是否成功加载；
* YAML 是否解析成功；
* UI 是否连接到正确的内核。

---

## 情况 B：只有部分节点消失

例如原来：

```text
香港 10
日本 10
美国 10
新加坡 5
```

更新以后变成：

```text
香港 10
日本 10
```

这种情况更值得检查：

* `filter`
* `exclude-filter`
* `exclude-type`
* 订阅内容是否发生变化；
* Provider 更新是否完整；
* 节点类型是否改变。

---

## 情况 C：Provider 中有节点，但代理组没有

这是非常常见的一类。

例如：

```text
Provider
├── HK-01
├── HK-02
├── JP-01
└── US-01
```

但是：

```text
Proxy Group
└── DIRECT
```

那么你当然看不到：

```text
HK-01
HK-02
JP-01
US-01
```

因为：

**Provider 有节点，不代表代理组自动拥有这些节点。**

---

## 情况 D：配置文件里有节点，但 UI 没有

例如配置中明确存在：

```yaml
proxies:
  - name: "Node-A"
    type: ss
    server: example.com
    port: 443
    cipher: aes-256-gcm
    password: "password"
```

但 Clash Verge Rev 界面没有：

```text
Node-A
```

这时候应该检查：

* 当前使用的配置文件；
* 当前运行的 Mihomo 配置；
* 配置是否重新加载；
* 代理组是否引用这个节点；
* UI 是否连接到正确的内核实例。

---

# 三、第一步：确认 Clash Verge Rev 当前加载的是哪份配置

这是最容易被忽略的问题。

很多用户修改：

```text
config.yaml
```

然后打开 Clash Verge Rev。

但是软件实际运行的可能是另一份配置。

于是出现：

```text
你修改的配置
        ↓
Node-A
        ↓
Clash Verge Rev
        ↓
看不到
```

你以为：

> Clash Verge Rev 没有读取配置。

实际上可能只是：

> 你修改的不是当前正在运行的配置。

所以排查第一原则是：

**先确认“编辑的配置”和“运行的配置”是同一个。**

---

# 四、第二步：确认 Mihomo 内核是否正常启动

Clash Verge Rev 的界面只是用户看到的部分。

真正负责解析配置、创建代理、建立连接的是后面的内核。

因此：

```text
UI 正常
```

不代表：

```text
Mihomo 正常
```

如果内核启动失败：

```text
Clash Verge Rev
√

Mihomo
×
```

那么节点列表自然可能无法正常出现。

可以重点查看：

```text
启动日志
配置加载日志
内核错误日志
```

特别注意：

```text
error
failed
invalid
parse
provider
proxy
yaml
```

这些关键词。

---

# 五、第三步：检查 YAML 是否真的有效

YAML 是 Clash 配置中非常重要的一部分。

例如：

```yaml
proxies:
  - name: "Node-A"
    type: ss
    server: example.com
    port: 443
```

看起来非常简单。

但只要缩进错误：

```yaml
proxies:
- name: "Node-A"
type: ss
server: example.com
port: 443
```

就可能造成解析问题。

---

# 六、YAML 缩进是节点消失的高频原因

例如正确结构：

```yaml
proxies:
  - name: "Node-A"
    type: ss
    server: example.com
    port: 443
```

注意：

```text
proxies
  ↓
- name
  ↓
type
server
port
```

层级必须保持一致。

不要混入：

```text
Tab
```

和：

```text
Spaces
```

尤其是从不同编辑器复制配置时。

---

# 七、节点名称也要注意

例如：

```yaml
- name: "香港节点 01"
```

一般没有问题。

但如果节点名称来自订阅：

```text
🇭🇰 香港｜IEPL｜01
🔥 香港高速专线
【推荐】香港-01
```

可能包含：

* Emoji；
* 全角符号；
* 特殊括号；
* 斜杠；
* 冒号；
* 引号；
* 换行；
* 不可见字符。

如果出现：

```text
只有某几个节点不显示
```

不要只看节点服务器参数。

也应该看看：

**节点名称本身是否被正确解析。**

---

# 八、不要把节点名称和代理组名称混淆

例如：

```yaml
proxies:
  - name: "HK-01"
```

代理组：

```yaml
proxy-groups:
  - name: "Proxy"
    type: select
    proxies:
      - "HK-01"
```

这里：

```text
HK-01
```

是节点。

而：

```text
Proxy
```

是代理组。

如果写成：

```yaml
proxy-groups:
  - name: "Proxy"
    type: select
    proxies:
      - "HK-02"
```

但是实际节点叫：

```text
HK-01
```

那么代理组自然找不到：

```text
HK-02
```

---

# 九、Provider 是“节点不显示”问题的重点

现代 Clash / Mihomo 配置中，很多用户并不会直接把几十、几百个节点全部写进：

```yaml
proxies:
```

而是使用：

```yaml
proxy-providers:
```

例如：

```yaml
proxy-providers:
  provider1:
    type: http
    url: "https://example.com/subscription"
    interval: 3600
    path: ./provider1.yaml
```

Mihomo 官方文档对 Proxy Providers 提供了 `http`、`file`、`inline` 等类型，并支持更新间隔、健康检查、过滤等配置。

这意味着：

```text
主配置
↓
Provider
↓
订阅文件
↓
节点
```

只要 Provider 这一层出问题：

```text
主配置
√

节点
×
```

---

# 十、Provider 有配置，不代表 Provider 一定成功

例如：

```yaml
proxy-providers:
  my-provider:
    type: http
    url: "https://example.com/sub.yaml"
    path: ./providers/my-provider.yaml
```

这里只是告诉 Mihomo：

> 去哪里获取节点。

不代表：

```text
URL 一定可访问
```

也不代表：

```text
返回内容一定正确
```

更不代表：

```text
返回内容一定是 Mihomo 可以解析的格式
```

所以需要分成三步检查：

```text
URL 是否能访问？
        ↓
返回的是什么？
        ↓
返回内容能不能解析？
```

---

# 十一、订阅地址能打开，不代表它就是正确的节点文件

这是一个很容易误判的地方。

浏览器打开：

```text
https://example.com/subscription
```

看到：

```text
一大串字符
```

并不能说明：

```text
Clash Verge Rev
```

一定能解析。

订阅可能返回：

```text
YAML
```

也可能：

```text
Base64
```

还可能：

```text
URI 列表
```

甚至：

```text
HTML 错误页面
```

Mihomo 的 Provider 内容本身支持 YAML、URI 和 Base64 等形式，但具体格式必须与 Provider 内容相匹配。

---

# 十二、如何判断订阅返回的是错误页面？

这是排查订阅非常实用的小技巧。

如果你打开订阅地址后看到：

```html
<!DOCTYPE html>
<html>
<head>
```

或者：

```text
403 Forbidden
```

或者：

```text
Access Denied
```

或者：

```text
Cloudflare
```

那么它很可能根本不是节点订阅内容。

你真正需要的是：

```text
Proxy Provider Content
```

而不是：

```text
网站错误页面
```

---

# 十三、Provider 更新失败时先不要删除缓存

假设：

```text
Provider
↓
昨天正常
今天更新失败
```

很多人第一反应是：

> 删除 provider 文件。

其实不一定需要。

因为 Provider 往往会使用本地文件保存已经获取过的内容。

如果最新订阅请求失败：

```text
Online Provider
×
```

本地缓存：

```text
Old Provider
√
```

有时候旧节点仍然可以继续使用。

所以排障时建议：

**先保留缓存文件。**

这样可以帮助判断：

```text
是下载失败
```

还是：

```text
是节点解析失败
```

---

# 十四、检查 Provider 的 `path`

例如：

```yaml
proxy-providers:
  provider1:
    type: http
    url: "https://example.com/sub"
    path: ./providers/provider1.yaml
```

这里：

```text
path
```

不是订阅地址。

它是：

**Provider 本地保存位置。**

最常见的错误之一就是：

```text
url
√

path
错误
```

结果：

```text
Provider
无法正确保存 / 读取
```

不同系统的路径规则也可能不同，因此不要直接复制另一台电脑上的绝对路径。

---

# 十五、相对路径比绝对路径更容易迁移

例如：

```yaml
path: ./providers/provider1.yaml
```

通常比：

```yaml
path: C:\Users\Someone\Desktop\provider1.yaml
```

更适合配置迁移。

尤其是：

```text
Windows
→
另一台 Windows
```

或者：

```text
Windows
→
macOS
```

绝对路径很容易失效。

---

# 十六、Provider 名称也必须唯一

例如：

```yaml
proxy-providers:
  provider1:
```

和：

```yaml
proxy-providers:
  provider1:
```

不能作为两个独立 Provider 使用。

建议采用：

```text
home
work
airport-a
airport-b
backup
```

这样的名称。

避免：

```text
provider1
provider1
```

这种难以维护的命名方式。

---

# 十七、最常见的问题之一：Provider 没有被代理组引用

例如：

```yaml
proxy-providers:
  HongKong:
    type: http
    url: "https://example.com/hk"
```

但是：

```yaml
proxy-groups:
  - name: Proxy
    type: select
    proxies:
      - DIRECT
```

这里：

```text
HongKong
```

虽然存在。

但是：

```text
Proxy
```

并没有使用它。

正确思路可以是：

```yaml
proxy-groups:
  - name: Proxy
    type: select
    use:
      - HongKong
    proxies:
      - DIRECT
```

Mihomo 的代理组支持通过 `use` 引用 Proxy Providers，也支持 `filter` 等字段对 Provider 中的节点进行筛选。

---

# 十八、`use` 和 `proxies` 是两个不同概念

很多人看到：

```yaml
proxies:
```

就认为：

> 所有节点都在这里。

其实不是。

代理组中：

```yaml
proxies:
```

通常用于直接指定代理名称。

而：

```yaml
use:
```

用于引用 Provider。

可以简单记成：

```text
proxies
↓
直接引用已有节点

use
↓
引用 Provider
```

---

# 十九、一个完整的 Provider + Proxy Group 示例

可以先用一个最小结构理解：

```yaml
proxy-providers:
  my-provider:
    type: http
    url: "https://example.com/subscription"
    interval: 3600
    path: ./providers/my-provider.yaml

proxy-groups:
  - name: "Proxy"
    type: select
    use:
      - my-provider
    proxies:
      - DIRECT
```

这里的关系是：

```text
my-provider
      ↓
订阅节点
      ↓
Proxy Group
      ↓
Proxy
```

如果 Provider 正常，但是：

```yaml
use:
```

没有写：

```text
my-provider
```

那么代理组仍然可能没有订阅节点。

---

# 二十、`filter` 可能把你的节点全部过滤掉

这是“节点部分消失”的第一嫌疑之一。

例如：

```yaml
proxy-groups:
  - name: "Hong Kong"
    type: select
    use:
      - my-provider
    filter: "HK|Hong Kong|香港"
```

那么只有名称匹配：

```text
HK
Hong Kong
香港
```

的节点才会进入这个组。

如果 Provider 中实际名称变成：

```text
HKG-01
```

那么：

```text
HK|Hong Kong|香港
```

是否匹配，就需要重新确认。

---

# 二十一、过滤条件为什么特别容易导致“更新后节点消失”？

因为 Provider 的节点名称可能变化。

例如以前：

```text
香港01
香港02
香港03
```

你设置：

```yaml
filter: "香港"
```

一切正常。

后来订阅服务商把名称改成：

```text
HK-01
HK-02
HK-03
```

Provider 仍然正常。

节点也确实下载成功。

但是：

```text
filter
↓
香港
```

一个都匹配不到。

最后表现成：

```text
节点为空
```

这时候重新导入订阅、重新安装 Clash Verge Rev 都没有意义。

真正的问题只是：

**过滤规则已经过时。**

---

# 二十二、`exclude-filter` 也可能造成同样的问题

例如：

```yaml
exclude-filter: "过期|剩余|官网"
```

它会排除名称匹配条件的节点。

如果写得过于宽泛：

```yaml
exclude-filter: "US"
```

那么：

```text
US
USA
US-01
US Premium
```

都有可能被排除。

因此：

**过滤规则越宽泛，误伤节点的概率越高。**

---

# 二十三、不要一开始就使用复杂正则

例如：

```yaml
filter: "^(?=.*HK)(?!.*(测试|过期|官网)).*$"
```

虽然看起来很专业。

但出了问题以后：

```text
到底是哪一段正则导致节点消失？
```

很难判断。

建议先使用：

```yaml
filter: "HK"
```

确认能够显示。

再逐步增加：

```text
香港
HK
Hong Kong
```

最后才考虑复杂正则。

---

# 二十四、`exclude-type` 也会导致节点消失

例如：

```yaml
exclude-type: "ss|vmess"
```

如果你的订阅现在全部变成：

```text
ss
vmess
```

那么：

```text
0 nodes
```

并不奇怪。

Mihomo Provider 支持按照代理类型排除节点，`exclude-type` 使用的是节点配置中的 `type` 字段。

所以：

**不要只看节点名字。**

还应该确认：

```text
type:
```

到底是什么。

---

# 二十五、节点协议变化是一个经常被忽略的问题

例如原来的订阅：

```text
ss
vmess
trojan
```

后来变成：

```text
vless
hysteria2
tuic
```

如果你的过滤规则仍然是：

```yaml
exclude-type: "vless|hysteria2"
```

那么新订阅虽然更新成功：

```text
Provider
√
```

但：

```text
节点
全部被排除
```

最终仍然表现为：

> 节点不显示。

---

# 二十六、不要看到空白列表就立刻重新导入订阅

正确的排查顺序应该是：

```text
订阅是否更新成功？
        ↓
Provider 是否有内容？
        ↓
节点是否解析成功？
        ↓
filter 是否过滤？
        ↓
Proxy Group 是否引用？
        ↓
UI 是否刷新？
```

而不是：

```text
空白
↓
删掉订阅
↓
重新添加
↓
还是空白
↓
重装 Clash Verge Rev
```

后者通常只是在重复操作。

---

# 二十七、如何判断 Provider 本身有没有节点？

如果你能够查看 Provider 内容，可以直接搜索：

```text
proxies:
```

例如：

```yaml
proxies:
  - name: "HK-01"
    type: ss
    server: example.com
```

如果里面存在大量节点：

```text
HK-01
HK-02
JP-01
US-01
```

那么说明：

**Provider 文件本身至少包含节点数据。**

下一步就应该查：

```text
filter
use
proxy-groups
```

而不是继续查订阅下载。

---

# 二十八、Provider 文件有节点，但界面仍然空白怎么办？

按照：

```text
Provider 文件
        ↓
Proxy Group
```

这条链检查。

重点确认：

```yaml
proxy-groups:
  - name: "Proxy"
    type: select
    use:
      - my-provider
```

其中：

```text
my-provider
```

必须与：

```yaml
proxy-providers:
  my-provider:
```

完全一致。

例如：

```yaml
proxy-providers:
  airport:
```

但是：

```yaml
use:
  - Airport
```

这种大小写、拼写差异就应该认真检查。

---

# 二十九、为什么“节点列表有，但代理组没有”？

这是另一种常见现象。

例如：

```text
Proxy Providers
├── HK-01
├── HK-02
├── JP-01
└── US-01
```

但是：

```text
Proxy Group
└── DIRECT
```

说明：

**Provider 工作正常。**

问题发生在：

```text
Provider
↓
Proxy Group
```

这一层。

优先检查：

```text
use
filter
exclude-filter
exclude-type
```

而不是：

```text
Reality
Hysteria2
DNS
TUN
```

---

# 三十、如果只有一个代理组没有节点

例如：

```text
节点选择
√

香港
√

日本
×

美国
√
```

那么大概率不是：

```text
Mihomo 完全没加载
```

而应该检查：

```text
日本代理组
```

自己的：

```text
filter
use
exclude-filter
exclude-type
```

以及 Provider 名称。

---

# 三十一、代理组名称变化也会造成“节点看起来消失”

例如规则写：

```yaml
rules:
  - MATCH,Proxy
```

但是后来把：

```yaml
proxy-groups:
  - name: "Proxy"
```

改成：

```yaml
proxy-groups:
  - name: "🚀 Proxy"
```

那么：

```text
rules
↓
Proxy
```

就已经不是：

```text
🚀 Proxy
```

这类问题通常不会直接让节点消失，但可能造成：

```text
代理组异常
规则无法命中
用户误以为节点不可用
```

所以节点显示问题和 [[Rule-Based-Proxy-Configuration]] 应该分开排查。

---

# 三十二、Emoji 节点名称并不是越多越好

例如：

```text
🇭🇰 香港 🚀 IEPL ⚡ 01
```

虽然视觉上很漂亮。

但如果整个配置都使用：

```text
Emoji
全角字符
特殊符号
```

排查问题时会增加阅读成本。

建议内部维护时保留：

```text
HK-01
HK-02
JP-01
US-01
```

这样的稳定命名。

界面展示再根据需要使用更加友好的名字。

---

# 三十三、节点名称重复会带来什么问题？

例如：

```yaml
proxies:
  - name: "HK"
    type: ss
    server: a.example.com
    port: 443

  - name: "HK"
    type: ss
    server: b.example.com
    port: 443
```

两个节点：

```text
name = HK
```

对于人来说：

> 两个不同服务器。

对于配置系统来说：

> 两个相同名称的对象。

这会给代理组引用、选择和排障带来混乱。

所以建议：

```text
HK-01
HK-02
```

而不是全部叫：

```text
HK
```

---

# 三十四、检查是否存在重复节点名称

如果订阅来自多个 Provider：

```text
Provider A
├── HK-01
├── HK-02

Provider B
├── HK-01
├── HK-02
```

最终合并以后：

```text
HK-01
HK-01
HK-02
HK-02
```

排查时很容易混淆。

建议 Provider 级别做名称前缀：

```text
A-HK-01
A-HK-02

B-HK-01
B-HK-02
```

Mihomo Provider 本身也提供了节点名称覆盖相关能力，例如添加前后缀、替换名称内容等。

---

# 三十五、订阅更新成功但节点数量突然减少

建议记录：

```text
昨天：82
今天：23
```

然后不要直接判断：

> Clash Verge Rev 出问题了。

更应该比较：

```text
订阅源内容
Provider 内容
过滤条件
节点类型
```

可能是：

```text
服务商删除节点
```

也可能是：

```text
订阅返回内容不完整
```

还可能：

```text
filter
```

发生了误匹配。

---

# 三十六、节点数量变化本身并不是错误

订阅节点不是静态数据库。

服务商可能：

* 增加节点；
* 删除节点；
* 修改节点名称；
* 修改协议；
* 修改地区标签；
* 修改节点类型；
* 调整订阅格式。

因此：

```text
昨天 100
今天 90
```

不能单独证明 Clash Verge Rev 有问题。

真正应该问：

> **为什么减少？**

然后从：

```text
Provider
→ Filter
→ Group
```

逐层确认。

---

# 三十七、检查订阅更新是否真的发生

如果配置：

```yaml
interval: 3600
```

通常意味着 Provider 按设定的时间间隔更新。

Mihomo Provider 文档也将 `interval` 定义为 Provider 更新周期，单位为秒。

如果你刚刚修改了订阅内容：

```text
服务器端
↓
更新
```

但客户端还没有触发更新：

```text
客户端
↓
旧 Provider
```

自然看不到新节点。

因此：

**“服务器已经改了”不等于“客户端已经拿到新内容”。**

---

# 三十八、更新失败时注意 HTTP 状态码

如果日志能够看到：

```text
200
```

通常至少说明：

```text
HTTP 请求获得了成功响应
```

而：

```text
301
302
403
404
429
500
502
503
```

则应该进一步判断：

```text
重定向
权限
地址错误
请求频率
服务端异常
```

尤其是：

```text
403
```

和：

```text
429
```

不要一直反复点击更新。

---

# 三十九、为什么反复更新订阅有时候反而不好？

如果服务端对订阅请求有限制：

```text
频繁请求
↓
触发限制
↓
429
```

然后：

```text
继续点击
↓
继续 429
```

这不会解决问题。

更好的做法是：

```text
确认 URL
↓
等待限制恢复
↓
查看 Provider 日志
↓
再测试
```

---

# 四十、检查网络本身是否能访问订阅服务器

如果：

```text
浏览器
√
```

不代表：

```text
Mihomo
√
```

因为两者使用的网络路径、代理设置可能不同。

例如：

```text
浏览器
↓
系统代理
↓
访问订阅
√
```

而：

```text
Mihomo Provider
↓
DIRECT
↓
访问订阅
×
```

于是：

```text
浏览器可以打开订阅
```

但：

```text
Provider 更新失败
```

这种情况非常值得检查。

---

# 四十一、Provider 下载到底走 DIRECT 还是代理？

当订阅服务器本身需要代理才能访问时，Provider 的下载路径就值得关注。

Mihomo Provider 支持指定用于下载 / 更新的代理。

因此要注意：

```text
订阅下载
```

和：

```text
代理节点实际使用
```

并不是完全相同的事情。

如果：

```text
Provider URL
```

只能通过代理访问，而客户端在 Provider 加载阶段没有正确的出站路径，就可能导致：

```text
Provider 更新失败
```

最终：

```text
节点不显示
```

---

# 四十二、节点不显示和节点不能连接是两件事

这一点一定要区分。

### 节点不显示

```text
列表里没有 Node-A
```

应该检查：

```text
配置
Provider
Filter
Proxy Group
UI
```

---

### 节点显示但连接失败

```text
Node-A
√
```

点击以后：

```text
Timeout
```

这时候才应该进入：

```text
服务器
端口
DNS
Reality
Hysteria2
TLS
UDP
```

相关排查。

所以：

**Nodes Not Displayed 不应该和节点连接失败混在一起。**

---

# 四十三、Reality 节点不显示怎么办？

如果你使用的是：

```text
VLESS + Reality
```

先不要直接检查：

```text
Public Key
Short ID
SNI
```

因为这些属于：

**节点连接阶段。**

如果节点根本没有出现在列表中：

优先检查：

```text
VLESS 节点是否成功解析
↓
节点是否被 Filter 排除
↓
Proxy Group 是否引用
```

只有：

```text
Reality 节点已经显示
```

但：

```text
连接失败
```

才进入：

[[Reality Configuration Tutorial]]

---

# 四十四、Hysteria2 节点不显示也一样

如果：

```text
Hysteria2
```

节点根本没有出现在列表里：

先查：

```text
Provider
YAML
节点类型
filter
proxy group
```

不要马上查：

```text
UDP
MTU
QUIC
带宽
```

这些是：

**节点已经成功加载之后的连接问题。**

如果节点显示：

```text
Hysteria2
√
```

但 UDP / QUIC 异常，再进入：

[[Hysteria2 UDP Diagnostics]]

---

# 四十五、一个很实用的判断：先看“节点总数”

排障的时候不要只说：

> 节点没有了。

记录数字。

例如：

```text
Provider:
82 nodes

Proxy Group:
0 nodes
```

那么问题大概率发生在：

```text
Provider
↓
Proxy Group
```

如果：

```text
Provider:
0 nodes
```

则优先检查：

```text
订阅
解析
Provider
```

如果：

```text
Provider:
82
Proxy Group:
82
UI:
0
```

那么就应该重点考虑：

```text
UI
API
内核状态
配置刷新
```

这就是为什么：

**节点数量是一个非常有价值的诊断指标。**

---

# 四十六、推荐建立一个“节点诊断记录”

遇到问题可以记录：

```text
配置名称：
________________

Mihomo 版本：
________________

Clash Verge Rev 版本：
________________

Provider 名称：
________________

Provider 节点数量：
________________

Proxy Group 名称：
________________

Proxy Group 节点数量：
________________

Filter：
________________

Exclude Filter：
________________

Exclude Type：
________________

更新状态：
________________

错误日志：
________________
```

这样比：

> 节点突然没了。

更容易找到真正原因。

---

# 四十七、最小配置测试法

如果当前配置非常复杂：

```text
多个 Provider
+
几十个代理组
+
大量 Rule
+
TUN
+
DNS
+
脚本
```

建议建立一个临时测试配置。

只保留：

```yaml
proxies:
  - name: "Test-Node"
    type: ss
    server: example.com
    port: 443
    cipher: aes-256-gcm
    password: "password"

proxy-groups:
  - name: "Proxy"
    type: select
    proxies:
      - "Test-Node"
      - DIRECT
```

如果：

```text
Test-Node
√
```

说明：

```text
Mihomo
+
Clash Verge Rev
+
基本代理解析
```

至少工作正常。

接下来逐步增加：

```text
Provider
↓
Filter
↓
Rules
↓
DNS
↓
TUN
```

这样很容易找到问题在哪一层。

---

# 四十八、不要一次修改十个地方

例如：

```text
换 Provider
+
换 DNS
+
删 Filter
+
修改 Proxy Group
+
升级 Mihomo
+
重启电脑
```

最后：

```text
节点恢复
```

但你不知道：

> 到底是哪一步修好的？

这对于后续维护非常不利。

更好的方法：

```text
一次只修改一个变量。
```

例如：

### 第一次

只删除：

```text
filter
```

测试。

### 第二次

只修改：

```text
use
```

测试。

### 第三次

只更新：

```text
Provider
```

测试。

这样可以建立因果关系。

---

# 四十九、节点不显示的完整排查树

可以把整个问题简化成下面这棵树：

```text
节点不显示
│
├── 所有节点都没有
│   │
│   ├── Mihomo 是否启动？
│   ├── 当前配置是否正确？
│   ├── YAML 是否解析？
│   └── Provider 是否加载？
│
├── Provider 没有节点
│   │
│   ├── URL 是否可访问？
│   ├── HTTP 状态是否正常？
│   ├── 返回内容是否正确？
│   ├── Provider 格式是否匹配？
│   └── Provider 是否更新成功？
│
├── Provider 有节点
│   │
│   ├── use 是否引用？
│   ├── filter 是否匹配？
│   ├── exclude-filter 是否排除？
│   └── exclude-type 是否排除？
│
├── Proxy Group 有节点
│   │
│   └── UI 是否刷新？
│
└── 节点显示但不能连接
    │
    ├── DNS
    ├── TCP
    ├── TLS
    ├── Reality
    ├── Hysteria2
    └── TUN
```

---

# 五十、一个完整的排障顺序

如果你不想记太多东西，可以只记这一套：

## Step 1：看节点是否完全为空

如果是：

```text
0
```

继续。

如果只是少了几个：

```text
检查 Filter
```

---

## Step 2：看 Provider

确认：

```text
Provider 是否存在
```

以及：

```text
Provider 是否更新成功
```

---

## Step 3：看 Provider 节点数量

例如：

```text
82
```

如果是：

```text
0
```

查订阅。

如果是：

```text
82
```

继续查 Proxy Group。

---

## Step 4：检查 `use`

确认：

```yaml
use:
  - my-provider
```

和：

```yaml
proxy-providers:
  my-provider:
```

名称完全一致。

---

## Step 5：临时删除 Filter

如果：

```yaml
filter:
```

存在。

先暂时去掉。

如果节点马上出现：

**问题就找到了。**

---

## Step 6：检查 `exclude-filter`

同理。

---

## Step 7：检查 `exclude-type`

确认是否把当前节点协议全部排除了。

---

## Step 8：检查 UI

如果：

```text
Provider
√

Proxy Group
√
```

但是：

```text
UI
×
```

再检查：

```text
配置刷新
内核状态
API
UI
```

---

# 五十一、为什么“删除配置重新导入”不应该成为第一方案？

因为它会同时改变很多变量。

例如：

```text
Provider
Proxy Group
Filter
Rules
DNS
TUN
```

全部重新生成以后：

```text
问题消失
```

你却不知道：

```text
原来的问题是什么
```

下一次订阅更新：

```text
问题再次出现
```

你又只能重新导入。

真正长期有效的方法是：

**找到节点在哪一层消失。**

---

# 五十二、建议给 Wiki 建立一个“节点诊断”知识体系

这篇：

```text
[[Nodes Not Displayed]]
```

负责：

> 节点为什么不显示？

然后继续分出去：

```text
[[Proxy Provider Configuration]]
```

负责：

> Provider 怎么配置？

```text
[[Proxy Group Configuration]]
```

负责：

> 节点怎么进入代理组？

```text
[[Subscription Update Troubleshooting]]
```

负责：

> 订阅为什么更新失败？

```text
[[YAML Configuration Guide]]
```

负责：

> YAML 怎么写才不会解析失败？

```text
[[Mihomo Configuration Guide]]
```

负责：

> Mihomo 配置整体结构是什么？

```text
[[Clash Verge Rev Troubleshooting]]
```

负责：

> 综合故障排查。

这样每一篇文章都有明确边界。

---

# 五十三、推荐的 Wiki 内链结构

建议你的 Wiki Guide 区域形成下面这种关系：

```text
Clash Verge Rev Configuration Guide
                │
                ├── Nodes Not Displayed
                │       │
                │       ├── Proxy Provider Configuration
                │       │
                │       ├── Proxy Group Configuration
                │       │
                │       └── Subscription Update Troubleshooting
                │
                ├── DNS Configuration Guide
                │       │
                │       └── DNS Leak Protection
                │
                ├── TUN Mode Not Working
                │
                ├── Reality Configuration Tutorial
                │
                ├── Hysteria2 Server Setup
                │
                ├── Hysteria2 UDP Diagnostics
                │
                ├── Fake-IP vs Redir-Host
                │
                └── Rule-Based Proxy Configuration
```

这样的内部链接关系比每篇文章底部机械地塞十几个链接更有价值。

---

# 五十四、本文与其他 Guide 的内链应该怎么放？

如果用户发现：

```text
节点显示
√
```

但是：

```text
连接失败
```

可以继续：

[[Reality Configuration Tutorial]]

如果是：

```text
Hysteria2
```

节点已经显示，但是：

```text
UDP / QUIC
```

异常：

[[Hysteria2 UDP Diagnostics]]

如果是：

```text
TUN 开启后
节点或应用表现异常
```

进入：

[[TUN Mode Not Working]]

如果是：

```text
节点正常
但是域名打不开
```

进入：

[[DNS Configuration Guide]]

如果是：

```text
部分网站走错节点
```

进入：

[[Rule-Based-Proxy-Configuration]]

如果是：

```text
Fake-IP 环境下部分应用异常
```

进入：

[[Fake-IP vs Redir-Host]]

---

# 五十五、适合新手的一套“5 分钟诊断法”

如果你第一次遇到 Nodes Not Displayed，可以只做下面五件事。

### ① 看 Provider

有没有：

```text
my-provider
```

---

### ② 看更新状态

有没有：

```text
update success
```

或者类似成功信息。

---

### ③ 看节点数量

确认：

```text
0
```

还是：

```text
几十 / 几百
```

---

### ④ 暂时关闭过滤

去掉：

```yaml
filter:
exclude-filter:
exclude-type:
```

测试一次。

---

### ⑤ 检查 Proxy Group

确认：

```yaml
use:
  - my-provider
```

存在。

如果这五步完成后节点仍然完全没有：

再继续查看：

[[Mihomo Configuration Guide]]

和：

[[Clash Verge Rev Troubleshooting]]

---

# 五十六、几个非常容易误判的场景

## 场景 1：订阅 URL 正常，但节点为空

可能是：

```text
URL
√
↓
返回 HTML
×
```

---

## 场景 2：Provider 正常，但代理组为空

可能是：

```text
use
缺失
```

---

## 场景 3：代理组正常，但只有部分地区没有

可能是：

```text
filter
```

---

## 场景 4：节点显示，但不能连接

不是 Nodes Not Displayed。

进入：

[[Clash Verge Rev Troubleshooting]]

---

## 场景 5：更新订阅后节点减少

检查：

```text
订阅内容
+
Filter
+
Exclude Filter
+
Exclude Type
```

---

## 场景 6：重启以后节点消失

检查：

```text
Provider path
缓存文件
配置加载
```

---

# 五十七、不要忽略 Provider 缓存文件

这是非常值得写进长期维护文档的细节。

如果你的 Provider：

```yaml
path: ./providers/provider1.yaml
```

那么这个文件不应该被随便删除。

它可以帮助你判断：

```text
最新订阅
```

和：

```text
上一次成功获取的订阅
```

之间到底发生了什么变化。

例如：

```text
旧文件：
82 nodes

新文件：
0 nodes
```

那么你就知道：

> 这次更新很可能没有获得有效的节点内容。

而不是：

> Clash Verge Rev 突然不会显示节点了。

---

# 五十八、为什么备份 Provider 配置很有价值？

当你发现：

```text
昨天正常
今天异常
```

如果保留：

```text
昨天的 Provider
```

就可以进行对比：

```text
旧节点
vs
新节点
```

重点比较：

```text
name
type
server
port
tls
network
```

以及 Provider 本身的结构。

这比重新寻找一份网上的配置更加有价值。

---

# 五十九、什么时候应该升级 Clash Verge Rev / Mihomo？

如果：

```text
同一配置
```

在：

```text
旧版本
√

新版本
×
```

出现明显差异，才值得考虑版本因素。

但不要把：

```text
节点不显示
```

直接等价于：

> 软件版本太旧。

先确认：

```text
配置
Provider
Filter
Group
```

都正常以后，再看版本。

---

# 六十、升级之前先保存当前配置

如果准备升级：

```text
Clash Verge Rev
```

或者：

```text
Mihomo
```

建议先保存：

```text
主配置
Provider 配置
代理组
DNS
TUN
Rules
```

尤其是：

```text
自定义配置
```

不要只依赖重新导入订阅。

---

# 六十一、GitHub Wiki 中如何记录一个“节点不显示”问题？

建议 Issue 使用：

````markdown
## Environment

- OS:
- Clash Verge Rev:
- Mihomo:
- Configuration Type: Local / Provider
- Provider Type: HTTP / File / Inline

## Symptoms

- Total provider nodes:
- Visible nodes:
- Proxy group nodes:

## Provider

- Provider name:
- Update status:
- Filter:
- Exclude filter:
- Exclude type:

## Proxy Group

- Group name:
- Type:
- use:
- proxies:

## Logs

```text
Paste relevant logs here
````

## Reproduction

1. Start Clash Verge Rev
2. Update provider
3. Open proxy group
4. Observe node list

````

不要公开：

```text
真实订阅 Token
UUID
密码
Private Key
````

---

# 六十二、提交日志时一定要脱敏

例如原始内容：

```text
https://example.com/sub?token=abcdef123456
```

不要直接贴到 GitHub。

改成：

```text
https://example.com/sub?token=REDACTED
```

同样：

```text
password: REDACTED
uuid: REDACTED
private-key: REDACTED
```

如果是：

```text
Reality
```

还需要注意：

```text
Public Key
Short ID
Server
```

是否包含你不希望公开的信息。

可以参考：

[[Reality Configuration Tutorial]]

中的配置安全部分。

---

# 六十三、一个值得长期遵循的排障原则

当你看到：

```text
节点不显示
```

不要问：

> “Clash Verge Rev 为什么不显示节点？”

把问题改成：

> **“节点最后一次出现在哪一层？”**

例如：

```text
订阅服务器
√
        ↓
Provider
√
        ↓
过滤器
?
        ↓
Proxy Group
×
        ↓
UI
×
```

那么问题就已经缩小很多。

再例如：

```text
订阅服务器
√
        ↓
Provider
×
```

那就完全不需要检查：

```text
TUN
DNS
Reality
```

---

# 六十四、最终排查清单

当 Clash Verge Rev 出现 **Nodes Not Displayed** 时，可以按照下面顺序逐项打勾：

```text
[ ] 当前加载的是正确配置

[ ] Mihomo 内核正常启动

[ ] YAML 没有解析错误

[ ] proxy-providers 名称正确

[ ] Provider URL 正常

[ ] Provider 更新成功

[ ] Provider 返回内容正确

[ ] Provider 本地缓存正常

[ ] Provider 中确实存在节点

[ ] Proxy Group 使用了正确的 Provider

[ ] use 名称与 Provider 名称一致

[ ] filter 没有误过滤

[ ] exclude-filter 没有误过滤

[ ] exclude-type 没有排除当前节点类型

[ ] 节点名称没有明显异常

[ ] 没有大量重复节点名称

[ ] Proxy Group 本身正常

[ ] Clash Verge Rev UI 已刷新

[ ] Mihomo API 状态正常

[ ] 节点已经显示后再测试连接
```

---

# 六十五、结论：节点不显示，通常不是“节点坏了”

Clash Verge Rev 的节点显示其实是一条完整的数据链：

```text
订阅
 ↓
Provider
 ↓
解析
 ↓
节点
 ↓
过滤
 ↓
Proxy Group
 ↓
Mihomo
 ↓
Clash Verge Rev UI
```

任何一层出现问题，都可能最终表现成：

```text
节点不见了
```

所以最有效的排查方式不是不断：

```text
重新导入
重新安装
重新订阅
重新下载
```

而是先确定：

**节点到底在哪里消失。**

如果：

```text
Provider = 0
```

重点查订阅和 Provider。

如果：

```text
Provider > 0
Group = 0
```

重点查：

```text
use
filter
exclude-filter
exclude-type
```

如果：

```text
Group > 0
UI = 0
```

重点查：

```text
Mihomo
API
配置刷新
UI
```

如果：

```text
UI > 0
但无法连接
```

那么节点显示问题已经解决，应该进入具体协议的连接排障：

```text
VLESS / Reality
→ [[Reality Configuration Tutorial]]

Hysteria2 / UDP
→ [[Hysteria2 UDP Diagnostics]]

TUN
→ [[TUN Mode Not Working]]

DNS
→ [[DNS Configuration Guide]]

Fake-IP
→ [[Fake-IP vs Redir-Host]]

Rules
→ [[Rule-Based-Proxy-Configuration]]
```

最终可以把这套思路浓缩成一句话：

> **先确认节点有没有被加载，再确认有没有被过滤，最后才检查能不能连接。**

这比任何“一键修复节点”的方法都更适合长期维护 Clash Verge Rev 配置。

---

# 延伸阅读

### 配置基础

* [[Clash Verge Rev Configuration]]
* [[Mihomo Configuration Guide]]
* [[YAML Configuration Guide]]

### Provider 与节点

* [[Proxy Provider Configuration]]
* [[Subscription Update Troubleshooting]]
* [[Proxy Group Configuration]]
* [[Node Naming Guide]]

### 网络与协议

* [[DNS Configuration Guide]]
* [[DNS Leak Protection]]
* [[Fake-IP vs Redir-Host]]
* [[Rule-Based-Proxy-Configuration]]
* [[TUN Mode Not Working]]

### 协议专项

* [[Reality Configuration Tutorial]]
* [[Hysteria2 Server Setup]]
* [[Hysteria2 UDP Diagnostics]]

### 综合排障

* [[Clash Verge Rev Troubleshooting]]
* [[Clash Verge Rev FAQ]]

---

## 文档维护建议

本文适合作为 Wiki 的一个长期入口页面。

后续如果遇到新的“节点不显示”案例，不建议不断向本文增加重复的“解决办法”，而应该把新的问题拆成独立的小主题。

例如：

```text
Nodes Not Displayed
│
├── Provider Not Updating
├── Provider Parse Error
├── Proxy Group Has No Nodes
├── Filter Removes Nodes
├── Subscription Format Error
├── Duplicate Node Names
└── Configuration Reload Problems
```

这样可以让每个页面承担一个明确的问题，同时通过 Wiki 内链互相连接。

对于 Google 搜索来说，这种结构也比几十篇内容高度重复的“Clash Verge Rev 节点问题解决方法”更有长期价值：用户搜索的是不同问题，而 Wiki 真正提供的是不同答案。

**本文核心关键词：**

```text
Clash Verge Rev Nodes Not Displayed
Clash Verge Rev 节点不显示
Clash Verge Rev 节点消失
Clash Verge Rev 代理节点不见
Mihomo 节点不显示
Mihomo Proxy Provider
proxy-providers
proxy-groups
Clash Verge Rev 订阅节点
Clash Verge Rev Provider
Clash Verge Rev filter
Clash Verge Rev 节点加载失败
```

这些关键词不需要机械堆砌到正文中。更自然的做法是让每一个关键词都对应一个真实的问题、一个判断方法或者一个故障场景。