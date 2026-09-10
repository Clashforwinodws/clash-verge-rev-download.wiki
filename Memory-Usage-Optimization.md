# Clash Verge Rev Memory Usage Optimization：内存占用优化与长期运行指南

> **Clash Verge Rev Memory Usage Optimization Guide**
>
> 本文从实际运行的角度分析 Clash Verge Rev 的内存占用，包括 GUI、Mihomo Core、订阅 Provider、代理节点、代理组、规则集、DNS、TUN、日志以及长期运行后的资源增长问题。
>
> 如果你发现 Clash Verge Rev 刚启动时占用正常，但运行几个小时或几天后内存逐渐增加，或者打开大量订阅、节点和规则以后资源占用明显上升，这篇 Guide 可以作为完整的排查入口。

---

# 一、Clash Verge Rev 内存占用高，到底高在哪里？

“Clash Verge Rev 占内存”其实不是一个足够准确的问题。

因为一个完整的 Clash Verge Rev 运行环境，通常不只有一个进程。

从用户看到的角度：

```text
Clash Verge Rev
```

看起来像一个程序。

但从资源管理的角度，可以进一步拆成：

```text
Clash Verge Rev
│
├── GUI / Frontend
│
├── Mihomo Core
│
├── WebView / WebView2 / Chromium 相关组件
│
├── Provider 数据
│
├── Proxy / Proxy Group 状态
│
├── Rule / Rule Provider
│
├── DNS 数据
│
└── TUN / 网络处理
```

所以当任务管理器显示：

```text
Clash Verge Rev
占用 500 MB
```

第一件事不是马上寻找“降低内存”的参数。

应该先问：

> **究竟是 GUI 在增长，还是 Mihomo Core 在增长？**

这个区别非常重要。

Clash Verge Rev 的历史 Issue 中就出现过长期运行后的 GUI 内存增长案例。例如有用户报告 Electron GUI 进程在长时间运行后 RSS 达到数 GiB，而 Mihomo Core 的内存占用相对稳定；另一个 2026 年的 Issue 也报告了长期运行过程中内存逐渐增加的情况。它们说明“内存越来越高”并不一定意味着代理节点本身越来越多，也可能是 GUI、日志、WebSocket 或其他长期运行状态造成的。

因此：

> **内存优化的第一步不是优化，而是定位。**

---

# 二、不要用“启动时内存”判断长期运行性能

一个非常常见的误区是：

```text
启动 Clash Verge Rev
↓
看任务管理器
↓
80 MB
↓
认为内存优化很好
```

然后过几个小时：

```text
150 MB
```

第二天：

```text
300 MB
```

第三天：

```text
600 MB
```

这时候才开始怀疑：

> 是不是 Clash Verge Rev 内存泄漏？

不一定。

软件运行过程中产生缓存、WebView 数据、连接状态、Provider 状态、DNS 缓存、日志、界面状态等，都可能造成内存使用变化。

真正值得关注的是：

```text
内存是否达到稳定区间
```

还是：

```text
内存是否持续单方向增长
```

这两个现象完全不同。

例如：

```text
时间        内存

启动        120 MB
10 分钟     145 MB
30 分钟     160 MB
1 小时      158 MB
2 小时      162 MB
4 小时      159 MB
```

这更像是：

```text
初始化
↓
缓存增长
↓
稳定
```

而：

```text
时间        内存

启动        120 MB
1 小时      150 MB
2 小时      190 MB
4 小时      260 MB
8 小时      380 MB
24 小时     800 MB
```

才值得重点调查：

```text
持续增长
```

---

# 三、先建立一个正确的内存模型

可以把 Clash Verge Rev 的资源占用简单理解成：

```text
总资源占用
≈
GUI 基础占用
+
Core 基础占用
+
节点数据
+
Provider 数据
+
规则数据
+
DNS 状态
+
连接状态
+
日志 / UI 状态
+
运行时缓存
```

并不是每一项都会以线性方式增长。

例如：

```text
节点数量从 100 → 200
```

不一定意味着：

```text
内存翻倍
```

因为不同节点配置字段、Provider 状态、健康检查、代理组引用情况和运行状态都不同。

同样：

```text
规则从 500 条 → 1000 条
```

也不能简单推导：

```text
内存增加一倍
```

真正需要关注的是：

> 哪一个模块正在制造不必要的长期状态。

---

# 四、第一步：确认到底是哪一个进程占内存

这是整个 Memory Usage Optimization 最重要的一步。

## Windows

打开：

```text
任务管理器
→ 详细信息
```

观察 Clash Verge Rev 相关进程。

不要只看：

```text
Clash Verge Rev
```

这个总称。

最好分别观察：

```text
GUI
Mihomo Core
WebView / WebView2
```

如果你发现：

```text
GUI：450 MB
Core：80 MB
```

那么优化方向显然应该不同于：

```text
GUI：100 MB
Core：800 MB
```

前者应该重点调查：

```text
GUI
WebView
日志
页面状态
```

后者则应该重点调查：

```text
Provider
Rules
DNS
TUN
连接数量
核心配置
```

---

# 五、macOS 和 Linux 也不要只看一个总数字

在 macOS 上，可以通过：

```text
活动监视器
```

观察相关进程。

Linux 则可以使用：

```bash
ps aux | grep -i clash
```

或者：

```bash
top
```

以及：

```bash
htop
```

重点不是工具本身，而是：

> 把 GUI 与 Mihomo Core 分开观察。

如果 Core 很稳定，而 GUI 不断增长，就没有必要为了“降低 Core 内存”去修改 Provider 或 DNS。

反过来也一样。

---

# 六、先记录基线，再开始优化

建议建立一个非常简单的记录。

例如：

```text
测试环境：
Windows 11
Clash Verge Rev：当前使用版本
Mihomo：当前使用版本
订阅：2 个
节点：约 180 个
规则：约 1000 条
TUN：开启
DNS：Fake-IP
运行时间：2 小时
```

然后记录：

```text
GUI：
Mihomo：
其他相关进程：
```

接下来修改一个配置。

再运行：

```text
30 分钟
1 小时
2 小时
```

重新记录。

这样才能知道：

```text
优化前
↓
优化后
```

到底发生了什么。

否则很容易出现：

> “我感觉改完以后内存低了。”

但实际上只是刚刚重启过。

---

# 七、不要拿别人的内存数字直接对比

网上经常可以看到：

```text
Clash Verge Rev 100 MB
Clash Verge Rev 200 MB
Clash Verge Rev 500 MB
```

这种数字参考价值有限。

因为运行环境可能完全不同：

```text
节点数量不同
Provider 数量不同
规则数量不同
DNS 模式不同
TUN 状态不同
运行时间不同
GUI 是否打开不同
WebView 状态不同
系统不同
版本不同
```

甚至：

```text
同一个配置
```

在不同机器上也可能表现不同。

因此本文不建议给出一个所谓：

> “正常内存必须低于 XX MB”

的硬指标。

更有意义的指标是：

```text
是否稳定
是否持续增长
是否影响系统
是否明显异常
```

---

# 八、为什么节点数量会影响内存？

假设你的 Provider 有：

```text
20 个节点
```

和：

```text
500 个节点
```

显然后者需要管理更多数据。

每个节点不仅仅是：

```text
name
server
port
```

还可能包含：

```text
协议
认证信息
TLS 参数
UDP 参数
WebSocket 参数
Reality 参数
Hysteria2 参数
健康检查状态
代理组关系
测速数据
```

因此：

```text
500 个节点
```

和：

```text
500 个简单字符串
```

完全不是同一个概念。

---

# 九、节点多并不一定有问题，真正的问题是“无效节点过多”

一个很常见的订阅情况：

```text
Provider
├── 香港 01
├── 香港 02
├── 香港 03
├── ...
├── 日本 01
├── 日本 02
├── ...
├── 美国 01
├── 美国 02
├── ...
└── 其他 400 个节点
```

如果你实际每天只使用：

```text
香港
日本
新加坡
美国
```

那么大量从来不会使用的节点实际上只是增加管理负担。

这并不意味着：

> “节点越少一定越快。”

而是：

> **没有使用价值的节点，不应该无条件进入所有代理组。**

这时候应该从 Provider 和 Proxy Group 两层进行筛选。

可以参考：

[[Clash-Verge-Rev-Configuration]]

[[Nodes-Not-Displayed]]

---

# 十、Proxy Provider 是内存优化中的一个关键位置

Mihomo 支持 Proxy Provider，用于管理外部节点集合。

例如：

```yaml
proxy-providers:
  provider-a:
    type: http
    url: "https://example.com/subscription"
    interval: 86400
    path: ./providers/provider-a.yaml
```

Provider 不只是一个 URL。

它还涉及：

```text
节点数据
更新时间
缓存
健康检查
覆盖规则
过滤
状态
```

Mihomo 当前文档中也提供了 Provider 的健康检查、更新时间、超时以及 lazy 状态等配置。尤其值得注意的是，Provider 的 `health-check.lazy` 默认行为可以避免未使用节点集合持续进行健康检查。

因此，如果你的配置有大量 Provider，应该认真检查：

```text
到底有多少 Provider？
每个 Provider 有多少节点？
哪些 Provider 真正需要？
哪些 Provider 已经很久没用了？
```

---

# 十一、不要把几十个订阅全部塞进同一个配置

例如：

```text
Provider A
Provider B
Provider C
Provider D
Provider E
Provider F
Provider G
Provider H
```

如果每一个 Provider 都有：

```text
100～300 个节点
```

那么整个运行环境需要管理的数据规模自然会上升。

更糟糕的是，如果多个代理组同时引用这些 Provider：

```text
Provider A
Provider B
Provider C
       ↓
多个 Proxy Groups
       ↓
多个筛选
       ↓
多个健康检查
```

配置复杂度会迅速增加。

如果其中一些 Provider 已经不再使用，建议清理。

---

# 十二、Provider 不需要设置得过于频繁

例如：

```yaml
interval: 300
```

意味着非常频繁地更新。

如果订阅本身一天只变化几次，那么：

```text
5 分钟更新一次
```

通常没有明显意义。

可以根据实际需要设置更合理的周期，例如：

```yaml
interval: 86400
```

即一天。

Mihomo 官方示例也展示了 Provider 使用 `interval: 86400` 的配置方式。

这里需要强调：

> 更新频率主要影响请求、解析和运行时活动，不应该简单理解为“interval 越大，内存越低”。

真正的优化目标是：

```text
避免无意义的频繁更新
```

而不是单纯追求一个数字。

---

# 十三、健康检查是一个容易被忽视的资源来源

例如：

```yaml
health-check:
  enable: true
  url: "https://www.gstatic.com/generate_204"
  interval: 300
```

如果一个 Provider 有：

```text
300 个节点
```

又进行频繁健康检查，那么后台自然会产生大量检测活动。

如果再有：

```text
5 个 Provider
```

就需要更加谨慎。

Mihomo 的 Provider 健康检查支持：

```text
enable
url
interval
timeout
lazy
```

其中 `lazy` 可以让未使用的 Provider 节点不持续进行健康检查。

因此：

> **不是所有节点都值得每隔几分钟测试一次。**

---

# 十四、为什么 lazy 对大型订阅很有价值？

假设：

```text
Provider
300 个节点
```

但你当前只使用：

```text
日本节点组
```

如果所有节点都持续参与健康检查，那么：

```text
300 个节点
```

都可能产生额外工作。

如果采用更合理的 lazy 策略：

```text
当前没有使用
↓
不持续测试

真正进入使用范围
↓
再进行相关检测
```

对于节点数量较多的配置，更符合实际使用逻辑。

这也是为什么“大型节点池”配置不能简单照搬“小型订阅”的参数。

---

# 十五、Proxy Group 数量也不要无限增加

有些配置最终会变成：

```text
PROXY
AUTO
AUTO-HK
AUTO-JP
AUTO-SG
AUTO-US
STREAMING
AI
GAME
SOCIAL
MEDIA
DOWNLOAD
EMERGENCY
BACKUP
DIRECT
...
```

代理组越来越多。

如果每个组都引用大量节点，结构就会变得复杂。

而且每个组可能还会维护：

```text
节点列表
筛选条件
健康检查
当前选择状态
```

Mihomo 的 Proxy Group 本身支持 `proxies`、`use`、健康检查等配置，因此代理组设计本身也是资源管理的一部分。

比较好的思路不是：

> 代理组越多越专业。

而是：

> **每个代理组都有明确用途。**

---

# 十六、一个值得长期保留的代理组结构

可以把：

```text
节点池
```

和：

```text
实际使用入口
```

分开。

例如：

```text
Provider
│
├── 香港节点
├── 日本节点
├── 新加坡节点
└── 美国节点
        │
        ▼
    地区策略组
        │
        ▼
    主代理组
        │
        ▼
       Rules
```

这样比：

```text
每条 Rule
↓
直接引用一个具体节点
```

更加容易维护。

详细配置结构可以参考：

[[Clash-Verge-Rev-Configuration]]

[[Proxy-Groups]]

---

# 十七、Rule Provider 也会影响整体资源使用

规则越多，意味着需要管理的数据也越多。

例如：

```text
100 条规则
```

和：

```text
50000 条规则
```

完全不是同一种配置规模。

特别是大量：

```text
GEOSITE
GEOIP
DOMAIN
IP-CIDR
```

规则集合，会让配置和匹配体系变得更加复杂。

因此规则优化并不是：

> “把规则全部删掉。”

而是：

> **删除没有实际用途的规则，避免多个 Rule Provider 重复覆盖同一范围。**

---

# 十八、规则数量多时，先找重复，而不是直接删除

例如：

```text
Provider A
包含：
example.com

Provider B
也包含：
example.com
```

再加：

```text
手工规则
example.com
```

最终形成：

```text
三个地方都在处理同一个域名
```

这不仅增加维护复杂度，也让以后排查：

```text
为什么这个域名走这个策略？
```

变得困难。

建议把规则按职责拆开：

```text
国内直连
AI
Streaming
Social
Ads
Private
Fallback
```

每个集合解决一类问题。

---

# 十九、规则优化最重要的是顺序

例如：

```yaml
rules:
  - MATCH,PROXY
  - DOMAIN-SUFFIX,example.com,DIRECT
```

这种配置虽然语法可能成立，但逻辑上很容易让后面的规则失去意义。

应该更接近：

```yaml
rules:
  - DOMAIN-SUFFIX,example.com,DIRECT
  - MATCH,PROXY
```

所以：

> 规则优化首先是逻辑优化，其次才是数量优化。

如果想系统整理规则，可以继续：

[[Rule-Based-Proxy-Configuration]]

[[Rule-Provider-Configuration]]

---

# 二十、DNS 也会产生长期状态

DNS 不是完全静态的。

如果使用：

```yaml
dns:
  enable: true
```

再配合：

```text
Fake-IP
缓存
fallback
多个 DNS 上游
```

那么运行过程中自然会产生一定状态。

特别是在：

```text
TUN
+
Fake-IP
+
大量应用
```

的情况下，DNS 层需要处理更多请求。

因此如果你观察到：

```text
开启 TUN + Fake-IP
```

以后资源占用发生变化，不要立刻认定是内存泄漏。

应该先比较：

```text
关闭 TUN
关闭 Fake-IP
减少 DNS 上游
```

之后的实际变化。

相关内容：

[[DNS-Configuration-Guide]]

[[Fake-IP-vs-Redir-Host]]

[[DNS-Leak-Protection-Setup]]

---

# 二十一、Fake-IP 并不是“内存一定更高”

Fake-IP 经常被误认为：

> Fake-IP 开启后一定更占内存。

这种说法过于简单。

真正影响资源使用的是：

```text
Fake-IP 配置
+
请求数量
+
缓存
+
运行时间
+
应用数量
```

如果只有少量网络请求，实际差异可能很小。

如果系统中有大量：

```text
浏览器
即时通讯
开发工具
游戏平台
后台服务
```

持续产生域名请求，DNS 状态规模自然会扩大。

因此优化 Fake-IP 的正确方式不是：

```text
看到内存高
↓
立即关闭 Fake-IP
```

而是：

```text
确认是否真的由 DNS 层造成
↓
再调整 fake-ip-filter / DNS 结构
```

---

# 二十二、TUN 是另一个容易被误判的地方

Mihomo 的 TUN 用于接收系统流量，并可以结合自动路由、DNS 劫持等能力。

这意味着 TUN 并不是：

```text
一个简单开关
```

而是一套网络入口机制。

例如：

```yaml
tun:
  enable: true
```

后面可能还涉及：

```text
stack
dns-hijack
auto-route
auto-redirect
auto-detect-interface
```

当前 Mihomo 文档提供 `system`、`gvisor`、`mixed` 等 TUN stack，并说明不同 stack 在网络处理路径和资源使用上存在差异。

所以：

> 如果你要做 Memory Usage Optimization，TUN 应该作为独立变量测试，而不是和 DNS、Provider、Rules 一起同时修改。

---

# 二十三、TUN stack 不要为了“性能”盲目切换

例如当前环境使用：

```yaml
tun:
  enable: true
  stack: mixed
```

如果运行正常，没有必要因为看到某篇教程说：

```text
system 更省
gvisor 更快
mixed 最好
```

就马上更换。

因为实际表现和：

```text
操作系统
防火墙
驱动
网络环境
TCP / UDP 流量比例
应用类型
```

都有关系。

更合理的做法：

```text
当前配置
↓
记录资源
↓
切换 stack
↓
重新测试
```

而不是凭经验直接判断。

---

# 二十四、GUI 内存与 Core 内存必须分开优化

这是本文最重要的一个区别。

## 如果 GUI 占用越来越高

优先考虑：

```text
页面
WebView
日志
WebSocket
界面状态
长时间运行
```

## 如果 Core 占用越来越高

优先考虑：

```text
Provider
节点
Proxy Group
Rules
DNS
TUN
连接数量
核心版本
```

两种情况完全不同。

如果你看到：

```text
Electron / WebView
```

不断上涨，就不要一味删除节点。

反过来，如果：

```text
verge-mihomo
```

明显上涨，也不要只重启 GUI。

---

# 二十五、为什么打开 GUI 以后内存可能增加？

GUI 本身需要渲染：

```text
代理组
节点
延迟
流量
日志
状态
图表
配置
```

如果你有：

```text
500 个节点
```

那么一个需要展示全部节点状态的页面，显然比：

```text
20 个节点
```

更复杂。

因此：

```text
后台运行
```

与：

```text
打开完整管理界面
```

可能不是同一种资源状态。

当前 Clash Verge Rev 的版本记录也提到，项目对页面不可见时的 Mihomo WebSocket 订阅频率做过降低处理，以减少后台资源消耗。

这说明 GUI 与 Core 的通信本身也属于资源优化的一部分。

---

# 二十六、不要长期让日志处于无限增长状态

日志对于排错非常重要。

但：

```text
长期运行
+
大量连接
+
高日志级别
```

会产生大量数据。

因此建议：

```text
正常使用
→ 合理日志级别

排查问题
→ 临时提高日志级别

问题解决
→ 恢复正常级别
```

不要把 Debug 状态永久当成生产配置。

尤其是：

```text
高并发
TUN
大量应用
大量 DNS 请求
```

的机器上，更应该避免不必要的日志噪声。

---

# 二十七、不要因为“CPU 不高”就认为内存一定正常

CPU：

```text
低
```

并不能说明：

```text
内存没有问题
```

例如：

```text
CPU 2%
RAM 1.5 GB
```

完全可能发生。

同样：

```text
CPU 30%
RAM 150 MB
```

也可能正常。

CPU 和 Memory 是两个不同的指标。

所以性能排查至少应该记录：

```text
CPU
Memory
Network
Runtime
```

如果需要更完整的性能分析，可以继续阅读：

[[Clash-Verge-Rev-Performance-Optimization]]

---

# 二十八、如何判断是不是“持续增长”？

推荐做一个非常简单的测试。

启动后记录：

```text
T+0
```

然后：

```text
T+30 min
T+1 h
T+2 h
T+4 h
T+8 h
```

例如：

```text
时间        GUI       Core

启动        120 MB    70 MB
30 min      135 MB    75 MB
1 h         145 MB    77 MB
2 h         150 MB    78 MB
4 h         151 MB    79 MB
8 h         153 MB    80 MB
```

这类曲线通常比：

```text
现在是多少？
```

更有意义。

如果：

```text
GUI
```

持续：

```text
120
150
220
350
500
800
```

那么值得进一步调查。

如果：

```text
70
90
100
98
101
99
```

则更接近正常的运行波动。

---

# 二十九、最有价值的测试：重启后是否恢复？

如果发现：

```text
运行 24 小时
内存 800 MB
```

先不要急着下结论。

记录：

```text
800 MB
```

然后：

```text
退出 Clash Verge Rev
重新启动
```

如果：

```text
重新启动 → 130 MB
```

说明：

```text
运行期间确实产生了大量状态
```

但还不能证明：

```text
一定存在内存泄漏
```

接下来要做的是：

```text
重复测试
```

例如：

```text
Day 1：130 → 400 MB
Day 2：130 → 390 MB
Day 3：130 → 420 MB
```

这时候才有比较明显的规律。

---

# 三十、为什么“重启后恢复”不代表软件一定有 Bug？

因为很多程序都会维护：

```text
缓存
连接
页面状态
网络状态
统计
日志
Provider 数据
```

随着运行时间增加：

```text
状态变多
```

是正常现象。

真正值得警惕的是：

```text
没有明显工作量增加
+
内存持续增长
+
长期不回落
+
明显影响系统
```

这时候才值得提交 Bug。

---

# 三十一、一个非常实用的排查方法：二分法

如果你的配置很复杂：

```text
Provider 5 个
节点 500 个
Rules 5000 条
TUN 开启
Fake-IP 开启
```

不要一次删光。

可以：

```text
保留一半
```

然后测试。

如果：

```text
内存增长消失
```

再检查被删除的另一半。

例如：

```text
500 个节点
↓
250 个
```

如果问题依然存在：

```text
250
↓
125
```

最终可以快速找到：

```text
问题集中在哪一批配置
```

这就是典型的二分排查。

比：

```text
一个参数一个参数试
```

效率高很多。

---

# 三十二、建立一个“最小配置”作为基准

可以使用一个非常简单的配置：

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

这个配置不是让你日常使用的。

它的作用是：

> 建立“最小资源基线”。

然后逐步加入：

```text
Provider
↓
多个节点
↓
Proxy Groups
↓
Rules
↓
DNS
↓
TUN
```

每一步记录资源变化。

这样非常容易发现：

```text
加入哪个模块以后
资源开始明显变化
```

---

# 三十三、如果最小配置正常，而完整配置异常

这其实是一个好消息。

因为说明：

```text
Clash Verge Rev
+
Mihomo
```

基础运行没有明显问题。

接下来只需要定位：

```text
完整配置中的哪个模块
```

例如：

```text
最小配置
↓
正常

加入 Provider
↓
正常

加入 Rule Provider
↓
正常

开启 TUN
↓
明显增加

```

那么下一步就应该检查 TUN，而不是重新安装 Clash Verge Rev。

---

# 三十四、Provider 优化的实际方法

假设当前：

```text
Provider A：300 节点
Provider B：250 节点
Provider C：180 节点
```

第一步：

```text
确认是否真的需要三个 Provider
```

第二步：

```text
删除长期不用的 Provider
```

第三步：

```text
对节点进行合理 filter
```

第四步：

```text
减少不必要的健康检查
```

第五步：

```text
合理设置 interval
```

第六步：

```text
避免同一个节点池被大量 Proxy Group 重复处理
```

这比直接：

```text
关闭 Provider
```

更合理。

---

# 三十五、使用 filter 不是为了“让配置看起来漂亮”

例如：

```yaml
filter: "香港|日本|新加坡"
```

真正的意义是：

```text
减少候选节点
```

让：

```text
Proxy Group
```

只看到真正需要的内容。

例如：

```text
原始 Provider
500 节点
        ↓
filter
120 节点
        ↓
Proxy Group
```

这样后续：

```text
选择
测速
展示
管理
```

都会更加清晰。

---

# 三十六、但 filter 不能写得过于复杂

例如：

```yaml
filter: "^(?=.*(HK|Hong Kong))(?=.*(01|Premium|IEPL)).*$"
```

这种表达式虽然很强，但长期维护非常痛苦。

更简单的：

```yaml
filter: "HK|Hong Kong"
```

可能反而更加可靠。

配置优化的一个原则：

> **能用简单规则表达，就不要用复杂正则。**

因为未来订阅节点命名发生变化时，复杂正则更容易导致：

```text
全部匹配不到
```

然后又变成：

[[Nodes-Not-Displayed]]

---

# 三十七、不要同时使用太多“自动测速组”

假设你有：

```text
Auto HK
Auto JP
Auto SG
Auto US
Auto Europe
Auto Asia
Auto Global
```

每一个都进行健康检查。

这时应该问：

> 我真的需要这么多自动测试吗？

如果只是：

```text
日常浏览
```

可能：

```text
一个 AUTO
+
几个地区组
```

已经足够。

配置应该服务于使用习惯，而不是为了增加功能而增加功能。

---

# 三十八、链式代理也应该单独考虑

如果你使用：

```text
Proxy Chain
```

那么流量路径可能变成：

```text
Application
 ↓
Proxy A
 ↓
Proxy B
 ↓
Internet
```

相比：

```text
Application
 ↓
Proxy A
 ↓
Internet
```

中间状态更多。

因此出现：

```text
CPU 增加
内存变化
延迟增加
```

时，需要把链式代理作为独立变量测试。

相关网络排查可以参考：

[[TUN-Mode-Not-Working]]

[[Proxy-Node-Latency-Test]]

---

# 三十九、开发环境用户尤其需要注意后台连接数量

如果你同时运行：

```text
VS Code
JetBrains IDE
Docker
Git
浏览器
终端
SSH
npm
Python
各种开发工具
```

那么 TUN 模式下可能产生大量网络连接。

此时：

```text
Clash Verge Rev
```

处理的流量规模远大于：

```text
只打开浏览器
```

所以开发环境中的内存测试必须注明：

```text
应用数量
网络连接数量
TUN 状态
```

不能直接和普通桌面环境比较。

---

# 四十、浏览器标签页也可能改变测试结果

如果你在测试：

```text
Memory Usage
```

同时浏览器打开：

```text
100 个标签页
```

那么：

```text
DNS
TCP
TLS
HTTP/3
WebSocket
```

请求数量都可能明显增加。

最终你看到：

```text
Clash Verge Rev 内存增加
```

不一定完全由配置造成。

因此做性能测试时，建议保持：

```text
测试环境稳定
```

例如：

```text
固定浏览器
固定标签页
固定 Provider
固定 TUN
固定 DNS
```

这样测试结果才有意义。

---

# 四十一、HTTP/3、QUIC 等流量也会改变资源表现

现代应用并不只有：

```text
TCP 80
TCP 443
```

还可能使用：

```text
UDP
QUIC
HTTP/3
```

如果你的配置开启：

```text
TUN
UDP
```

那么运行状态自然会和纯 TCP 环境不同。

因此排查内存问题时，不要只记录：

```text
“我开了 Clash”
```

还应该记录：

```text
TUN
UDP
DNS
节点协议
```

---

# 四十二、为什么某些代理协议更值得单独测试？

不同协议的运行路径不同。

例如：

```text
SOCKS5
Shadowsocks
VMess
VLESS
Trojan
Hysteria2
```

它们涉及的：

```text
TCP
UDP
TLS
QUIC
加密
连接管理
```

不同。

如果你发现：

```text
普通节点正常
某一种协议加入后资源明显变化
```

不要继续调整整个配置。

应该做：

```text
协议 A
↓
测试

协议 B
↓
测试
```

把协议本身作为变量。

如果使用 Hysteria2，可以继续阅读：

[[Hysteria2-Server-Setup]]

[[Hysteria2-UDP-Diagnostics]]

如果使用 Reality：

[[Reality-Configuration-Tutorial]]

---

# 四十三、版本也可能改变资源表现

软件更新不仅可能增加功能，也可能改变：

```text
GUI
WebView
Core
Provider
API
WebSocket
配置合并
```

因此：

```text
旧版本正常
↓
升级后内存行为变化
```

这是值得记录的。

当前用户仓库的 Release 页面列出了 v2.5.2，并且该版本说明包含订阅处理、配置切换、Mihomo API 通信、页面不可见时 WebSocket 订阅频率等优化。

因此如果你的问题刚好出现在版本升级之后，应该把：

```text
旧版本
新版本
Mihomo Core
配置
```

一起记录下来。

---

# 四十四、不要只升级客户端，不记录 Core 版本

提交问题时最好写：

```text
Clash Verge Rev：
Mihomo：
OS：
```

而不是只写：

```text
Clash Verge Rev 最新版
```

因为“客户端版本”与“内核版本”是不同的信息。

例如一个问题可能发生在：

```text
GUI
```

也可能发生在：

```text
Mihomo
```

没有 Core 版本，很难判断。

---

# 四十五、如果怀疑内存泄漏，应该怎样收集证据？

不要只说：

> 内存一直涨。

最好记录：

```text
Clash Verge Rev version:
Mihomo version:
OS:
Architecture:
Provider count:
Approximate proxy count:
Rule count:
TUN:
DNS mode:
Fake-IP:
Runtime:
Initial memory:
Memory after 1h:
Memory after 4h:
Memory after 12h:
Memory after 24h:
```

然后补充：

```text
GUI memory:
Core memory:
```

如果条件允许，再附：

```text
截图
日志
配置结构
```

这样一个 Bug Report 的价值会高很多。

---

# 四十六、不要上传完整订阅链接

如果你准备公开提交内存问题：

不要直接把：

```text
https://example.com/sub?token=xxxxxxxx
```

贴到 Issue。

因为订阅 URL 很可能包含：

```text
token
用户标识
认证信息
```

更安全的方式是：

```text
https://example.com/sub?token=REDACTED
```

只保留：

```text
Provider 类型
节点数量
配置结构
```

而不要公开实际凭据。

---

# 四十七、日志中应该重点找什么？

当内存异常时，可以重点关注：

```text
provider
health-check
proxy
dns
tun
websocket
error
warning
```

如果看到：

```text
Provider
```

持续重复更新，需要检查：

```text
interval
```

如果看到：

```text
health check
```

大量重复执行，则检查：

```text
health-check
lazy
interval
```

如果看到：

```text
DNS
```

大量异常请求，则检查 DNS 配置。

如果看到：

```text
WebSocket
```

相关活动异常，则应该进一步观察 GUI。

---

# 四十八、不要为了降低内存而关闭所有功能

这是另一个很容易走偏的方向。

有人看到：

```text
内存高
```

就开始：

```text
关闭 TUN
关闭 DNS
关闭 Fake-IP
关闭健康检查
删除规则
删除节点
关闭 API
```

最后：

```text
内存低了
```

但：

```text
配置也不能用了
```

这并不叫优化。

真正的优化应该是：

```text
保留功能
+
减少浪费
```

而不是：

```text
减少功能
=
减少内存
```

---

# 四十九、推荐的 Memory Optimization 优先级

如果你真的需要降低资源占用，可以按照下面顺序处理：

```text
第一层
清理不用的 Provider
        ↓
第二层
减少无意义节点
        ↓
第三层
优化 Proxy Group
        ↓
第四层
减少不必要的健康检查
        ↓
第五层
整理 Rule Provider
        ↓
第六层
检查 DNS / Fake-IP
        ↓
第七层
检查 TUN stack
        ↓
第八层
观察 GUI / WebView
        ↓
第九层
检查版本问题
        ↓
第十层
考虑 Bug / Memory Leak
```

这个顺序比直接修改高级参数安全得多。

---

# 五十、一个实际的优化案例

假设某台电脑：

```text
Provider：4
节点：650
Rule Provider：8
规则：6000+
TUN：开启
Fake-IP：开启
Proxy Group：15
```

运行一段时间以后：

```text
GUI：350 MB
Core：420 MB
```

不要直接重装。

先做：

```text
Provider 4
↓
保留 2 个真正使用的
```

然后：

```text
650 节点
↓
通过 filter 缩小到实际使用区域
```

然后：

```text
15 个 Proxy Group
↓
合并没有实际用途的组
```

再检查：

```text
健康检查
```

最后观察：

```text
GUI
Core
```

如果 Core：

```text
420 MB
↓
260 MB
```

说明优化确实影响到了 Core。

如果：

```text
GUI 350 MB
↓
350 MB
```

那么问题并不在 Core 配置。

继续调查 GUI。

这就是为什么：

> **必须先分进程，再做优化。**

---

# 五十一、一个非常重要的区别：高内存 vs 内存泄漏

可以简单理解：

## 高内存

```text
内存比较高
但是稳定
```

例如：

```text
400 MB
400 MB
405 MB
398 MB
402 MB
```

重点是：

```text
配置规模
功能数量
节点数量
规则数量
```

## 内存泄漏

```text
内存持续增长
而且没有明显停止趋势
```

例如：

```text
100 MB
200 MB
350 MB
600 MB
900 MB
1.5 GB
```

重点应该转向：

```text
版本
运行时间
GUI
Core
日志
WebSocket
长期状态
```

这两类问题的处理方式不同。

---

# 五十二、为什么“重启软件”有时候是合理方案？

如果经过测试发现：

```text
运行很久
↓
GUI 内存明显增长
↓
退出
↓
重新启动
↓
恢复
```

而且你目前使用的版本没有更好的解决办法，那么定期重启可以作为临时工作流。

尤其是：

```text
长期开机
服务器式工作站
开发机
无人值守电脑
```

可以考虑：

```text
每天 / 每几天
```

重新启动客户端。

但需要强调：

> 这属于缓解措施，不是对根因的修复。

如果是稳定可复现的异常增长，最好仍然整理信息提交 Issue。

---

# 五十三、为什么不要频繁“清空全部配置”？

如果你怀疑内存问题，直接删除：

```text
Profile
Provider
Rules
DNS
```

虽然可能暂时恢复。

但你也同时删除了：

```text
问题证据
```

以后就不知道：

```text
到底是哪一个配置导致问题
```

更好的方法是：

```text
复制当前配置
↓
建立 Debug Profile
↓
逐步减少
```

这样既可以测试，又不会破坏原始环境。

---

# 五十四、推荐建立三个 Profile

如果你经常折腾 Clash Verge Rev，可以建立：

```text
Daily
Debug
Minimal
```

### Daily

日常使用：

```text
完整 DNS
Provider
Rules
TUN
```

### Debug

用于：

```text
排错
日志
测试节点
```

### Minimal

用于：

```text
验证 Core
验证节点
验证代理组
```

当 Daily 出现问题时：

```text
Daily
↓
Debug
↓
Minimal
```

逐级排除。

---

# 五十五、内存优化和启动速度其实是两个问题

不要把：

```text
启动慢
```

直接等同于：

```text
内存高
```

启动过程中可能涉及：

```text
读取配置
加载 Provider
解析 Rules
初始化 DNS
启动 TUN
启动 GUI
连接 API
```

而内存占用是：

```text
运行时资源状态
```

两者有联系，但不是同一个指标。

如果你需要优化启动时间，可以另外阅读：

[[Clash-Verge-Rev-Startup-Optimization]]

不要为了启动速度随意删除长期运行需要的配置。

---

# 五十六、Memory Optimization 的核心原则

可以把整篇文章浓缩成几个原则。

### 原则 1：先找进程

```text
GUI？
Core？
WebView？
```

### 原则 2：先看趋势

```text
高但稳定？
还是持续增长？
```

### 原则 3：先清理无效数据

```text
Provider
节点
Proxy Groups
Rules
```

### 原则 4：不要一次改十个变量

```text
一个模块
一个测试
一个结论
```

### 原则 5：不要为了省内存把功能全部关掉

```text
优化 ≠ 删除功能
```

### 原则 6：长期增长才值得怀疑泄漏

```text
高占用 ≠ 内存泄漏
```

---

# 五十七、推荐的完整优化流程

以后如果再遇到：

> Clash Verge Rev 内存占用越来越高。

可以直接按照下面流程走：

```text
发现内存异常
      │
      ▼
确认运行时间
      │
      ▼
确认 GUI / Core
      │
      ▼
记录当前内存
      │
      ▼
检查 Provider 数量
      │
      ▼
检查节点数量
      │
      ▼
检查 Proxy Group
      │
      ▼
检查健康检查
      │
      ▼
检查 Rule Provider
      │
      ▼
检查 DNS / Fake-IP
      │
      ▼
检查 TUN
      │
      ▼
关闭 GUI 后重新观察
      │
      ▼
建立 Minimal Profile
      │
      ▼
二分配置
      │
      ▼
复现 / 不复现
      │
      ▼
判断配置问题 or 版本问题
```

---

# 五十八、最终的 Memory Usage Checklist

在完成优化之后，可以检查：

## 进程

* [ ] 已经区分 GUI 与 Mihomo Core
* [ ] 没有只看任务管理器中的总数字
* [ ] 知道真正占内存的是哪个进程

## Provider

* [ ] 删除长期不用的 Provider
* [ ] 没有设置过于频繁的更新周期
* [ ] 节点数量处于合理范围
* [ ] 健康检查不是无意义地覆盖全部节点
* [ ] 已经理解 lazy health check

## Proxy Groups

* [ ] 没有大量重复代理组
* [ ] 每个组都有实际用途
* [ ] 没有让所有 Provider 自动进入所有 Group
* [ ] filter 能够缩小候选节点

## Rules

* [ ] 删除重复规则
* [ ] 删除长期不用的 Rule Provider
* [ ] 规则顺序合理
* [ ] 没有过早使用 `MATCH`

## DNS

* [ ] DNS 上游没有无意义堆叠
* [ ] Fake-IP 配置符合实际需求
* [ ] DNS 问题没有被误认为 Core 内存问题

## TUN

* [ ] 确认确实需要 TUN
* [ ] stack 没有频繁尝试
* [ ] TUN 与 DNS 配置已经分开测试

## GUI

* [ ] 没有长期保持高日志状态
* [ ] GUI / WebView 与 Core 已经分别观察
* [ ] 长时间运行后没有持续单方向增长

## 测试

* [ ] 有启动时基线
* [ ] 有 1 小时数据
* [ ] 有 4 小时数据
* [ ] 必要时有 12～24 小时数据
* [ ] 可以复现问题
* [ ] 可以判断重启后是否恢复

---

# 五十九、推荐的 Wiki 内链结构

`Memory Usage Optimization` 不应该成为一个孤立页面。

它最适合作为整个性能类 Wiki 的一个节点：

```text
Clash Verge Rev Configuration
             │
             ├── Proxy Providers
             │       │
             │       └── Memory Usage Optimization
             │
             ├── Proxy Groups
             │       │
             │       └── Memory Usage Optimization
             │
             ├── DNS Configuration
             │       │
             │       └── Fake-IP
             │
             ├── TUN Mode
             │       │
             │       └── TUN Performance
             │
             └── Rules
                     │
                     └── Rule Provider
```

建议在 Wiki 中建立以下内链：

### 配置基础

* [[Clash-Verge-Rev-Configuration]]
* [[Mihomo-Configuration-Guide]]
* [[Import-Subscription]]

### Provider / 节点

* [[Proxy-Providers]]
* [[Nodes-Not-Displayed]]
* [[Proxy-Node-Latency-Test]]
* [[Proxy-Groups]]

### DNS

* [[DNS-Configuration-Guide]]
* [[DNS-Leak-Protection-Setup]]
* [[DoH-vs-DoT]]
* [[Fake-IP-vs-Redir-Host]]

### TUN

* [[Enable-TUN-Mode]]
* [[TUN-Mode-Not-Working]]

### Rules

* [[Rule-Based-Proxy-Configuration]]
* [[Rule-Provider-Configuration]]

### 协议

* [[Hysteria2-Server-Setup]]
* [[Hysteria2-UDP-Diagnostics]]
* [[Reality-Configuration-Tutorial]]

### 性能

* [[Clash-Verge-Rev-Performance-Optimization]]
* [[High-CPU-Usage]]
* [[Clash-Verge-Rev-Startup-Optimization]]
* [[DNS-Performance]]
* [[Proxy-Group-Optimization]]

### 排错

* [[Troubleshooting]]
* [[FAQ]]
* [[Clash-Verge-Rev-Not-Working]]

---

# 六十、建议把 Memory Usage 做成一个长期维护页面

这篇 Guide 不建议写完以后就完全不动。

因为 Memory Usage 是一个非常适合持续增加真实案例的主题。

以后可以在本文下面继续增加：

```text
## Real-World Memory Cases
```

例如：

```text
Case 01
Windows 长时间运行后 GUI 内存增长

Case 02
Linux 长时间运行后 Electron RSS 增长

Case 03
大量 Provider 导致后台资源增加

Case 04
大量节点 + 多个 url-test Group

Case 05
TUN + Fake-IP + 大量后台应用

Case 06
高频 Provider 更新

Case 07
高日志级别长期运行

Case 08
升级版本后资源表现变化
```

这种真实案例比单纯增加：

```text
“什么是内存”
“什么是 RAM”
```

更有价值。

而且每个案例都可以继续链接到独立的 Troubleshooting 页面。

---

# 六十一、如何把这个页面与 Google 搜索意图区分开？

`Memory Usage Optimization` 可以覆盖的不只是：

```text
Clash Verge Rev 内存优化
```

还可以自然覆盖一组不同的问题：

```text
Clash Verge Rev 内存占用高
Clash Verge Rev 内存越来越高
Clash Verge Rev 内存泄漏
Clash Verge Rev memory usage
Clash Verge Rev RAM usage
Clash Verge Rev 占用内存太高
Clash Verge Rev 长时间运行内存增加
Mihomo 内存占用
Clash Verge Rev 性能优化
Clash Verge Rev 长时间运行
Clash Verge Rev WebView 内存
Clash Verge Rev Electron 内存
Clash Verge Rev Provider 优化
Clash Verge Rev 节点太多
Clash Verge Rev 规则太多
```

但不要为了这些关键词单独重复写几十段定义。

更好的方式是：

```text
搜索问题
     ↓
真实场景
     ↓
诊断方法
     ↓
配置原因
     ↓
解决方案
     ↓
相关 Wiki
```

这样页面自然覆盖多个搜索意图，而不是把关键词机械地堆进正文。

---

# 六十二、最后：真正有效的内存优化是什么？

如果只记住本文的一句话：

> **不要把“Clash Verge Rev 内存高”当成一个问题，而应该把它拆成“谁占的、什么时候开始增长、为什么增长、什么配置改变后增长停止”。**

一个成熟的排查过程应该是：

```text
发现内存高
      ↓
确认 GUI / Core
      ↓
确认运行时间
      ↓
记录增长曲线
      ↓
检查 Provider
      ↓
检查节点规模
      ↓
检查 Proxy Groups
      ↓
检查健康检查
      ↓
检查 Rules
      ↓
检查 DNS
      ↓
检查 TUN
      ↓
建立 Minimal Profile
      ↓
二分配置
      ↓
判断配置问题
      │
      └────────→ 或者
                  版本 / 软件问题
```

如果最终发现：

```text
配置已经非常精简
+
Minimal Profile 也会持续增长
+
GUI 或 Core 出现稳定可复现的增长
```

那么就不要继续删除节点、关闭 DNS 或折腾 TUN。

这时候更有价值的工作是：

```text
记录版本
记录运行时间
记录内存曲线
记录进程
记录配置规模
记录复现步骤
```

然后提交一个能够复现的问题报告。

这样得到的结论，远比：

> “我把 Clash Verge Rev 重装了一遍，好像好了。”

有价值。

---

# 六十三、相关 Guide 推荐阅读

如果你的目标是建立一套完整的 Clash Verge Rev 技术 Wiki，可以按照下面的顺序继续：

```text
Clash Verge Rev Installation
        ↓
Clash Verge Rev Configuration
        ↓
Import Subscription
        ↓
Proxy Providers
        ↓
Proxy Groups
        ↓
DNS Configuration
        ↓
Fake-IP
        ↓
TUN Mode
        ↓
Rule Configuration
        ↓
Memory Usage Optimization
        ↓
CPU Usage Optimization
        ↓
Startup Optimization
        ↓
Troubleshooting
```

推荐继续阅读：

* [[Clash-Verge-Rev-Configuration]]
* [[Mihomo-Configuration-Guide]]
* [[Import-Subscription]]
* [[Proxy-Providers]]
* [[Proxy-Groups]]
* [[Nodes-Not-Displayed]]
* [[DNS-Configuration-Guide]]
* [[DoH-vs-DoT]]
* [[DNS-Leak-Protection-Setup]]
* [[Fake-IP-vs-Redir-Host]]
* [[Enable-TUN-Mode]]
* [[TUN-Mode-Not-Working]]
* [[Rule-Based-Proxy-Configuration]]
* [[Rule-Provider-Configuration]]
* [[Clash-Verge-Rev-Performance-Optimization]]
* [[High-CPU-Usage]]
* [[Clash-Verge-Rev-Startup-Optimization]]
* [[Troubleshooting]]
* [[FAQ]]