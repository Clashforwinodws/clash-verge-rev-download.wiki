# Clash Verge Rev Configuration：完整配置指南

> **Clash Verge Rev Configuration Guide**
>
> 一份从配置文件结构、代理节点、订阅 Provider、代理组、DNS、规则、TUN 到性能调优和故障排查的完整配置指南。
>
> 本文适合刚开始使用 Clash Verge Rev 的用户，也适合已经能够导入订阅、但希望进一步理解配置文件和 Mihomo 工作方式的用户。

---

## 一、为什么要单独理解 Clash Verge Rev Configuration？

很多人第一次使用 Clash Verge Rev 时，会把“配置”理解成：

> 导入订阅 → 选择节点 → 打开系统代理。

这种用法当然可以正常工作，但一旦遇到下面这些情况，就很容易不知道从哪里开始查：

* 导入订阅后没有节点；
* 节点明明存在，代理组里却找不到；
* 节点很多，但是自动选择始终选不到合适的节点；
* 某些网站需要直连，某些网站需要代理；
* 开启 TUN 后 DNS 行为发生变化；
* 浏览器可以访问，某些程序却无法联网；
* DNS 解析速度很慢；
* 修改 YAML 后程序提示配置错误；
* 订阅更新以后，自己修改的内容消失；
* 一个配置在 Windows 正常，换到 macOS 后行为不同；
* 节点可以显示，但是测速全部失败；
* 规则看起来没有问题，实际流量却走错了出口。

这些问题表面上都叫“Clash 配置问题”，实际上可能属于完全不同的层。

因此，这篇 Guide 不把配置文件当成一张需要背下来的 YAML 表，而是从一个更实用的角度理解：

```text
Clash Verge Rev
      │
      ▼
当前激活的 Profile
      │
      ▼
Mihomo Runtime Configuration
      │
      ├── 基础运行参数
      ├── proxies
      ├── proxy-providers
      ├── proxy-groups
      ├── DNS
      ├── rules
      ├── rule-providers
      └── TUN / 网络入口
              │
              ▼
          实际流量
```

只要把这条链路理解清楚，很多所谓的“玄学问题”都会变成普通的配置问题。

如果你还没有完成安装，可以先阅读：

* [[Clash-Verge-Rev-Installation-Guide]]
* [[Clash-Verge-Rev-Download]]
* [[First-30-Minutes-with-Clash-Verge-Rev]]

如果已经安装完成，建议直接继续阅读本文。

---

# 二、先理解：Clash Verge Rev 配置到底是什么？

Clash Verge Rev 的配置并不是一个孤立的 GUI 设置。

在实际使用过程中，可以把一个完整配置理解为几个部分共同组成的运行环境。

最简单的关系可以写成：

```text
节点
 ↓
代理组
 ↓
规则
 ↓
流量
```

而完整一点则是：

```text
订阅地址
   ↓
Proxy Provider
   ↓
解析节点
   ↓
Proxy Groups
   ↓
Rules
   ↓
DNS / TUN / Network Stack
   ↓
应用程序流量
```

这也是为什么只会修改 `proxies:`，并不意味着已经掌握 Clash Verge Rev 配置。

例如：

```yaml
proxies:
  - name: "Node A"
    type: socks5
    server: example.com
    port: 1080
```

这里确实定义了一个节点。

但是，如果代理组没有引用它：

```yaml
proxy-groups:
  - name: "PROXY"
    type: select
    proxies:
      - DIRECT
```

那么你在 `PROXY` 这个组里就不会看到 `Node A`。

节点存在，不等于节点已经进入策略。

同样：

```yaml
proxy-groups:
  - name: "PROXY"
    type: select
    proxies:
      - "Node A"
```

也不代表所有流量都会经过这个节点。

还需要规则：

```yaml
rules:
  - MATCH,PROXY
```

这才形成：

```text
Node A
  ↓
PROXY
  ↓
MATCH
  ↓
流量
```

所以，学习 Clash Verge Rev Configuration 最重要的一件事情，是不要把配置文件中的每一个字段孤立地看。

---

# 三、一个完整配置通常由哪些部分组成？

一个比较典型的配置可以拆成以下区域：

```yaml
mixed-port: 7890

mode: rule

log-level: info

dns:
  ...

proxies:
  ...

proxy-providers:
  ...

proxy-groups:
  ...

rule-providers:
  ...

rules:
  ...
```

这些部分并不是完全平行的。

它们之间存在明显的依赖关系。

可以简单理解：

| 配置区域              | 主要作用            |
| ----------------- | --------------- |
| 基础配置              | 控制端口、运行模式、日志等   |
| `proxies`         | 定义本地代理节点        |
| `proxy-providers` | 获取和管理外部节点       |
| `proxy-groups`    | 对节点进行组织、选择和自动测试 |
| `dns`             | 控制域名解析          |
| `rule-providers`  | 提供外部规则集合        |
| `rules`           | 决定流量最终走哪里       |
| TUN               | 将更多系统流量接入代理核心   |

Mihomo 使用 YAML 作为主要配置格式，而 Clash Verge Rev 负责 Profile 等配置管理，最终由内核加载运行配置。

因此，出现问题时最好按照层级排查，而不是看到网络异常就直接修改 DNS。

---

# 四、配置文件最容易出现的问题：你修改的可能不是当前配置

这是一个非常容易被忽略的小问题。

假设 Clash Verge Rev 中有：

```text
Profile A
Profile B
Profile C
```

你打开文件修改了 `Profile A`：

```yaml
proxy-groups:
  ...
```

但当前实际启用的是：

```text
Profile B
```

那么你修改再多，也不会影响当前运行状态。

这时候用户很容易得出一个错误结论：

> “我的 YAML 配置不生效。”

实际上可能只是修改了错误的 Profile。

因此修改配置前，先确认三个问题：

1. 当前激活的是哪个 Profile？
2. 你修改的文件是不是这个 Profile？
3. Clash Verge Rev 当前运行的核心是不是加载了这个配置？

如果这三个问题没有确认，后面的调试都可能建立在错误前提上。

---

# 五、基础运行配置

对于一个最基础的配置，可以从下面这种结构开始：

```yaml
mixed-port: 7890

allow-lan: false

mode: rule

log-level: info
```

这里没有必要一开始就把所有高级选项全部加入。

配置文件越复杂，排查问题时需要考虑的变量越多。

## 5.1 mixed-port

例如：

```yaml
mixed-port: 7890
```

它可以提供统一的本地代理入口。

对于普通桌面环境，使用一个明确的本地端口通常比同时维护多个端口更容易理解。

---

## 5.2 allow-lan

例如：

```yaml
allow-lan: false
```

如果只是当前电脑自己使用，通常没有必要主动开放局域网访问。

如果你的场景是：

```text
电脑 A
  ↓
Clash Verge Rev
  ↓
手机 / 平板 / 其他电脑
```

那么才需要考虑局域网访问。

开启后还应该进一步考虑：

* 绑定哪个地址；
* 防火墙是否允许；
* 局域网是否可信；
* 是否需要认证；
* 是否会把代理端口暴露给不需要访问的人。

不要把 `allow-lan: true` 当成“网络不通时的万能解决方案”。

---

# 六、mode：Rule、Global 与 Direct 应该怎么理解？

常见模式包括：

```yaml
mode: rule
```

规则模式的核心思想是：

```text
请求
 ↓
规则匹配
 ↓
决定出口
```

例如：

```yaml
rules:
  - DOMAIN-SUFFIX,example.com,DIRECT
  - MATCH,PROXY
```

意味着：

```text
example.com
   ↓
DIRECT

其他流量
   ↓
PROXY
```

如果你希望配置长期稳定，通常更应该理解规则逻辑，而不是长期依赖手动切换 Global。

---

# 七、log-level：调试配置时不要忽略日志

常见写法：

```yaml
log-level: info
```

排查问题时，日志往往比界面上的一个“失败”提示更有价值。

例如：

```text
provider update failed
```

和：

```text
proxy dial timeout
```

虽然最终都表现为“网络不能用”，但根本原因完全不同。

前者更应该检查：

```text
订阅
Provider
URL
认证
下载
解析
```

后者则应该检查：

```text
节点
服务器
端口
协议
网络
DNS
```

因此遇到问题时，建议先看日志，再修改配置。

---

# 八、proxies：手动定义代理节点

`proxies` 是最直接的一种节点定义方式。

例如：

```yaml
proxies:
  - name: "Test Node"
    type: socks5
    server: 127.0.0.1
    port: 1080
```

这里至少可以看到几个关键字段：

```text
name
type
server
port
```

不同代理协议还会有不同的参数。

因此不要拿一个协议的 YAML 字段直接套到另一个协议上。

---

# 九、节点名称为什么非常重要？

例如：

```yaml
proxies:
  - name: "Japan 01"
    type: socks5
    server: example.com
    port: 1080
```

后面的代理组可能这样引用：

```yaml
proxy-groups:
  - name: "PROXY"
    type: select
    proxies:
      - "Japan 01"
```

注意：

```text
Japan 01
```

实际上成为了一个引用名称。

因此：

```yaml
name: "Japan 01"
```

和：

```yaml
proxies:
  - "Japan 01"
```

必须保持一致。

一个非常常见的问题是：

```yaml
name: "Japan 01"
```

然后代理组写成：

```yaml
- "Japan01"
```

少了一个空格。

对于人眼来说差别非常小，对于配置系统来说却是两个不同的名称。

---

# 十、为什么不建议手工维护大量节点？

如果只有：

```text
1～3 个节点
```

手写配置很容易。

但如果有：

```text
50
100
300
500+
```

个节点，手动维护就会变得非常麻烦。

这时候更适合使用：

```yaml
proxy-providers:
```

也就是 Proxy Provider。

这也是 Clash Verge Rev 配置中非常重要的一层。

如果你经常使用订阅，建议继续阅读：

[[Import-Subscription]]

以及：

[[Nodes-Not-Displayed]]

---

# 十一、proxy-providers：理解订阅配置的关键

一个典型 Provider 可以类似：

```yaml
proxy-providers:
  my-provider:
    type: http
    url: "https://example.com/subscription"
    interval: 3600
    path: ./providers/my-provider.yaml
```

Mihomo 当前的 Provider 机制支持 `http`、`file`、`inline` 等类型，用于从远程或本地来源提供代理节点。

可以把 Provider 理解成：

> “节点仓库”。

它和：

```yaml
proxies:
```

最大的区别是：

```text
proxies
= 当前配置里直接写节点

proxy-providers
= 从另外一个来源获取节点集合
```

---

# 十二、Provider 的几个关键字段

## type

例如：

```yaml
type: http
```

表示 Provider 从 HTTP 来源获取内容。

---

## url

例如：

```yaml
url: "https://example.com/subscription"
```

这是 Provider 获取数据的位置。

注意：

> URL 能打开，并不代表返回的内容一定是有效的代理配置。

这是订阅问题里非常重要的一点。

服务器可能返回：

```html
<html>
...
```

也可能返回：

```text
401 Unauthorized
```

甚至可能返回登录页面。

浏览器能够打开页面，不代表 Mihomo 能够把它解析成节点。

---

## interval

例如：

```yaml
interval: 3600
```

它表示更新周期，单位是秒。Provider 文档中也明确将 `interval` 定义为 Provider 更新间隔。

因此：

```text
3600 = 1 小时
86400 = 24 小时
```

不要把：

```yaml
interval: 60
```

理解成 60 分钟。

实际上是 60 秒。

如果把更新时间设置得过短，就可能造成：

```text
频繁请求订阅
↓
增加流量
↓
增加服务器请求次数
↓
没有明显收益
```

---

# 十三、path：Provider 缓存文件

例如：

```yaml
path: ./providers/my-provider.yaml
```

这个文件可以作为 Provider 的本地数据存储位置。

这里有一个很重要的使用习惯：

> 不要把 Provider 自动生成的缓存文件当成永久配置文件来维护。

例如你直接修改缓存：

```yaml
providers/my-provider.yaml
```

然后下一次 Provider 自动更新：

```text
旧缓存
 ↓
Provider 更新
 ↓
新数据
 ↓
旧修改消失
```

这并不一定是软件“把你的配置删掉了”。

因为 Provider 本身就是动态数据来源。

如果需要长期修改节点名称、过滤节点或调整策略，更适合从：

```text
Provider 配置
代理组 filter
override
规则
```

这些层解决，而不是反复修改缓存文件。

---

# 十四、Provider 更新失败，不一定是网络问题

当 Provider 更新失败时，可以按照这个顺序检查：

```text
URL
 ↓
HTTP 状态
 ↓
重定向
 ↓
认证
 ↓
TLS
 ↓
返回内容
 ↓
格式
 ↓
节点解析
```

例如服务器返回：

```text
403
```

这和：

```text
200 + HTML 登录页面
```

又是两种完全不同的问题。

所以不要只看：

```text
HTTP 200
```

就认为订阅正常。

真正重要的是：

> 返回的数据是不是 Mihomo 能识别的代理配置。

---

# 十五、如何快速判断订阅内容是否正常？

可以使用命令行进行简单检查。

例如：

```bash
curl -L "YOUR_SUBSCRIPTION_URL" -o provider-test.txt
```

然后查看文件内容。

如果看到类似：

```yaml
proxies:
  - name: ...
```

说明至少看起来像 YAML 节点配置。

如果看到大量 URI，例如：

```text
ss://...
vmess://...
trojan://...
```

则可能是 URI 类型内容。

如果看到：

```html
<!DOCTYPE html>
<html>
```

那么它很可能不是代理节点列表。

如果看到：

```text
Unauthorized
Forbidden
Too Many Requests
```

则应该继续检查：

```text
Token
权限
请求频率
订阅状态
```

---

# 十六、proxies 与 proxy-providers 应该怎么选？

可以简单理解成：

| 场景       | 更适合               |
| -------- | ----------------- |
| 测试一个节点   | `proxies`         |
| 手动维护少量节点 | `proxies`         |
| 订阅几十个节点  | `proxy-providers` |
| 多个订阅来源   | `proxy-providers` |
| 希望自动更新节点 | `proxy-providers` |
| 临时实验配置   | `proxies`         |

真正复杂的配置通常是两者并存：

```yaml
proxies:
  - name: "Local Test"
    type: socks5
    server: 127.0.0.1
    port: 1080

proxy-providers:
  provider-a:
    type: http
    url: "https://example.com/sub"
```

这样既可以保留一个本地测试节点，又可以使用远程 Provider。

---

# 十七、proxy-groups：真正决定节点怎么被使用

很多新用户看到：

```yaml
proxies:
```

就认为配置已经完成。

实际上：

```yaml
proxy-groups:
```

才是把大量节点组织起来的关键。

Mihomo 的代理组可以把多个代理组织成一个策略入口，并支持手动选择、延迟测试、故障切换等不同策略。

例如：

```yaml
proxy-groups:
  - name: "PROXY"
    type: select
    proxies:
      - "Japan 01"
      - "Singapore 01"
      - DIRECT
```

最终规则只需要：

```yaml
rules:
  - MATCH,PROXY
```

这样以后换节点时，不需要修改规则。

---

# 十八、为什么推荐“规则 → 代理组 → 节点”的结构？

一个好的配置应该尽量避免：

```text
规则直接绑定某个具体节点
```

例如：

```yaml
rules:
  - DOMAIN-SUFFIX,example.com,Japan-01
```

如果：

```text
Japan-01
```

失效了，规则也就跟着失效。

更灵活的方式是：

```text
规则
 ↓
代理组
 ↓
节点
```

例如：

```yaml
rules:
  - DOMAIN-SUFFIX,example.com,PROXY
```

然后：

```yaml
proxy-groups:
  - name: "PROXY"
    type: select
    proxies:
      - "Japan 01"
      - "Singapore 01"
      - DIRECT
```

以后即使：

```text
Japan 01
```

失效，也可以直接切换：

```text
Singapore 01
```

规则本身不用修改。

这就是代理组存在的价值。

---

# 十九、select：最容易理解的代理组

例如：

```yaml
proxy-groups:
  - name: "PROXY"
    type: select
    proxies:
      - "Japan 01"
      - "Singapore 01"
      - DIRECT
```

它的特点很简单：

> 用户自己选择出口。

适合：

* 日常使用；
* 需要手动切换；
* 调试；
* 测试不同节点；
* 不希望系统自动改变出口。

如果你刚开始学习代理组，建议先从 `select` 开始。

---

# 二十、url-test：让节点自动测试

例如：

```yaml
proxy-groups:
  - name: "AUTO"
    type: url-test
    proxies:
      - "Japan 01"
      - "Singapore 01"
      - "Hong Kong 01"
    url: "https://www.gstatic.com/generate_204"
    interval: 300
```

它的思路是：

```text
节点 A → 测试
节点 B → 测试
节点 C → 测试
       ↓
根据测试结果选择
```

但是有一个非常容易产生误解的地方：

> 延迟最低，不一定意味着实际体验最好。

例如：

```text
Node A
延迟 50ms
下载速度 10 Mbps

Node B
延迟 90ms
下载速度 100 Mbps
```

如果你只是看延迟：

```text
A 更漂亮
```

但实际使用：

```text
B 可能明显更快
```

因此不要把测速数字直接等同于实际性能。

更深入的性能分析可以继续看：

[[Clash-Verge-Rev-Performance-Optimization]]

以及：

[[Proxy-Node-Latency-Test]]

---

# 二十一、fallback：重点不是“最快”，而是“可用”

`fallback` 的思路与 `url-test` 不一样。

它更关注：

```text
当前节点是否可用
```

而不是单纯寻找最低延迟。

典型结构：

```yaml
proxy-groups:
  - name: "Fallback"
    type: fallback
    proxies:
      - "Primary"
      - "Backup"
    url: "https://www.gstatic.com/generate_204"
    interval: 300
```

适合：

```text
主节点
 ↓
不可用
 ↓
备用节点
```

这种场景。

对于长期运行的配置，这类策略比“永远固定一个节点”更有韧性。

---

# 二十二、proxy-groups 如何连接 Provider？

如果使用 Provider，可以：

```yaml
proxy-groups:
  - name: "PROXY"
    type: select
    use:
      - provider-a
```

这里的：

```yaml
use:
  - provider-a
```

意思是：

> 从 `provider-a` 提供的节点集合中获取候选节点。

Mihomo 当前代理组配置支持通过 `use` 引用 Provider，同时还提供 `filter`、`exclude-filter`、`exclude-type` 等筛选方式。

这对于大量节点特别重要。

否则一个机场有：

```text
300 个节点
```

全部放在一个选择列表里，实际体验并不会很好。

---

# 二十三、filter：把“300 个节点”变成“你真正需要的节点”

例如：

```yaml
proxy-groups:
  - name: "Asia"
    type: select
    use:
      - provider-a
    filter: "香港|日本|新加坡|台湾"
```

这样可以从 Provider 中筛选出符合名称条件的节点。

这也是非常实用的一层。

可以设计成：

```text
全部节点
   │
   ├── 香港
   ├── 日本
   ├── 新加坡
   ├── 台湾
   ├── 美国
   └── 欧洲
```

然后每个地区再建立自己的策略组。

---

# 二十四、filter 是最容易把节点“过滤没”的地方之一

例如：

```yaml
filter: "香港|日本"
```

如果你的订阅节点名称全部是：

```text
🇭🇰 HK-01
🇯🇵 JP-01
🇸🇬 SG-01
```

那么：

```text
香港
日本
```

可能根本匹配不到。

最终结果：

```text
Provider 有节点
 ↓
Group filter
 ↓
0 个匹配
 ↓
界面看起来像“没有节点”
```

这就是典型的：

> 节点存在，但策略组看不到。

遇到这种情况，不要马上重新导入订阅。

最简单的测试方法是暂时删除：

```yaml
filter:
```

如果节点马上出现，那么问题就基本确定在过滤条件。

详细排查可以继续看：

[[Nodes-Not-Displayed]]

---

# 二十五、exclude-filter：排除不想要的节点

例如：

```yaml
exclude-filter: "过期|剩余|官网|流量"
```

如果订阅中有：

```text
剩余流量
套餐信息
到期提醒
官网入口
```

这类并不是真正用于代理的项目，可以通过排除规则减少干扰。

但是这里也存在一个小陷阱：

如果写得太宽：

```yaml
exclude-filter: "日本"
```

那么所有包含：

```text
日本
JP
Tokyo
```

的节点都可能被排除。

因此过滤规则应该尽量表达明确的意图。

---

# 二十六、exclude-type：按协议类型过滤

例如：

```yaml
exclude-type: "Shadowsocks|Http"
```

这意味着某些类型会被排除。

如果你的 Provider 恰好全部都是：

```text
Shadowsocks
```

那么最终：

```text
Provider 有节点
 ↓
exclude-type
 ↓
全部排除
```

于是用户看到的还是：

```text
没有节点
```

这也是“节点不显示”问题中很隐蔽的一种情况。

---

# 二十七、include-all 与 use 怎么理解？

Mihomo 的代理组配置还提供：

```yaml
include-all
include-all-proxies
include-all-providers
```

等控制方式。

如果你正在建立自己的长期配置，建议不要一开始就大量使用：

```yaml
include-all: true
```

因为它虽然方便，但会降低配置的可控性。

例如：

```text
新增一个 Provider
 ↓
自动进入所有相关组
 ↓
节点数量突然暴涨
```

对于一个长期维护的配置来说，明确：

```yaml
use:
  - provider-a
```

往往更容易理解。

---

# 二十八、一个比较清晰的代理组架构

如果节点比较多，可以考虑这样的结构：

```text
                 ┌── 香港
                 │
                 ├── 日本
                 │
节点 Provider ───┼── 新加坡
                 │
                 ├── 美国
                 │
                 └── 自动选择
                        │
                        ▼
                    节点选择
                        │
                        ▼
                       Rules
```

对应的配置可以简化为：

```yaml
proxy-groups:

  - name: "香港"
    type: url-test
    use:
      - provider-a
    filter: "香港|HK|Hong Kong"
    url: "https://www.gstatic.com/generate_204"
    interval: 300

  - name: "日本"
    type: url-test
    use:
      - provider-a
    filter: "日本|JP|Japan"
    url: "https://www.gstatic.com/generate_204"
    interval: 300

  - name: "新加坡"
    type: url-test
    use:
      - provider-a
    filter: "新加坡|SG|Singapore"
    url: "https://www.gstatic.com/generate_204"
    interval: 300

  - name: "节点选择"
    type: select
    proxies:
      - "香港"
      - "日本"
      - "新加坡"
      - DIRECT
```

这样以后规则只需要引用：

```text
节点选择
```

而不需要关心下面具体有多少节点。

---

# 二十九、DNS 其实也是 Configuration 的一部分

很多人把 DNS 单独当成另一个问题。

实际上 DNS 和代理配置关系非常紧密。

一个请求可能经历：

```text
应用程序
 ↓
域名解析
 ↓
DNS
 ↓
路由规则
 ↓
代理组
 ↓
节点
```

如果 DNS 出现异常，即使：

```text
节点正常
代理组正常
规则正常
```

最终依然可能无法访问目标域名。

所以完整配置不能只关注：

```yaml
proxy-groups:
```

还需要考虑：

```yaml
dns:
```

如果你正在专门优化 DNS，建议结合：

[[DNS-Configuration-Guide]]

以及：

[[DoH-vs-DoT]]

一起阅读。

---

# 三十、Fake-IP 为什么会影响你对配置的理解？

在部分 DNS 工作模式下，客户端并不一定直接把目标域名解析成真实 IP 后再进行处理。

例如 Fake-IP 模式会改变：

```text
域名
 ↓
Fake IP
 ↓
代理核心
 ↓
根据域名 / 规则处理
```

这意味着：

```text
DNS
Rule
TUN
Proxy
```

实际上并不是互相独立的。

因此，如果你修改 DNS 配置后发现：

* 某些域名打不开；
* 某些应用行为变化；
* 某些规则匹配异常；
* TUN 开启后表现不同；

不要只盯着 DNS 一个模块。

建议一起检查：

[[Fake-IP-vs-Redir-Host]]

[[Enable-TUN-Mode]]

[[TUN-Mode-Not-Working]]

---

# 三十一、TUN 应该放在配置体系中的什么位置？

TUN 更接近：

```text
流量入口
```

而不是：

```text
节点配置
```

传统系统代理大致可以理解为：

```text
支持系统代理的应用
 ↓
本地代理端口
 ↓
Clash Verge Rev
```

TUN 则希望接管更多系统网络流量。

因此：

```text
应用
 ↓
系统网络栈
 ↓
TUN
 ↓
Mihomo
 ↓
Rules
 ↓
Proxy Group
 ↓
Proxy
```

这也是为什么：

> “打开 TUN”并不能解决所有网络问题。

如果：

```text
Provider 没有节点
```

打开 TUN 没有意义。

如果：

```text
规则写错
```

打开 TUN 甚至可能让问题表现得更加明显。

详细配置建议阅读：

[[Enable-TUN-Mode]]

---

# 三十二、Rules：配置真正的“交通规则”

节点负责：

```text
怎么出去
```

代理组负责：

```text
选择谁出去
```

而规则负责：

```text
什么流量出去
```

例如：

```yaml
rules:
  - DOMAIN-SUFFIX,example.com,DIRECT
  - DOMAIN-SUFFIX,openai.com,PROXY
  - GEOIP,CN,DIRECT
  - MATCH,PROXY
```

可以理解成：

```text
example.com
    ↓
DIRECT

openai.com
    ↓
PROXY

中国 IP
    ↓
DIRECT

其他
    ↓
PROXY
```

---

# 三十三、Rules 最重要的不是数量，而是顺序

规则通常按照从上到下的顺序进行匹配。

例如：

```yaml
rules:
  - MATCH,PROXY
  - DOMAIN-SUFFIX,example.com,DIRECT
```

那么第二条规则实际上没有机会处理：

```text
example.com
```

因为：

```text
MATCH
```

已经把所有流量匹配掉了。

所以通常应该把：

```text
更具体
```

的规则放在前面。

把：

```text
MATCH
```

这样的兜底规则放在最后。

---

# 三十四、一个比较容易维护的 Rule 结构

可以按这样的思路组织：

```text
① 本地 / 局域网
② 特定域名
③ 特定服务
④ 地区规则
⑤ IP 规则
⑥ 最终兜底
```

例如：

```yaml
rules:

  - DOMAIN-SUFFIX,lan,DIRECT

  - DOMAIN-SUFFIX,example.com,PROXY

  - DOMAIN-SUFFIX,service.example,PROXY

  - GEOIP,CN,DIRECT

  - MATCH,PROXY
```

这样以后查规则时，可以快速找到对应区域。

---

# 三十五、不要把所有规则全部写进一个巨大 YAML

当规则数量越来越多：

```text
100
500
1000+
```

直接全部写进：

```yaml
rules:
```

维护起来会非常困难。

这时候可以考虑：

```yaml
rule-providers:
```

将规则集合独立出来。

最终结构：

```text
主配置
 │
 ├── Provider
 │     └── 节点
 │
 └── Rule Provider
       └── 规则
```

这样主配置会更加干净。

可以继续阅读：

[[Rule-Provider-Configuration]]

[[Rule-Based-Proxy-Configuration]]

---

# 三十六、为什么“配置越复杂”不等于“配置越高级”？

这是很多配置教程容易忽略的问题。

例如一个配置拥有：

```text
12 个 Provider
40 个代理组
2000 条规则
10 个 DNS
大量正则表达式
多个 TUN 参数
```

看起来非常专业。

但如果实际使用时：

```text
不知道哪条规则在工作
不知道哪个 Provider 提供节点
不知道哪个 Group 正在被使用
不知道 DNS 从哪里解析
不知道哪个节点最终成为出口
```

那么这个配置并不真正“高级”。

好的配置应该做到：

```text
结构清晰
来源明确
修改容易
故障容易定位
```

而不是单纯追求 YAML 行数。

---

# 三十七、推荐建立“最小可运行配置”

这是排错时非常有效的方法。

例如：

```yaml
mixed-port: 7890

mode: rule

log-level: info

proxies:
  - name: "Test"
    type: socks5
    server: 127.0.0.1
    port: 1080

proxy-groups:
  - name: "PROXY"
    type: select
    proxies:
      - "Test"
      - DIRECT

rules:
  - MATCH,PROXY
```

这个配置故意非常简单。

它的价值不在于日常使用，而在于：

> 把变量减少到最少。

如果这个配置正常：

```text
Clash Verge Rev
 ↓
Mihomo
 ↓
Profile
 ↓
代理节点
 ↓
代理组
 ↓
Rules
```

基本链路是通的。

然后再逐步增加：

```text
DNS
 ↓
Provider
 ↓
更多 Proxy Group
 ↓
Rules
 ↓
TUN
```

每增加一层，就知道是哪一步引入的问题。

---

# 三十八、配置出现问题时，不要一次修改十个地方

例如现在：

```text
节点不通
```

有人会同时修改：

```text
DNS
TUN
Rule
Proxy Group
mixed-port
allow-lan
Fake-IP
```

最后：

```text
问题解决了？
不知道。

为什么解决？
不知道。

哪项修改有效？
不知道。
```

更好的方法是：

```text
一次只改一个变量
```

例如先确认：

```text
节点是否存在？
```

再确认：

```text
节点能否单独连接？
```

然后：

```text
代理组是否引用？
```

然后：

```text
规则是否命中？
```

最后：

```text
DNS / TUN
```

这样排查速度反而更快。

---

# 三十九、节点不显示：先判断到底是哪一种“不显示”

这个问题值得单独强调。

“节点不显示”至少有几种完全不同的情况：

### 情况 A：订阅导入后完全没有节点

优先检查：

```text
订阅 URL
Provider
解析
配置加载
```

阅读：

[[Import-Subscription]]

[[Nodes-Not-Displayed]]

---

### 情况 B：Provider 存在，但是 0 个节点

优先检查：

```text
Provider 更新
返回内容
格式
编码
过滤器
```

---

### 情况 C：节点存在，但是代理组里没有

优先检查：

```text
use
filter
exclude-filter
exclude-type
include-all
```

---

### 情况 D：只有部分节点消失

优先检查：

```text
节点名称
过滤规则
协议类型
Provider 内容
重复名称
```

---

### 情况 E：节点显示，但是测速失败

这已经不是“节点不显示”。

应该检查：

```text
服务器
端口
协议
TLS
网络
测速 URL
```

这种情况可以继续看：

[[Proxy-Node-Latency-Test]]

---

# 四十、YAML 格式：最容易被忽略的基础问题

YAML 对缩进非常敏感。

正确：

```yaml
proxies:
  - name: "Test"
    type: socks5
    server: example.com
    port: 1080
```

错误：

```yaml
proxies:
- name: "Test"
  type: socks5
    server: example.com
    port: 1080
```

这里：

```yaml
server:
```

的缩进层级就不对。

---

# 四十一、不要在 YAML 中混用 Tab 和空格

YAML 配置最好统一使用空格。

推荐：

```text
2 spaces
```

例如：

```yaml
proxy-groups:
  - name: "PROXY"
    type: select
    proxies:
      - "DIRECT"
```

不要出现：

```text
Tab
Space
Tab
Space
```

混合缩进。

这种问题肉眼有时候很难发现。

---

# 四十二、引号不是装饰

例如：

```yaml
name: My Node
```

通常可以工作。

但如果包含特殊字符：

```yaml
name: "Node: Japan"
```

使用引号更安全。

尤其是：

```text
:
#
特殊符号
前后空格
某些 YAML 特殊字符
```

如果一个值本身包含容易被 YAML 解析器理解成语法的字符，使用引号往往更稳妥。

---

# 四十三、不要随便复制网上的完整配置

这是一个很实际的建议。

很多“万能配置”会包含：

```text
DNS
TUN
Proxy Providers
Rules
Rule Providers
脚本
API
实验参数
```

直接复制后，可能出现：

```text
字段版本不兼容
Provider 不存在
规则文件不存在
节点引用不存在
路径错误
平台参数不同
```

更好的方法是：

```text
理解一个模块
 ↓
加入一个模块
 ↓
测试
 ↓
继续加入
```

这比直接复制几百行配置更可靠。

---

# 四十四、配置版本兼容问题

Clash Verge Rev 与 Mihomo 核心版本并不是完全可以忽略的关系。

如果配置使用了：

```text
较新的字段
较新的代理类型
较新的 Provider 参数
较新的规则能力
```

而实际运行的核心版本较旧，就可能出现：

```text
字段无法识别
节点无法解析
配置加载失败
部分功能不工作
```

因此，如果遇到：

> “网上这个配置别人能用，我这里为什么报错？”

不要只检查 YAML。

还应该检查：

```text
Clash Verge Rev 版本
Mihomo Core 版本
配置字段版本
```

如果需要更新客户端，可以从项目的 Releases 页面确认当前构建和对应平台资产。当前仓库的 Release 页面列出了 Windows、macOS 和 Linux 等平台构建。

---

# 四十五、更新之前先备份

如果目前：

```text
配置可以使用
```

不要因为看到新版本就直接删除所有配置重新开始。

建议至少保留：

```text
当前 Profile
Provider 设置
自定义 Rules
DNS 设置
TUN 设置
```

尤其是自己花时间调好的：

```text
proxy-groups
rules
filter
```

这些往往比重新安装软件更值得保留。

---

# 四十六、Windows 上的一个常见误区：TUN 和配置错误不要混为一谈

如果问题是：

```text
节点列表为空
```

那么优先检查：

```text
Profile
Provider
解析
Proxy Group
Filter
```

而不是马上：

```text
开启 TUN
关闭 TUN
重新安装驱动
```

TUN 主要解决的是：

```text
更多系统流量如何进入代理核心
```

并不能修复：

```text
Provider 没有节点
```

因此问题必须先分类。

---

# 四十七、macOS / Linux 上要注意路径问题

如果配置中存在：

```yaml
path: ./providers/provider.yaml
```

这类相对路径，那么不同运行环境下，对文件位置的理解可能成为排查点。

尤其当你：

```text
复制配置
移动 Profile
更换客户端
迁移电脑
```

之后，原来的文件路径可能不再符合新的环境。

出现：

```text
Provider 文件找不到
规则文件找不到
缓存异常
```

时，可以重点检查：

```text
文件是否存在
路径是否正确
权限是否允许读取
```

---

# 四十八、DNS、Provider、TUN 三者不要混在一起调

这是一个非常值得形成习惯的排查原则。

假设：

```text
节点不显示
```

你去修改：

```text
DNS
```

通常帮助不大。

假设：

```text
节点显示，但连接超时
```

这时才有必要进一步检查：

```text
DNS
网络
TLS
TUN
```

再例如：

```text
浏览器正常
某应用无法联网
```

这时 TUN / 应用流量接管就比 Provider 更值得检查。

把问题分层后，排查会轻松很多。

---

# 四十九、一个实用的配置排查顺序

以后遇到 Clash Verge Rev Configuration 问题，可以直接按照：

```text
① 当前 Profile
        ↓
② Mihomo Core
        ↓
③ YAML 是否有效
        ↓
④ proxies / Provider
        ↓
⑤ 节点是否实际存在
        ↓
⑥ Proxy Group
        ↓
⑦ Filter
        ↓
⑧ Rules
        ↓
⑨ DNS
        ↓
⑩ TUN
        ↓
⑪ 网络与节点本身
```

这个顺序有一个好处：

> 从最基础、最确定的问题开始，而不是一上来修改高级网络参数。

---

# 五十、推荐一个适合长期维护的配置思路

如果你希望自己的配置不是“能跑就算”，可以按照下面的层次建立。

```text
                    Clash Verge Rev
                           │
                           ▼
                     Active Profile
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
       Providers          DNS              TUN
          │
          ▼
       Proxies
          │
          ▼
     Proxy Groups
          │
          ▼
      Rule Providers
          │
          ▼
        Rules
          │
          ▼
        Traffic
```

这种结构的最大优点是：

> 每一层都有明确职责。

出了问题以后也容易定位。

---

# 五十一、一个适合个人电脑的基础配置结构

下面这个例子主要用于理解结构，不是要求所有用户原样复制。

```yaml
mixed-port: 7890

allow-lan: false

mode: rule

log-level: info

proxies:
  - name: "Local Test"
    type: socks5
    server: 127.0.0.1
    port: 1080

proxy-providers:
  provider-a:
    type: http
    url: "https://example.com/subscription"
    interval: 3600
    path: ./providers/provider-a.yaml

proxy-groups:

  - name: "AUTO"
    type: url-test
    use:
      - provider-a
    url: "https://www.gstatic.com/generate_204"
    interval: 300

  - name: "PROXY"
    type: select
    proxies:
      - "AUTO"
      - "Local Test"
      - DIRECT

rules:

  - DOMAIN-SUFFIX,example.com,DIRECT

  - MATCH,PROXY
```

这个结构已经包含：

```text
基础配置
Provider
本地节点
自动测试
手动选择
规则
```

后面可以再逐层加入：

```text
DNS
Fake-IP
TUN
Rule Provider
地区分组
AI 分流
流媒体分流
性能优化
```

而不是一次性把所有功能塞进去。

---

# 五十二、如果节点很多，配置应该围绕“分类”设计

例如一个 Provider 有：

```text
香港
日本
新加坡
台湾
美国
英国
德国
法国
加拿大
澳大利亚
```

没有必要让所有节点直接出现在一个巨大选择列表中。

可以建立：

```text
节点选择
├── 自动选择
├── 香港
├── 日本
├── 新加坡
├── 美国
└── DIRECT
```

再进一步：

```text
AI
├── 日本
├── 新加坡
└── 美国

Streaming
├── 日本
├── 香港
└── 美国

General
├── Auto
├── Hong Kong
├── Japan
└── Singapore
```

这种结构比“所有服务全部使用同一个节点”更容易长期维护。

---

# 五十三、不要为了 SEO 把配置写成纯字段字典

如果这个页面最终用于 GitHub Wiki，建议不要采用这种低价值结构：

```text
mixed-port 是什么
allow-lan 是什么
mode 是什么
log-level 是什么
dns 是什么
proxy 是什么
```

这种内容搜索结果里非常容易和大量配置教程撞车。

更有价值的方式是：

```text
配置字段
+
实际场景
+
为什么需要
+
错误案例
+
排查方式
+
和其他配置的关系
```

例如不要只说：

> `filter` 用于过滤节点。

而应该解释：

```text
Provider 有节点
 ↓
Group 使用 Provider
 ↓
filter 进行匹配
 ↓
没有任何名称符合
 ↓
Group 变成空列表
 ↓
用户误以为订阅失效
```

这种内容才真正能够帮助用户。

---

# 五十四、配置文件的“可维护性”比“复杂度”更重要

建议给自己的配置设几个标准：

### 1. 能看懂

半年后打开配置，你还能知道：

```text
这个 Provider 干什么
这个 Group 干什么
这个 Rule 为什么存在
```

### 2. 能修改

例如：

```text
更换订阅
```

不应该导致整个规则系统需要重写。

### 3. 能排错

最好可以快速回答：

```text
节点从哪里来？
代理组从哪里获取节点？
规则把流量交给谁？
DNS 怎么解析？
TUN 是否接管？
```

### 4. 能迁移

更换电脑后：

```text
安装 Clash Verge Rev
导入 Profile
恢复 Provider
恢复 Rules
```

就可以重新工作。

---

# 五十五、一个很有用的思维：配置是“数据流”

如果把配置看成数据流：

```text
Subscription
     ↓
Provider
     ↓
Proxy
     ↓
Proxy Group
     ↓
Rule
     ↓
Traffic
```

那么每个问题都可以问：

> 数据在哪一层消失了？

例如：

```text
订阅下载成功
 ↓
Provider
 ↓
没有节点
```

说明问题在：

```text
解析 / 格式
```

如果：

```text
Provider
 ↓
有 100 个节点
 ↓
Proxy Group
 ↓
0 个节点
```

那么优先看：

```text
filter
exclude-filter
exclude-type
use
```

如果：

```text
Proxy Group
 ↓
有节点
 ↓
Rules
 ↓
流量走错
```

那么应该查：

```text
rules 顺序
规则匹配
兜底规则
```

这种“数据流排错法”比盲目修改参数更加可靠。

---

# 五十六、常见 Configuration 错误速查表

| 现象          | 优先检查                     |
| ----------- | ------------------------ |
| 配置无法加载      | YAML 缩进、字段、版本            |
| 订阅导入失败      | URL、认证、返回内容              |
| Provider 为空 | Provider 更新、格式、过滤        |
| 节点完全没有      | Profile、Provider、解析      |
| 只有部分节点      | filter、exclude-filter、协议 |
| 代理组为空       | `use`、filter、Provider 名称 |
| 节点显示但无法连接   | server、port、协议、TLS       |
| 延迟全部失败      | 网络、测试 URL、节点本身           |
| 浏览器正常、应用异常  | 系统代理 / TUN / 应用行为        |
| 开 TUN 后异常   | TUN、DNS、路由、系统网络          |
| 修改后重启消失     | Profile / Provider 缓存    |
| 更新订阅后修改消失   | Provider 覆盖缓存            |
| 规则不生效       | 规则顺序、匹配条件                |
| 所有流量走代理     | `MATCH` / Global / Rule  |
| 应该直连却走代理    | 规则位置和匹配范围                |
| DNS 异常      | DNS 模式、服务器、Fake-IP       |

---

# 五十七、出现“节点不显示”时的完整排查树

可以把下面这棵树保存下来：

```text
节点不显示
│
├── 当前 Profile 正确吗？
│      │
│      ├── 否 → 切换正确 Profile
│      └── 是
│
├── 配置是否成功加载？
│      │
│      ├── 否 → 检查 YAML / Core / 日志
│      └── 是
│
├── 有 proxies 或 proxy-providers 吗？
│      │
│      ├── 否 → 检查订阅导入
│      └── 是
│
├── Provider 更新成功吗？
│      │
│      ├── 否 → URL / TLS / 权限 / 网络
│      └── 是
│
├── Provider 是否解析出节点？
│      │
│      ├── 否 → 格式 / 编码 / 返回内容
│      └── 是
│
├── Proxy Group 是否引用 Provider？
│      │
│      ├── 否 → 检查 use / include-all
│      └── 是
│
├── filter 是否匹配？
│      │
│      ├── 否 → 暂时删除 filter
│      └── 是
│
├── exclude-filter 是否排除了？
│      │
│      ├── 是 → 修改排除规则
│      └── 否
│
└── exclude-type 是否过滤了全部节点？
       │
       ├── 是 → 修改协议过滤
       └── 否 → 继续检查节点自身
```

对应的完整故障排查页面可以进入：

[[Nodes-Not-Displayed]]

[[Troubleshooting]]

---

# 五十八、出现“配置不生效”时的排查树

```text
修改配置后没有变化
│
├── 修改的是当前 Profile 吗？
│
├── Profile 当前处于启用状态吗？
│
├── YAML 是否通过解析？
│
├── 修改的位置是否真的属于当前配置？
│
├── Provider 是否覆盖了修改？
│
├── Proxy Group 是否引用了修改后的对象？
│
├── Rules 是否实际命中？
│
└── 是否需要重载 / 重新应用配置？
```

尤其要注意：

> “文件被修改”不等于“运行时配置已经使用了这个修改”。

这是 GUI 配置软件非常常见的认知误区。

---

# 五十九、出现“节点显示但不能用”时怎么办？

这时候不要再把问题归类为：

```text
Configuration / Nodes Not Displayed
```

应该进一步拆成：

```text
节点存在
 ↓
代理核心调用节点
 ↓
建立连接
 ↓
TLS / UDP / TCP
 ↓
目标服务器
```

检查：

```text
server
port
protocol
authentication
TLS
SNI
UDP
网络
```

如果是 Hysteria2，可以继续阅读：

[[Hysteria2-Server-Setup]]

[[Hysteria2-UDP-Diagnostics]]

如果使用 Reality，可以继续阅读：

[[Reality-Configuration-Tutorial]]

---

# 六十、性能配置不要一开始就动

如果基础配置已经正常：

```text
节点正常
规则正常
DNS 正常
```

再考虑：

```text
连接复用
DNS 缓存
健康检查
节点数量
规则数量
TUN
Fake-IP
```

一个常见误区是：

> 看到 CPU 或内存占用，就开始修改所有高级参数。

更稳妥的方式是：

```text
先确定瓶颈
 ↓
测量
 ↓
只调整相关模块
 ↓
再次测量
```

如果需要系统地做性能优化，可以进入：

[[Clash-Verge-Rev-Performance-Optimization]]

[[High-CPU-Usage]]

[[Memory-Usage]]

---

# 六十一、为什么 Provider 节点太多也可能影响体验？

假设订阅有：

```text
500 个节点
```

然后建立：

```text
10 个 url-test Group
```

每个 Group 都对大量节点进行健康检查。

这时候产生的工作量可能明显增加。

你可能看到：

```text
CPU 上升
网络请求增加
测速时间变长
界面更新频繁
```

所以：

> 节点越多，不一定越好。

更合理的方式是：

```text
Provider
 ↓
Filter
 ↓
缩小候选范围
 ↓
Proxy Group
 ↓
Health Check
```

先减少无意义的节点，再进行测速。

---

# 六十二、健康检查的 URL 也不是随便填

例如：

```yaml
url: "https://www.gstatic.com/generate_204"
```

这个 URL 的作用是提供一个健康检查目标。

但如果你的网络环境本身访问这个地址就不稳定，那么：

```text
节点实际正常
 ↓
测速 URL 不可达
 ↓
测试失败
```

最终用户可能误以为：

```text
节点坏了
```

所以健康检查结果应该理解为：

> “从这个节点访问指定测试目标的结果”。

它不是一个绝对的“节点质量评分”。

---

# 六十三、DNS 配置的目标应该是什么？

不要单纯追求：

```text
DNS 越多越好
```

更应该考虑：

```text
稳定
可控
与规则配合
减少污染
减少泄漏
```

例如：

```yaml
dns:
  enable: true
```

只是开始。

真正完整的 DNS 设计还涉及：

```text
nameserver
fallback
enhanced-mode
fake-ip-filter
fallback-filter
listen
```

如果你的主要目标是 DNS 防泄漏，可以继续阅读：

[[DNS-Leak-Protection-Setup]]

[[DNS-Configuration-Guide]]

---

# 六十四、配置中的“安全默认值”

个人电脑使用时，可以优先考虑：

```yaml
allow-lan: false
```

除非你明确需要：

```text
手机访问电脑代理
局域网设备共享
路由器代理
```

同样，不要因为某个教程说：

```text
skip-cert-verify: true
```

就到处开启。

证书验证属于安全边界的一部分。

更好的思路是：

```text
明确知道为什么关闭
 ↓
只在必要范围使用
```

而不是把安全选项当作“连接失败的万能修复”。

---

# 六十五、不要为了“能用”关闭所有安全检查

遇到：

```text
TLS 错误
```

最简单的办法当然可能是：

```text
关闭验证
```

但这并不意味着这是正确解决方案。

应该先确认：

```text
服务器证书
SNI
TLS 参数
时间
系统证书
节点配置
```

如果只是为了让某个节点连接成功而关闭安全验证，可能只是把真正的问题隐藏起来。

---

# 六十六、建议给自己的配置增加注释

例如：

```yaml
proxy-providers:

  # 主订阅，1 小时更新
  provider-a:
    type: http
    url: "https://example.com/subscription"
    interval: 3600
    path: ./providers/provider-a.yaml
```

代理组：

```yaml
proxy-groups:

  # 主选择入口
  - name: "PROXY"
    type: select
    use:
      - provider-a
```

规则：

```yaml
rules:

  # 本地网络直连
  - IP-CIDR,192.168.0.0/16,DIRECT

  # 其他流量进入主代理组
  - MATCH,PROXY
```

注释不影响运行，却能极大降低未来维护成本。

---

# 六十七、建议建立一个“Debug Profile”

如果你长期使用 Clash Verge Rev，非常推荐保留一个简单的 Debug 配置。

例如：

```text
Debug Profile
```

只包含：

```text
一个节点
一个代理组
一个 MATCH 规则
最基础日志
```

出现问题时：

```text
生产配置
 ↓
异常

Debug Profile
 ↓
正常
```

那么就说明：

```text
核心 / 客户端
```

大概率没问题。

应该回头检查：

```text
生产配置里的 Provider
Group
Rules
DNS
TUN
```

如果连 Debug Profile 都不正常，再去看：

```text
Core
系统网络
客户端
权限
安装
```

这是一种非常实用的隔离故障方法。

---

# 六十八、配置迁移时建议按照模块迁移

不要：

```text
旧配置 5000 行
 ↓
直接复制到新环境
```

建议：

```text
基础配置
 ↓
节点
 ↓
Provider
 ↓
Proxy Groups
 ↓
Rules
 ↓
DNS
 ↓
TUN
 ↓
高级功能
```

每加入一个模块就测试一次。

这样即使新环境出现问题，也能快速知道是哪一层。

---

# 六十九、一个成熟配置应该回答这 8 个问题

当你打开自己的 `config.yaml` 时，应该能够马上回答：

### 1. 节点从哪里来？

```text
proxies
还是
proxy-providers
```

### 2. 当前使用哪个 Provider？

```text
provider-a
provider-b
```

### 3. 节点怎么进入代理组？

```text
proxies
use
include-all
```

### 4. 节点有没有被过滤？

```text
filter
exclude-filter
exclude-type
```

### 5. 哪个代理组是主入口？

例如：

```text
PROXY
```

### 6. 规则最终指向哪里？

例如：

```text
PROXY
DIRECT
REJECT
```

### 7. DNS 怎么工作？

例如：

```text
nameserver
fake-ip
fallback
```

### 8. 系统流量是否通过 TUN？

```text
TUN
```

如果这八个问题都能快速回答，你实际上已经掌握了大部分日常 Configuration 工作。

---

# 七十、Clash Verge Rev Configuration 的推荐学习顺序

如果是第一次深入配置，不建议按照 YAML 字段顺序学习。

更推荐：

```text
① Profile
   ↓
② proxies
   ↓
③ proxy-providers
   ↓
④ proxy-groups
   ↓
⑤ rules
   ↓
⑥ DNS
   ↓
⑦ Fake-IP
   ↓
⑧ TUN
   ↓
⑨ Rule Providers
   ↓
⑩ Performance
   ↓
⑪ Automation
```

原因很简单：

```text
先知道节点是什么
 ↓
再知道节点从哪里来
 ↓
再知道节点怎么选择
 ↓
再知道流量怎么路由
 ↓
最后处理高级网络能力
```

这个学习路径比直接背几十个配置字段更容易建立完整认知。

---

# 七十一、推荐的 Wiki 内链结构

如果你的 GitHub Wiki 正在围绕 Clash Verge Rev 建立完整内容库，可以把 Configuration 作为中心节点：

```text
                    Clash Verge Rev Configuration
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
   Installation          Subscription             DNS
        │                     │                     │
        │                     ▼                     ├── DoH vs DoT
        │              Nodes Not Displayed          └── DNS Leak
        │
        ▼
     Mihomo
        │
        ├── Proxy Providers
        ├── Proxy Groups
        ├── Rules
        └── API
                              │
                              ▼
                             TUN
                              │
                     ┌────────┴────────┐
                     ▼                 ▼
                  Fake-IP          Troubleshooting
                                        │
                     ┌──────────────────┼───────────────┐
                     ▼                  ▼               ▼
                  Hysteria2           Reality        Performance
```

推荐在本文自然加入以下内部链接：

### 入门

* [[Clash-Verge-Rev-Installation-Guide]]
* [[Clash-Verge-Rev-Download]]
* [[First-30-Minutes-with-Clash-Verge-Rev]]
* [[Import-Subscription]]

### 核心配置

* [[Mihomo-Configuration-Guide]]
* [[Proxy-Providers]]
* [[Proxy-Groups]]
* [[Rule-Based-Proxy-Configuration]]
* [[Rule-Provider-Configuration]]

### DNS

* [[DNS-Configuration-Guide]]
* [[DoH-vs-DoT]]
* [[DNS-Leak-Protection-Setup]]
* [[Fake-IP-vs-Redir-Host]]

### TUN

* [[Enable-TUN-Mode]]
* [[TUN-Mode-Not-Working]]

### 节点与协议

* [[Nodes-Not-Displayed]]
* [[Proxy-Node-Latency-Test]]
* [[Hysteria2-Server-Setup]]
* [[Hysteria2-UDP-Diagnostics]]
* [[Reality-Configuration-Tutorial]]

### 故障排查

* [[Troubleshooting]]
* [[FAQ]]
* [[Clash-Verge-Rev-Not-Working]]
* [[High-CPU-Usage]]
* [[Memory-Usage]]

### 性能

* [[Clash-Verge-Rev-Performance-Optimization]]
* [[DNS-Performance]]
* [[Proxy-Group-Optimization]]

---

# 七十二、推荐的 Wiki 内容关系

不要让每个页面都重复解释：

```text
什么是 Clash Verge Rev
什么是 Mihomo
什么是节点
什么是代理
```

可以把内容分工做得更明确：

```text
Configuration
    ↓
解释整个配置体系

Import Subscription
    ↓
解决订阅导入

Nodes Not Displayed
    ↓
解决节点消失

DNS Configuration
    ↓
解决 DNS

TUN Mode
    ↓
解决系统流量接管

Rule Configuration
    ↓
解决分流

Performance
    ↓
解决速度 / CPU / 内存

Troubleshooting
    ↓
综合排错
```

这样整个 Wiki 会形成真正的主题集群，而不是几十篇互相重复的文章。

---

# 七十三、Configuration 页面最值得长期更新的内容

这个页面不需要频繁修改基础概念。

真正值得随着项目发展更新的是：

```text
Mihomo 新配置字段
Provider 行为变化
Proxy Group 新能力
DNS 新功能
TUN 行为变化
配置迁移注意事项
版本兼容性
真实故障案例
```

尤其是“真实故障案例”非常适合持续增加。

例如：

```text
Case 01
订阅导入成功但节点为空

Case 02
Provider 有节点但 Proxy Group 为空

Case 03
filter 把所有节点过滤掉

Case 04
TUN 开启后 DNS 异常

Case 05
更新 Provider 后手动修改消失

Case 06
新版本加载旧 YAML 失败
```

这种内容比单纯增加几十个字段说明更有长期价值。

---

# 七十四、最终检查清单

在认为自己的 Clash Verge Rev Configuration 已经配置完成之前，可以逐项检查：

### Profile

* [ ] 当前激活的是正确 Profile
* [ ] 修改的是当前使用的配置
* [ ] 配置可以正常加载

### Nodes

* [ ] `proxies` 结构正确
* [ ] 节点名称清晰
* [ ] 没有明显重复名称
* [ ] 节点协议与参数匹配

### Provider

* [ ] Provider URL 正确
* [ ] Provider 可以更新
* [ ] Provider 返回的是有效内容
* [ ] 更新周期合理
* [ ] 本地缓存路径正常

### Proxy Groups

* [ ] Provider 被正确引用
* [ ] `use` 配置正确
* [ ] `filter` 没有误杀节点
* [ ] `exclude-filter` 没有误排
* [ ] `exclude-type` 没有过滤全部节点
* [ ] 主代理组结构清晰

### Rules

* [ ] 具体规则在前
* [ ] 兜底规则在最后
* [ ] 没有过早使用 `MATCH`
* [ ] 规则目标名称真实存在

### DNS

* [ ] DNS 配置符合当前网络环境
* [ ] Fake-IP / Redir-Host 选择有明确目的
* [ ] DNS 与 Rules 配合正常
* [ ] 没有把 DNS 问题误判成节点问题

### TUN

* [ ] 确实需要 TUN
* [ ] TUN 开启后流量行为符合预期
* [ ] TUN 问题与节点问题分开排查

### Maintenance

* [ ] 重要配置已经备份
* [ ] Provider 缓存没有被当成永久配置修改
* [ ] Clash Verge Rev / Mihomo 版本保持合理兼容
* [ ] 有一个最小 Debug Profile

---

# 七十五、结语：真正好的配置，不是 YAML 写得多

Clash Verge Rev Configuration 最终并不是一场“谁的 YAML 最长”的比赛。

一个真正好用的配置应该满足：

```text
节点来源清楚
       ↓
代理组结构清楚
       ↓
规则逻辑清楚
       ↓
DNS 行为清楚
       ↓
TUN 是否启用清楚
       ↓
出现问题知道从哪里查
```

如果只记住一条原则，可以记住：

> **先理解流量是怎么进入 Clash Verge Rev 的，再理解节点从哪里来，然后理解节点如何进入代理组，最后理解规则为什么把这条流量交给某个代理组。**

一旦这个逻辑建立起来，很多看起来复杂的配置其实都可以拆成几个很小的问题。

而这也是维护一个长期可用 Clash Verge Rev 配置最重要的能力：**不是会复制配置，而是知道配置为什么这样写，以及出问题以后应该改哪一层。**

---

## 相关 Guide

如果你正在搭建完整的 Clash Verge Rev Wiki，建议按照下面的路径继续：

**入门 → 配置 → 订阅 → DNS → TUN → 规则 → 协议 → 性能 → 排错**