# Hysteria2 UDP Diagnostics：Hysteria 2 UDP 连通性、丢包、MTU 与 QUIC 故障排查指南

Hysteria 2 最容易让人产生误判的地方，就是：

**服务器看起来一切正常，但实际使用并不稳定。**

服务端进程在运行。

端口也在监听。

域名解析正常。

Clash Verge Rev 甚至能够显示节点。

但真正开始使用之后，却可能出现：

* 节点偶尔连接不上；
* 第一次连接等待很久；
* 网页有时打开、有时超时；
* 视频播放一段时间后突然卡住；
* 下载速度忽高忽低；
* 大文件速度不错，小请求反而很慢；
* UDP 应用完全不可用；
* TUN 模式下部分程序正常、部分程序异常；
* IPv4 正常，IPv6 偶尔超时；
* 更换网络后 Hysteria 2 表现完全不同；
* Wi-Fi 可以连接，手机热点却连接不上；
* 同一台服务器晚上速度很好，白天明显下降。

这类问题经常被简单归结为：

> “Hysteria 2 不稳定。”

实际上，这个结论通常下得太早。

Hysteria 2 建立在 QUIC 之上，而 QUIC 使用 UDP 作为底层传输。官方协议文档明确指出，Hysteria 协议基于标准 QUIC，并使用 QUIC 的 Unreliable Datagram Extension；Hysteria 的 UDP 转发也通过 QUIC Datagram 承载。

因此，一旦出现问题，就不能只看：

```text
Hysteria 2 服务有没有启动
```

而应该把整个 UDP 链路拆开来看：

```text
Clash Verge Rev
      ↓
Mihomo
      ↓
本地网络
      ↓
UDP
      ↓
公网
      ↓
云厂商网络
      ↓
服务器防火墙
      ↓
Hysteria 2
      ↓
QUIC
      ↓
目标网络
```

本文就是围绕这条链路展开。

重点不是重新讲一遍 Hysteria 2 的安装方法，而是帮助你判断：

**到底是哪一层出了问题。**

---

# 一、为什么 Hysteria 2 的 UDP 问题值得单独排查？

传统 TCP 连接出现问题时，很多人已经形成了一套比较熟悉的判断方法：

```text
ping
↓
telnet
↓
TCP 端口
↓
TLS
↓
应用层
```

但 Hysteria 2 并不是普通的 TCP 代理。

它的基础传输是：

```text
UDP
 ↓
QUIC
 ↓
Hysteria
```

因此：

```text
TCP 443 正常
```

并不能证明：

```text
UDP 443 正常
```

同样：

```text
HTTPS 网站可以打开
```

也不能证明：

```text
Hysteria 2 可以正常连接
```

这是排查时最容易踩的第一个坑。

---

# 二、先建立一个正确的故障模型

如果 Clash Verge Rev 中的 Hysteria 2 节点出现问题，可以把整个连接过程拆成六层。

```text
第一层：DNS
    ↓
第二层：UDP 可达性
    ↓
第三层：QUIC 建连
    ↓
第四层：TLS
    ↓
第五层：Hysteria 认证
    ↓
第六层：代理转发
```

如果是：

```text
DNS 错误
```

那么根本不应该继续分析 QUIC。

如果：

```text
UDP 根本到不了服务器
```

那么也没有必要修改密码。

如果：

```text
TLS 正常
认证失败
```

那就应该检查密码，而不是修改 MTU。

这就是本文最核心的原则：

> **先确定故障发生在哪一层，再修改对应参数。**

---

# 三、第一步：确认域名解析没有问题

很多所谓的“UDP 故障”，其实从 DNS 就已经开始了。

假设你的服务器使用：

```text
hy2.example.com
```

先检查：

```bash
dig +short hy2.example.com
```

或者：

```bash
nslookup hy2.example.com
```

如果服务器 IPv4 是：

```text
203.0.113.10
```

那么应该能够看到：

```text
203.0.113.10
```

如果没有返回任何结果：

```text
hy2.example.com
```

就不能继续往 UDP 方向排查。

---

# 四、同时检查 A 和 AAAA

如果你同时配置了：

```text
A
AAAA
```

建议分别检查。

IPv4：

```bash
dig A +short hy2.example.com
```

IPv6：

```bash
dig AAAA +short hy2.example.com
```

一个非常常见的问题是：

```text
A      → 正确
AAAA   → 旧服务器
```

这时候部分客户端可能优先使用 IPv6。

结果就是：

```text
IPv4 用户
正常

IPv6 用户
偶尔失败
```

甚至同一台电脑在不同网络下表现不同。

---

# 五、为什么 DNS 正确仍然不代表 UDP 正常？

假设：

```text
hy2.example.com
        ↓
203.0.113.10
```

完全正确。

这只能说明：

```text
域名 → IP
```

没有明显问题。

接下来仍然需要确认：

```text
客户端
 ↓
UDP 443
 ↓
203.0.113.10
```

是否真的可以到达服务器。

所以：

**DNS 测试通过，只能结束 DNS 这一层的排查。**

不要把它理解成“服务器网络已经正常”。

---

# 六、第二步：确认 Hysteria 2 是否真的监听 UDP

登录服务器。

执行：

```bash
sudo ss -lunp | grep 443
```

重点看：

```text
udp
```

而不是只看：

```text
tcp
```

例如你可能看到：

```text
UNCONN 0 0 0.0.0.0:443 0.0.0.0:* users:(("hysteria",pid=1234))
```

这说明：

```text
UDP 443
```

确实存在监听。

---

# 七、为什么 `ss` 是排查 Hysteria 2 时非常有价值的工具？

因为它直接回答了一个问题：

> “服务器本机有没有程序监听这个 UDP 端口？”

如果没有：

```text
UDP 443
```

那么继续检查：

```text
云安全组
MTU
QUIC
丢包
```

意义都不大。

应该先回到：

```text
Hysteria 2 服务
↓
配置文件
↓
监听地址
```

这一层。

---

# 八、检查监听地址，而不是只检查端口

例如：

```yaml
listen: 127.0.0.1:443
```

和：

```yaml
listen: :443
```

意义完全不同。

前者可能只允许本机访问。

后者则可以监听服务器网络接口。

官方服务端文档说明，`listen` 可以指定监听地址；省略地址时可以监听所有接口。

所以如果：

```text
本机测试正常
远程客户端无法连接
```

应该检查：

```text
监听地址
```

而不仅仅是：

```text
监听端口
```

---

# 九、第三步：检查 UDP 防火墙

这是最常见的问题之一。

很多服务器只放行：

```text
TCP 22
TCP 80
TCP 443
```

却忘了：

```text
UDP 443
```

如果 Hysteria 2 使用：

```text
UDP 443
```

那么防火墙必须允许对应的 UDP 流量。

---

# 十、先检查 UFW

如果服务器使用 UFW：

```bash
sudo ufw status
```

检查是否存在：

```text
443/udp
```

如果没有：

```bash
sudo ufw allow 443/udp
```

然后：

```bash
sudo ufw reload
```

再次检查：

```bash
sudo ufw status
```

---

# 十一、不要忘记云服务器安全组

这一层非常容易漏。

完整路径实际上可能是：

```text
客户端
 ↓
互联网
 ↓
云厂商边界防火墙
 ↓
安全组
 ↓
Linux 防火墙
 ↓
Hysteria 2
```

例如：

```text
UFW：允许 UDP 443
```

但：

```text
云安全组：拒绝 UDP 443
```

最终效果仍然是：

```text
UDP 不通
```

Hysteria 2 官方故障排查文档也把“服务商面板中的独立防火墙设置”列为连接超时的重要排查项。

---

# 十二、检查服务器是否真的收到 UDP

这是非常有用的一步。

如果你拥有服务器管理权限，可以使用：

```bash
sudo tcpdump -ni any udp port 443
```

然后在 Clash Verge Rev 中重新连接 Hysteria 2。

如果服务器屏幕上开始出现 UDP 数据包：

```text
client-ip.x.x.x > server-ip.443
```

说明：

**UDP 数据至少已经抵达服务器网络接口。**

这时候就可以把排查范围缩小。

---

# 十三、tcpdump 没有任何数据意味着什么？

如果执行：

```bash
sudo tcpdump -ni any udp port 443
```

然后客户端不断重连。

但服务器：

```text
完全没有任何 UDP 数据包
```

那么不要继续修改：

```text
password
TLS
QUIC window
MTU
```

因为请求很可能根本没有到服务器。

应该检查：

```text
客户端网络
↓
本地路由
↓
运营商
↓
云安全组
↓
服务器防火墙
```

这一步非常有价值。

---

# 十四、tcpdump 有数据，但 Hysteria 2 没有响应怎么办？

这时候情况就不一样了。

如果：

```text
tcpdump
↓
能看到 UDP
```

但是：

```text
Hysteria 2
↓
没有正常建立连接
```

可以继续检查：

```text
Hysteria 2 是否监听正确地址
端口是否正确
TLS 是否正确
obfs 是否匹配
客户端是否连接到正确服务器
```

换句话说：

**数据已经到了服务器，但应用层没有正确处理。**

---

# 十五、不要把 ping 当成 UDP 测试工具

这是一个非常常见的误区。

例如：

```bash
ping hy2.example.com
```

成功。

只能证明：

```text
ICMP
```

路径基本可用。

并不能证明：

```text
UDP 443
```

可用。

反过来：

```text
ping 不通
```

也不能直接证明：

```text
UDP 443 不通
```

因为网络设备可能单独限制 ICMP。

所以：

> **ICMP、TCP、UDP 是三种不同的测试维度。**

---

# 十六、TCP 443 测试也不能代替 UDP 443

例如：

```bash
nc -vz hy2.example.com 443
```

这个测试主要针对 TCP。

如果显示：

```text
succeeded
```

也不能说明：

```text
Hysteria 2 UDP 443
```

正常。

Hysteria 2 的底层协议是 QUIC，而 QUIC 使用 UDP。

因此排查时一定要把：

```text
TCP 443
```

和：

```text
UDP 443
```

分开。

---

# 十七、第四步：检查 UDP 是否存在明显丢包

UDP 最大的问题之一是：

**它本身不会像 TCP 那样提供传统的可靠字节流。**

所以网络中的丢包、拥塞和 MTU 问题可能更加直接地影响 QUIC。

但这里有一个容易误解的地方：

> Hysteria 2 并不能“消灭 UDP 丢包”。

官方关于 HTTP/3 的说明也特别强调，Hysteria 可以针对自身传输进行优化，但不能降低底层 UDP 本身的丢包率。

因此：

```text
UDP 本身很差
```

并不会因为换成 Hysteria 2 就自动变成：

```text
UDP 完美
```

---

# 十八、为什么 UDP 丢包会表现成“网页偶尔卡住”？

因为用户看到的不是：

```text
UDP 丢了一个包
```

而可能是：

```text
网页加载停顿
视频缓冲
API 请求超时
DNS 请求重试
连接建立变慢
```

最终表现成：

> “今天这个节点怎么忽快忽慢？”

实际上，底层可能只是：

```text
丢包率增加
```

或者：

```text
网络抖动增加
```

---

# 十九、延迟低不代表 UDP 质量好

例如：

```text
Ping：
40 ms
```

看起来非常漂亮。

但如果：

```text
UDP：
存在明显丢包
```

实际使用仍然可能很差。

因此网络质量至少应该拆成：

```text
Latency
Packet Loss
Jitter
Throughput
```

四个维度。

---

# 二十、什么是 Jitter？

Jitter 可以简单理解为：

**延迟变化的程度。**

例如连续数据包：

```text
40 ms
41 ms
39 ms
42 ms
40 ms
```

这种情况通常比较稳定。

如果变成：

```text
35 ms
120 ms
48 ms
300 ms
41 ms
180 ms
```

即使平均延迟不算特别高：

**实际使用也可能非常难受。**

尤其是：

* 视频；
* 实时通信；
* 游戏；
* 高频小请求；
* 长时间连接；

这些场景对抖动比较敏感。

---

# 二十一、如何区分“延迟高”和“延迟不稳定”？

不要只测试一次。

建议连续观察。

例如：

```bash
ping -c 50 服务器IP
```

关注：

```text
min
avg
max
packet loss
```

如果：

```text
avg = 50ms
max = 300ms
```

就应该进一步关注：

```text
网络抖动
```

而不是只看：

```text
平均 50ms
```

---

# 二十二、第五步：检查 MTU

UDP / QUIC 排查中，MTU 是一个很值得关注的变量。

MTU 可以简单理解为：

**一条网络路径能够在不进行额外分片的情况下承载的数据包大小上限。**

如果实际路径的 MTU 比你预期的小：

```text
客户端
↓
网络
↓
某个中间设备
↓
服务器
```

就可能出现：

```text
大包异常
小包正常
```

这也是为什么有些问题非常奇怪：

```text
登录正常
网页文字正常
大文件或某些应用异常
```

---

# 二十三、为什么 MTU 问题特别难发现？

因为它通常不是：

```text
完全无法连接
```

而是：

```text
部分数据正常
部分数据异常
```

例如：

```text
TLS 握手
正常

小网页
正常

某些大响应
卡住
```

这种情况非常容易被误判成：

```text
服务器不稳定
```

---

# 二十四、不要看到 MTU 问题就立即修改所有 QUIC 参数

Hysteria 2 当前服务端配置中包含：

```yaml
quic:
  disablePathMTUDiscovery: false
```

以及多个流和连接接收窗口参数。官方文档明确建议，除非非常清楚这些参数的作用，否则不要随意修改默认 QUIC 窗口；默认流和连接接收窗口分别为 8 MB 和 20 MB。

所以排查 MTU 时：

**先确认路径问题，再决定是否修改参数。**

不要把：

```text
MTU
+
窗口
+
拥塞控制
+
带宽
```

全部一起修改。

---

# 二十五、一个很有价值的判断：小流量正常，大流量异常

如果你发现：

```text
节点可以连接
网页首页可以打开
但是大文件下载经常中断
```

可以优先考虑：

```text
MTU
UDP 丢包
路径质量
拥塞
服务器出口
```

而不是第一时间重新生成密码。

---

# 二十六、第六步：检查服务器 UDP 缓冲区

如果服务器流量较大，Linux UDP socket buffer 也值得关注。

可以查看：

```bash
sysctl net.core.rmem_max
sysctl net.core.wmem_max
```

不同 Linux 内核和发行版的默认值可能不同。

不要直接复制网上所谓的：

```text
最大值配置
```

然后把所有参数设置到极大。

因为：

**缓冲区越大不等于延迟越低。**

---

# 二十七、为什么 UDP Buffer 太小可能产生问题？

当大量 UDP 数据进入服务器时：

```text
网络接口
 ↓
内核 UDP 缓冲
 ↓
应用程序
```

如果接收端处理速度跟不上：

```text
缓冲空间不足
```

可能导致数据包被丢弃。

这类问题尤其容易在：

```text
高带宽
高并发
高峰流量
```

场景下出现。

---

# 二十八、查看 Linux 是否出现 UDP 丢弃

可以尝试：

```bash
netstat -su
```

或者：

```bash
cat /proc/net/snmp
```

不同发行版输出会有所不同。

重点关注 UDP 统计中的：

```text
packet receive errors
receive buffer errors
```

等指标。

如果这些数字持续增长，就值得继续检查：

```text
UDP buffer
CPU
网卡
内核
应用处理能力
```

---

# 二十九、不要把所有 UDP errors 都归咎于 Hysteria 2

系统里的 UDP 错误统计是：

**整个主机网络栈的统计。**

如果服务器还运行：

```text
Docker
DNS
WireGuard
其他 UDP 服务
```

那么这些统计不一定全部来自 Hysteria 2。

所以：

```text
UDP errors 增加
```

只能作为线索。

还需要结合：

```text
tcpdump
Hysteria 日志
CPU
网络流量
```

一起判断。

---

# 三十、第七步：检查 QUIC 是否真正建立

Hysteria 2 使用 QUIC。

所以当：

```text
UDP 包能够抵达服务器
```

之后，还要继续确认：

```text
QUIC handshake
```

是否正常。

如果：

```text
UDP 有数据
```

但是：

```text
TLS / QUIC 建连始终失败
```

就需要重点检查：

```text
SNI
证书
ALPN
obfs
服务器版本
客户端版本
```

---

# 三十一、TLS 错误和 UDP 阻断不是一回事

例如客户端提示：

```text
x509: certificate signed by unknown authority
```

说明客户端已经走到了：

```text
TLS 证书验证
```

这个阶段。

官方故障排查文档将自签名证书、缺少受信任 CA 等列为此类错误的常见原因。

因此：

**如果已经出现明确的证书错误，就不要继续折腾 UDP 防火墙。**

这说明至少已经走得更远了。

---

# 三十二、Timeout 和 Authentication Failed 的意义完全不同

### Timeout

例如：

```text
connect error: timeout
```

优先检查：

```text
服务器
端口
防火墙
DNS
UDP
网络路径
```

官方故障排查文档也将服务器未运行、端口被防火墙阻塞、地址错误、监听网络不可访问、DNS 错误以及混淆配置错误列为常见原因。

---

### Authentication Failed

例如：

```text
authentication error
```

则更应该检查：

```text
密码
用户名密码
连接到的服务器
认证方式
```

官方文档也将错误凭据和服务端认证配置错误列为主要原因。

---

# 三十三、这就是为什么“看错误信息”比盲目重装重要

例如：

```text
Timeout
```

和：

```text
Authentication Failed
```

实际上已经给了你完全不同的方向。

可以简单理解成：

```text
Timeout
→ 先查网络

TLS Error
→ 先查证书

Authentication Error
→ 先查密码

Connected but websites fail
→ 查 DNS / Rule / Destination
```

---

# 三十四、第八步：检查 UDP Relay 是否被关闭

Hysteria 2 服务端存在：

```yaml
disableUDP: false
```

这一配置。

官方完整服务端配置说明：

```text
disableUDP: true
```

时会禁用 UDP 转发，只保留 TCP；`udpIdleTimeout` 则用于控制 UDP 会话在无流量时保持本地 UDP 端口的时间。

所以如果你遇到：

```text
TCP 网站正常
UDP 应用异常
```

需要检查服务端是否意外设置：

```yaml
disableUDP: true
```

---

# 三十五、为什么 TCP 正常但 UDP 应用不正常？

因为 Hysteria 2 实际上存在：

```text
TCP proxy
```

和：

```text
UDP proxy
```

两个不同的数据方向。

如果：

```text
TCP 转发
正常
```

并不能推出：

```text
UDP 转发
正常
```

尤其是：

* DNS；
* QUIC；
* 游戏；
* 实时应用；
* UDP API；

这些应用可能更依赖 UDP 转发。

---

# 三十六、Hysteria 2 的 UDP Relay 与客户端本地 UDP 不是同一件事

整个链路可以是：

```text
应用
 ↓
Clash Verge Rev
 ↓
Mihomo
 ↓
Hysteria2 QUIC
 ↓
服务器
 ↓
目标 UDP 服务
```

这里至少存在两段不同的 UDP 概念：

```text
客户端 → Hysteria2 Server
```

以及：

```text
Hysteria2 Server → 目标 UDP 服务
```

前一段是：

**Hysteria 2 的 QUIC 传输。**

后一段则是：

**代理服务器代替客户端访问目标 UDP 服务。**

排查时不要把两者混在一起。

---

# 三十七、一个非常典型的错误判断

假设：

```text
Clash Verge Rev
```

能够连接 Hysteria 2。

但是：

```text
某个 UDP 应用
```

无法使用。

很多人会直接说：

> “Hysteria 2 的 UDP 不行。”

实际上可能是：

```text
客户端 → Server
正常

Server → Target UDP
异常
```

这时候应该检查：

```text
服务器出口
目标 UDP 地址
服务器网络
UDP relay
```

而不是重新检查客户端节点密码。

---

# 三十八、第九步：检查 UDP Idle Timeout

Hysteria 2 服务端有：

```yaml
udpIdleTimeout: 60s
```

这样的配置。

官方定义是：

**UDP 会话在没有流量时，服务器保持对应本地 UDP 端口的时间。**

这个概念和 NAT 的 UDP session timeout 比较接近。

因此某些应用：

```text
发送数据
↓
长时间静默
↓
再次发送
```

可能需要重新建立 UDP 会话。

---

# 三十九、为什么“刚开始正常，过一会儿再操作就异常”值得关注 Idle Timeout？

例如：

```text
打开应用
正常
```

然后：

```text
放置 2 分钟
```

再次操作：

```text
连接失败
```

这类问题就值得检查：

```text
UDP Idle Timeout
NAT Timeout
客户端连接保持策略
```

而不是简单地判断：

```text
服务器不稳定
```

---

# 四十、不要为了保持所有 UDP 会话永久存在而无限增大 timeout

UDP 会话越多：

```text
服务器资源
NAT 状态
连接表
```

都会增加。

所以：

```text
timeout 越大
```

并不自动等于：

```text
性能越好
```

需要结合实际应用决定。

---

# 四十一、第十步：检查 TUN 模式带来的变化

如果你使用 Clash Verge Rev：

```text
普通系统代理
```

和：

```text
TUN 模式
```

网络路径可能完全不同。

例如：

```text
普通代理：

浏览器
 ↓
HTTP / SOCKS
 ↓
Mihomo
```

TUN：

```text
应用
 ↓
虚拟网卡
 ↓
Mihomo TUN
 ↓
DNS / Rules
 ↓
Hysteria2
```

因此：

**Hysteria 2 在普通代理模式正常，并不代表 TUN 模式一定正常。**

---

# 四十二、为什么 TUN 模式更容易暴露 UDP 问题？

因为 TUN 会接管更多类型的流量。

例如：

```text
TCP
UDP
DNS
IPv4
IPv6
```

都可能进入代理处理路径。

这意味着：

```text
DNS
路由
Fake-IP
UDP
```

之间的关系更加复杂。

---

# 四十三、TUN 下出现“只有某些应用不能用”怎么办？

先不要怀疑服务器。

可以先测试：

```text
浏览器
正常
```

然后：

```text
普通 TCP 应用
正常
```

最后：

```text
UDP 应用
异常
```

如果结果是这样：

优先检查：

```text
TUN UDP
DNS
Rule
应用自己的网络协议
```

---

# 四十四、Fake-IP 与 UDP 排查有什么关系？

Fake-IP 本身不是 Hysteria 2 的 UDP 参数。

但在 Clash Verge Rev / Mihomo 中：

```text
DNS
 ↓
Fake-IP
 ↓
TUN
 ↓
代理
```

可能改变应用最初看到的目标地址。

于是：

```text
客户端知道域名
```

和：

```text
客户端只知道一个 IP
```

会产生不同的处理路径。

Hysteria 2 服务端本身也提供协议嗅探功能，可以从 HTTP Host、TLS SNI、QUIC SNI 等信息中恢复目标域名；官方文档特别提到，在 TUN 等场景下，客户端和服务器可能因为解析不同而得到不同 IP，域名规则因此可能无法直接匹配。

这也是为什么：

**UDP 故障排查不能只盯着 UDP。**

---

# 四十五、服务端 Sniff 并不是“解决所有 DNS 问题”的按钮

Hysteria 2 支持：

```yaml
sniff:
  enable: true
```

并可以针对 TCP / UDP 端口进行嗅探。官方文档列出的支持协议包括 HTTP、TLS 和 QUIC。

但不要把：

```text
sniff
```

理解成：

```text
DNS 修复器
```

它解决的是：

**从协议上层信息中识别目标域名。**

和：

```text
DNS Server
DNS Leak
DNS Resolution
```

不是完全相同的问题。

---

# 四十六、第十一步：检查 IPv4 和 IPv6 是否表现一致

如果：

```text
IPv4
正常

IPv6
异常
```

这是一个非常有价值的线索。

可以分别测试服务器：

```bash
curl -4 https://example.com
```

和：

```bash
curl -6 https://example.com
```

如果：

```text
-4 正常
-6 超时
```

说明服务器自身 IPv6 出口可能存在问题。

---

# 四十七、为什么 IPv6 问题经常被误认为是 UDP 问题？

因为最终表现可能都是：

```text
Timeout
```

例如：

```text
域名
 ↓
AAAA
 ↓
IPv6
 ↓
目标网络
 ↓
超时
```

用户看到的只是：

```text
网站打不开
```

但 Hysteria 2 本身可能完全正常。

因此：

**看到 Timeout，不要自动把所有问题归类成 UDP。**

---

# 四十八、一个很实用的排查方法：强制 IPv4

在测试阶段，可以临时让客户端优先使用 IPv4。

如果这样：

```text
问题消失
```

那么继续排查：

```text
IPv6 DNS
IPv6 Route
AAAA
服务器 IPv6
目标站点 IPv6
```

这比反复修改 Hysteria 2 参数有效得多。

---

# 四十九、第十二步：检查 MTU 的典型症状

可以把 MTU 问题简单记成：

```text
小包：
正常

大包：
异常
```

或者：

```text
短连接：
正常

持续传输：
偶发卡顿
```

或者：

```text
某些网站：
正常

某些网站：
打开后一直转圈
```

如果出现这种模式：

**MTU 值得进入排查列表。**

---

# 五十、不要看到“QUIC”就立即把 MTU 调成某个固定值

网上经常会看到：

```text
MTU = 1280
```

或者：

```text
MTU = 1400
```

然后告诉所有人照抄。

这是不合理的。

不同网络：

```text
家庭宽带
移动网络
企业网络
IPv4
IPv6
PPPoE
VPN
云服务器
```

路径 MTU 都可能不同。

所以：

**MTU 是测试出来的，不是背出来的。**

---

# 五十一、路径 MTU 和网卡 MTU 不是一回事

例如：

```bash
ip link
```

看到：

```text
mtu 1500
```

只说明：

**本机接口配置为 1500。**

并不证明：

```text
客户端
 ↓
ISP
 ↓
Internet
 ↓
VPS
```

整条路径都支持 1500。

中间可能存在：

```text
更小 MTU
```

的链路。

---

# 五十二、第十三步：观察服务器 CPU 和网络流量

如果问题只在高负载时出现：

```text
白天：
正常

高峰：
卡顿
```

可以同时观察：

```bash
top
```

以及：

```bash
sar -n DEV 1
```

如果安装了：

```text
iftop
nload
vnstat
```

也可以观察网络流量。

目标不是为了找一个“神奇数字”。

而是确认：

```text
问题出现时
CPU 是否升高？
带宽是否跑满？
UDP errors 是否增加？
```

---

# 五十三、CPU 跑满时，UDP 问题可能是什么表现？

可能出现：

```text
连接建立慢
延迟抖动
吞吐下降
丢包增加
```

因为：

```text
网络包
 ↓
内核
 ↓
应用
```

处理本身需要 CPU。

如果服务器已经：

```text
100% CPU
```

那么再继续调 QUIC 参数通常不是正确方向。

---

# 五十四、带宽跑满时，不要急着怪 Hysteria 2

例如：

```text
服务器出口：
100 Mbps
```

而当前：

```text
总流量：
98 Mbps
```

这时候某个新连接：

```text
速度只有 5 Mbps
```

很可能只是：

```text
出口容量已经接近饱和
```

而不是：

```text
Hysteria 2 UDP 故障
```

---

# 五十五、为什么“速度忽高忽低”特别需要结合时间观察？

因为线路拥塞不是静态的。

例如：

```text
09:00
250 Mbps

14:00
120 Mbps

20:00
60 Mbps

03:00
400 Mbps
```

如果服务器本身配置没有变化：

那么更应该怀疑：

```text
线路拥塞
运营商路径
对端网络
出口资源
```

而不是 YAML。

---

# 五十六、第十四步：区分服务器问题和客户端网络问题

这是实际排查中最有价值的一步。

假设：

```text
电脑 A
连接正常

电脑 B
连接异常
```

那么服务器本身可能没问题。

反过来：

```text
电脑 A
异常

电脑 B
异常

手机网络
也异常
```

才更值得怀疑：

```text
服务器
```

所以最好至少测试两种网络：

```text
固定宽带
+
移动热点
```

---

# 五十七、为什么移动网络测试很有价值？

因为它和家庭宽带通常不是同一条网络路径。

例如：

```text
家庭宽带
↓
ISP A
↓
Internet
↓
VPS
```

而手机：

```text
移动网络
↓
运营商 B
↓
Internet
↓
VPS
```

如果只有其中一种网络失败：

**线路差异就是非常重要的线索。**

---

# 五十八、不要只在服务器所在地测试

如果服务器在：

```text
东京
```

而客户端也在：

```text
东京
```

测试正常。

并不代表：

```text
新加坡
美国
欧洲
```

的用户也会正常。

UDP 路由是实际网络路径问题。

因此，如果你的 Wiki 是给其他用户看的，最好强调：

> **Hysteria 2 的 UDP 表现具有明显的网络环境依赖。**

---

# 五十九、第十五步：检查是否存在端口级 UDP 限制

有些网络环境：

```text
UDP 53
正常

UDP 443
异常
```

也有可能：

```text
UDP 443
正常

其他 UDP 端口
异常
```

所以：

**不要用一个 UDP 端口的结果推断整个 UDP 网络。**

---

# 六十、为什么 Hysteria 2 默认使用 443 并不意味着 443 永远最好？

443 的确是一个常见选择。

但实际效果仍然取决于：

```text
网络环境
服务器
防火墙
运营商
路径
```

如果你的环境：

```text
UDP 443
明显异常
```

可以在合法、合规的网络环境下进行其他端口测试。

不过测试时应该保持：

```text
服务端
安全组
防火墙
客户端
```

四者一致。

---

# 六十一、端口跳跃出现问题时怎么排查？

如果使用了端口跳跃，不要只检查：

```text
单个 443
```

还需要确认：

```text
整个端口范围
```

是否被：

```text
云安全组
Linux 防火墙
上游网络
```

允许。

Mihomo 当前 Hysteria2 配置支持 `ports` 和 `hop-interval`，而官方客户端文档也提供了对应的端口跳跃传输配置。

---

# 六十二、第一次部署为什么不建议直接开启端口跳跃？

因为问题会从：

```text
一个 UDP 端口
```

变成：

```text
一组 UDP 端口
```

排查范围明显扩大。

正确顺序应该是：

```text
单端口
↓
确认稳定
↓
记录基准
↓
再考虑端口跳跃
```

---

# 六十三、第十六步：检查 Obfuscation 是否导致连接失败

Hysteria 2 默认行为与 HTTP/3 / QUIC 密切相关。

如果网络环境本身对 QUIC / HTTP/3 有特殊限制，可以考虑使用相应的混淆功能；官方客户端文档也明确说明，混淆需要客户端和服务器使用一致的密码。

但这里有一个非常重要的排查原则：

**如果原本没有使用 obfs，就不要为了排查 UDP 问题突然加入 obfs。**

否则：

```text
UDP 问题
+
obfs 配置问题
```

会同时出现。

---

# 六十四、如果开启 obfs 后突然不能连接

优先检查：

```text
Server obfs type
Server obfs password
Client obfs type
Client obfs password
```

尤其是：

```text
password
```

和：

```text
obfs-password
```

不要混淆。

它们承担的作用不同。

---

# 六十五、第十七步：检查服务器内核

Hysteria 2 官方故障排查文档提到，某些旧 Linux 内核环境可能造成连接问题，并特别提到 CentOS 7 的已知问题。

可以查看：

```bash
uname -a
```

或者：

```bash
uname -r
```

如果服务器运行的是非常老的系统：

```text
老旧发行版
老旧内核
```

不要把所有问题都归因于 Hysteria 2。

---

# 六十六、第十八步：检查 443 端口权限问题

如果日志出现：

```text
bind: permission denied
```

这不是 UDP 网络故障。

这是：

**进程没有权限绑定目标端口。**

官方故障排查文档给出的处理方式包括使用 root 运行，或者为程序授予 `cap_net_bind_service` 能力。

例如：

```bash
sudo setcap cap_net_bind_service=+ep /usr/local/bin/hysteria
```

然后再重新启动服务。

---

# 六十七、第十九步：检查端口是否被其他服务占用

如果出现：

```text
bind: address already in use
```

先执行：

```bash
sudo ss -lunp | grep :443
```

或者：

```bash
sudo lsof -nP -iUDP:443
```

确认到底是谁占用了：

```text
UDP 443
```

常见情况包括：

```text
旧的 Hysteria 进程
其他代理程序
HTTP/3 服务
测试进程
```

---

# 六十八、第二十步：检查服务重启后是否恢复

有些问题：

```text
重启 Hysteria
正常
```

过几个小时：

```text
又异常
```

这时候重点就不是：

```text
配置能不能启动
```

而是：

```text
长期运行
```

可以观察：

```bash
sudo journalctl -u hysteria-server --since "1 hour ago"
```

或者：

```bash
sudo journalctl -u hysteria-server --since today
```

寻找：

```text
restart
error
panic
timeout
```

等信息。

---

# 六十九、不要只看最后一条日志

如果服务刚刚重启：

```text
systemctl status
```

可能显示：

```text
active (running)
```

看起来一切正常。

但过去一小时可能发生过：

```text
多次崩溃
多次自动重启
```

所以排查长期稳定性时：

**历史日志比当前状态更有价值。**

---

# 七十、第二十一步：建立自己的 UDP 基准测试

如果你经常维护服务器，建议不要每次出问题才开始测试。

可以建立一份简单记录：

```text
日期：
网络：
客户端：
服务器：
延迟：
丢包：
下载：
上传：
IPv4：
IPv6：
UDP：
备注：
```

例如：

```text
2026-08-17
Singapore Wi-Fi
Clash Verge Rev
VPS-A
42 ms
0.3%
210 Mbps
80 Mbps
IPv4 OK
IPv6 OK
UDP OK
晚高峰略有抖动
```

以后出现：

```text
速度只有 80 Mbps
```

就可以与历史数据比较。

---

# 七十一、为什么历史基准比“感觉”更可靠？

因为网络问题非常容易受到：

```text
时间
天气
运营商
服务器负载
目标网站
```

等因素影响。

如果没有基准：

```text
今天慢
```

只能凭感觉。

如果有历史数据：

```text
平时 200 Mbps
今天 60 Mbps
```

就能明确知道：

**确实发生了明显变化。**

---

# 七十二、一个简单的诊断矩阵

| 现象                   | DNS     | UDP   | TLS  | 认证  | MTU | 服务器出口 |
| -------------------- | ------- | ----- | ---- | --- | --- | ----- |
| 完全 Timeout           | 可能      | 高概率   | 可能   | 低概率 | 低概率 | 可能    |
| TLS 错误               | 低概率     | 已经有通信 | 高概率  | 低概率 | 低概率 | 低概率   |
| Authentication Error | 低概率     | 已建立   | 已建立  | 高概率 | 低概率 | 低概率   |
| 节点 Connected         | 已通过部分流程 | 基本正常  | 基本正常 | 正常  | 未知  | 未知    |
| 小网页正常，大下载异常          | 低概率     | 可能    | 低概率  | 低概率 | 高概率 | 高概率   |
| 只有 UDP 应用异常          | 低概率     | 高概率   | 低概率  | 低概率 | 可能  | 可能    |
| IPv4 正常、IPv6 异常      | 高概率     | 可能    | 可能   | 低概率 | 低概率 | 高概率   |
| 晚高峰明显变慢              | 低概率     | 高概率   | 低概率  | 低概率 | 可能  | 高概率   |

这个表的目的不是告诉你：

**一个现象只有一个原因。**

而是帮助你确定：

**下一步应该先查哪里。**

---

# 七十三、最值得掌握的服务器诊断命令

如果只记住几个命令，可以保留下面这些。

检查 DNS：

```bash
dig +short hy2.example.com
```

检查监听：

```bash
sudo ss -lunp | grep 443
```

查看防火墙：

```bash
sudo ufw status
```

查看服务：

```bash
sudo systemctl status hysteria-server
```

查看日志：

```bash
sudo journalctl -u hysteria-server -n 100 --no-pager
```

实时查看日志：

```bash
sudo journalctl -u hysteria-server -f
```

抓 UDP：

```bash
sudo tcpdump -ni any udp port 443
```

查看 UDP 统计：

```bash
netstat -su
```

查看内核：

```bash
uname -r
```

查看资源：

```bash
top
```

这些工具已经可以覆盖相当大一部分 Hysteria 2 UDP 故障。

---

# 七十四、不要在故障时同时执行十个修改

这是实际维护中最重要的经验之一。

错误方式：

```text
改 MTU
+
改 DNS
+
换端口
+
开启 obfs
+
改 up/down
+
改 QUIC window
+
改 IPv6
+
重启服务器
```

最后：

```text
好像恢复了
```

但你不知道到底是什么起作用。

更好的方式：

```text
记录当前状态
↓
修改一个变量
↓
测试
↓
记录结果
↓
决定下一步
```

这样才能真正定位问题。

---

# 七十五、推荐的 Hysteria 2 UDP 排查顺序

如果现在 Clash Verge Rev 中显示：

```text
Hysteria2
连接失败
```

可以严格按照下面顺序走。

```text
1. DNS
↓
2. 服务进程
↓
3. UDP 监听
↓
4. 云安全组
↓
5. Linux 防火墙
↓
6. tcpdump
↓
7. QUIC / TLS
↓
8. authentication
↓
9. UDP relay
↓
10. MTU
↓
11. UDP loss
↓
12. IPv4 / IPv6
↓
13. TUN
↓
14. DNS / Rules
↓
15. 性能与线路
```

这套顺序的核心逻辑是：

**从最基础的连通性逐渐向应用层深入。**

---

# 七十六、一个特别实用的“二分法”排查

假设：

```text
Clash Verge Rev
连接失败
```

第一问：

> 服务器能不能看到 UDP 数据？

执行：

```bash
sudo tcpdump -ni any udp port 443
```

### 看不到

问题集中在：

```text
客户端
网络
DNS
安全组
防火墙
路由
```

### 能看到

问题进一步集中在：

```text
Hysteria 2
QUIC
TLS
认证
obfs
```

这就是一个非常简单的二分法。

---

# 七十七、再做一次二分

如果服务器已经可以看到：

```text
UDP
```

再看 Hysteria 日志。

### 日志完全没有成功认证

检查：

```text
TLS
SNI
obfs
版本
```

### 已经认证成功

那么服务端入口基本已经正常。

接下来检查：

```text
代理转发
DNS
目标网络
IPv4 / IPv6
```

---

# 七十八、为什么这种方法比“换节点”更有价值？

换节点只能告诉你：

```text
另一个节点可能正常
```

却无法回答：

```text
原节点到底哪里有问题？
```

而 UDP Diagnostics 的目标就是：

**把“不能用”变成一个可以定位的技术问题。**

例如最终得到：

```text
UDP 到达服务器
↓
TLS 正常
↓
认证正常
↓
DNS 正常
↓
IPv6 超时
```

这时候问题就已经非常明确：

**不是 Hysteria 2 UDP 故障，而是 IPv6 路径问题。**

---

# 七十九、Hysteria 2 UDP 正常之后，还需要测试什么？

至少建议测试：

```text
网页
下载
视频
DNS
长连接
UDP 应用
IPv4
IPv6
TUN
```

不要只测试：

```text
节点 Connected
```

因为：

```text
Connected
```

只能证明：

**代理入口已经建立。**

并不代表：

```text
所有目标流量
```

都正常。

---

# 八十、为什么长时间测试很重要？

有些问题：

```text
连接 1 分钟
完全正常
```

但是：

```text
运行 2 小时
开始出现卡顿
```

可能涉及：

```text
UDP session
idle timeout
服务器负载
内存
出口拥塞
线路波动
```

所以稳定性测试至少应该包含：

```text
短测试
+
长连接
```

---

# 八十一、不要把一次测速结果当成最终答案

例如：

```text
第一次：
300 Mbps
```

第二次：

```text
150 Mbps
```

第三次：

```text
280 Mbps
```

这不一定代表 Hysteria 2 在随机变速。

可能只是：

```text
测速服务器
线路
服务器负载
网络拥塞
```

不同。

因此更建议：

```text
多个时间点
多个目标
多个网络
```

进行测试。

---

# 八十二、性能问题应该和连通性问题分开

这是本文最想强调的一点。

### 连通性问题：

```text
完全连接不上
```

重点：

```text
DNS
UDP
防火墙
TLS
认证
```

### 性能问题：

```text
可以连接，但是慢
```

重点：

```text
丢包
RTT
Jitter
MTU
CPU
带宽
拥塞
线路
```

不要用：

```text
性能优化
```

去解决：

```text
基础连通性
```

也不要用：

```text
重新安装
```

去解决：

```text
线路拥塞
```

---

# 八十三、一个适合实际使用的最终检查表

部署完成后，如果 Hysteria 2 出现 UDP 问题，可以逐项确认：

* [ ] 域名解析到了正确服务器
* [ ] A 记录正确
* [ ] AAAA 记录没有指向旧服务器
* [ ] Hysteria 2 服务正在运行
* [ ] UDP 端口正在监听
* [ ] 监听地址允许外部访问
* [ ] 云安全组开放 UDP
* [ ] Linux 防火墙开放 UDP
* [ ] tcpdump 能看到客户端 UDP 数据
* [ ] 服务端日志能够看到连接
* [ ] TLS 证书有效
* [ ] SNI 正确
* [ ] 客户端和服务端认证信息一致
* [ ] obfs 两端配置一致
* [ ] UDP relay 没有被关闭
* [ ] UDP session timeout 符合应用场景
* [ ] 没有明显 UDP 丢包
* [ ] 没有明显 Jitter
* [ ] MTU 没有异常
* [ ] CPU 没有持续跑满
* [ ] 服务器出口没有长期饱和
* [ ] IPv4 正常
* [ ] IPv6 已单独验证
* [ ] Clash Verge Rev 普通代理模式正常
* [ ] Clash Verge Rev TUN 模式已经单独测试
* [ ] DNS 配置正常
* [ ] Rule 没有错误匹配
* [ ] 长时间连接稳定

---

# 八十四、最后给 Hysteria 2 UDP Diagnostics 一个简单结论

Hysteria 2 的 UDP 问题，最怕的不是复杂。

而是：

**所有问题看起来都像“节点不稳定”。**

实际上：

```text
节点连接失败
```

可能是：

```text
DNS
```

也可能是：

```text
UDP
```

也可能是：

```text
安全组
```

也可能是：

```text
TLS
```

也可能是：

```text
认证
```

而：

```text
节点能连接，但是速度慢
```

又可能变成：

```text
丢包
Jitter
MTU
服务器出口
线路拥塞
CPU
```

如果是：

```text
网页正常
UDP 应用异常
```

则还应该继续检查：

```text
UDP Relay
TUN
Fake-IP
DNS
目标 UDP 服务
```

所以真正有效的诊断方式不是：

> “换一个配置试试。”

而是：

```text
先确认数据有没有到服务器
        ↓
再确认 Hysteria 有没有收到
        ↓
再确认 QUIC / TLS 有没有建立
        ↓
再确认认证有没有成功
        ↓
再确认 UDP Relay
        ↓
最后才检查 MTU、丢包、性能和线路
```

当你能够按照这个顺序排查时，Hysteria 2 的大多数 UDP 问题都会从一个模糊的“节点不好用”，变成一个可以明确定位的网络问题。

---

# 下一部分

如果已经掌握 Hysteria 2 的 UDP 基础诊断，下一篇不建议继续重复端口和防火墙内容。

更适合继续深入：

* [[Hysteria2-Performance-Optimization]]
* [[Hysteria2-Troubleshooting]]
* [[Hysteria2-TLS-Certificate-Setup]]
* [[Hysteria2-Port-Hopping]]
* [[Hysteria2-Obfs-Salamander]]
* [[Hysteria2-Clash-Verge-Rev-Setup]]
* [[Hysteria2-IPv4-vs-IPv6]]
* [[Hysteria2-MTU-Optimization]]
* [[Hysteria2-UDP-vs-TCP]]
* [[Enable-TUN-Mode]]
* [[DNS-Leak-Protection-Setup]]
* [[Fake-IP-vs-Redir-Host]]
* [[Mihomo-Configuration-Guide]]

---
> **安全与维护提示：** 本文中的域名、IP、密码和命令示例均用于文档演示。不要将真实服务器密码、私钥、完整 Hysteria2 URI 或其他认证信息提交到公开 GitHub 仓库。服务器参数应以当前 Hysteria 2 与 Mihomo 版本的官方文档为准。
