# Reality Configuration Tutorial：Clash Verge Rev / Mihomo Reality 配置完整指南

> **Guide**
>
> 本文围绕 Clash Verge Rev + Mihomo 环境，系统介绍 VLESS + REALITY 的配置思路、参数关系、客户端配置、服务端配置、连接验证以及常见故障排查。
>
> 如果你第一次接触 Reality，不建议直接复制一份别人发来的 YAML。Reality 配置真正容易出问题的地方，往往不是参数多，而是**服务端和客户端之间有几个字段必须严格对应**。
>
> 本文的目标不是提供一份“复制粘贴就结束”的配置，而是让你看懂每一个关键字段，知道哪里可以改、哪里不能乱改，以及连接失败时应该从哪一层开始查。

---

# 一、Reality 到底是什么？

Reality 经常和：

```text
VLESS
XTLS
Vision
TLS
```

一起出现。

第一次看到完整配置时，很容易把它们理解成一个东西。

实际上并不是。

可以先把关系简单拆开：

```text
VLESS
│
├── 用户身份
│
├── UUID
│
└── 流量协议
     │
     └── TCP
          │
          └── TLS / REALITY
                    │
                    └── Vision
```

其中：

**VLESS** 更接近于连接协议和身份认证层。

**REALITY** 则负责 TLS 相关的特殊握手与认证机制。

**XTLS Vision** 是常见的流模式配置。

在 Mihomo 的 VLESS 客户端配置中，可以看到类似：

```yaml
flow: xtls-rprx-vision
tls: true
network: tcp
```

这样的组合。Mihomo 的配置示例同样将 VLESS、TCP、TLS、`servername` 和 `client-fingerprint` 等字段放在同一个出站配置中。

所以看到：

```text
VLESS + Reality + Vision
```

时，不要把它理解成“三个独立代理协议”。

更准确的理解是：

```text
VLESS
+
TLS / Reality
+
特定流模式
```

共同组成一个完整的连接方案。

---

# 二、为什么 Reality 配置比普通 VLESS 更容易配错？

普通 VLESS TCP 配置可能只有：

```yaml
type: vless
server: example.com
port: 443
uuid: your-uuid
```

而 Reality 通常还需要：

```yaml
tls: true
servername: example.com
client-fingerprint: chrome
reality-opts:
  public-key: ...
  short-id: ...
```

服务端还会存在：

```yaml
reality-config:
  dest: ...
  private-key: ...
  short-id:
    - ...
  server-names:
    - ...
```

因此一条 Reality 连接实际上存在多个“必须对上的关系”。

例如：

```text
客户端 server
        ↓
服务器真实 IP / 域名

客户端 servername
        ↓
服务端 server-names

客户端 public-key
        ↓
服务端 private-key

客户端 short-id
        ↓
服务端 short-id

客户端 flow
        ↓
服务端用户配置
```

其中任何一个关键字段不匹配，都可能出现：

```text
连接超时
握手失败
节点一直转圈
测速失败
偶尔连接成功
网页打不开
```

这也是为什么 Reality 排障不能只看：

> “服务器 IP 对不对？”

而应该检查整个参数链。

---

# 三、先认识 Reality 配置里的几个核心角色

如果只记住几个字段，建议先记住：

```text
UUID
Private Key
Public Key
Short ID
Server Name / SNI
Destination
Client Fingerprint
Flow
```

它们分别解决不同的问题。

---

# 四、UUID 是什么？

UUID 是 VLESS 用户身份标识。

客户端：

```yaml
uuid: YOUR-UUID
```

服务端则需要存在对应的用户 UUID。

例如：

```text
客户端
UUID = A

        ↓

服务端
允许的 UUID = A
```

如果客户端：

```text
UUID = B
```

而服务端只有：

```text
UUID = A
```

那么：

```text
B ≠ A
```

连接自然无法通过身份验证。

---

# 五、不要把 UUID 和 Reality Key 混在一起

这是新手最容易犯的错误之一。

Reality 中至少存在两套完全不同的身份信息：

```text
VLESS UUID
```

和：

```text
Reality Key Pair
```

可以简单理解：

```text
UUID
→ 识别“这个用户是谁”

Reality Key
→ 完成 Reality 相关的密码学握手
```

因此：

```text
UUID
≠
Private Key
≠
Public Key
```

它们不能互相替换。

---

# 六、Reality Private Key 与 Public Key

Reality 通常需要一对密钥：

```text
Private Key
Public Key
```

服务端保存：

```text
Private Key
```

客户端使用：

```text
Public Key
```

关系是：

```text
Server
Private Key
      │
      │
      ▼
Public Key
      │
      ▼
Client
```

因此：

**不要把服务器的 Private Key 填进客户端。**

客户端应该使用：

```yaml
reality-opts:
  public-key: YOUR_PUBLIC_KEY
```

服务端则使用：

```yaml
reality-config:
  private-key: YOUR_PRIVATE_KEY
```

Mihomo 当前文档也提供了 `mihomo generate reality-keypair` 用于生成 Reality 密钥对。

---

# 七、为什么不能随便自己编一个 Public Key？

因为 Public Key 和 Private Key 是一对。

例如服务端：

```text
Private Key A
```

生成：

```text
Public Key A
```

那么客户端必须：

```text
Public Key A
```

如果换成：

```text
Public Key B
```

即使：

```text
UUID 正确
Short ID 正确
SNI 正确
端口正确
```

依然可能无法完成 Reality 握手。

---

# 八、生成 Reality Key Pair

如果服务端使用 Mihomo，可以使用：

```bash
mihomo generate reality-keypair
```

生成对应的 Reality 密钥对。

得到：

```text
PrivateKey
PublicKey
```

然后按照职责分别保存。

建议：

```text
Private Key
→ 只放服务端

Public Key
→ 写入客户端配置
```

不要把完整 Private Key 发布到：

* GitHub；
* Issues；
* Discussions；
* Wiki；
* 截图；
* 配置分享网站。

尤其是公开仓库。

---

# 九、如果 Private Key 泄露怎么办？

不要继续使用。

直接重新生成一组 Reality Key Pair。

然后：

```text
服务器
↓
替换 Private Key

客户端
↓
替换 Public Key
```

重新测试。

不要试图“把旧 Key 藏起来”。

一旦敏感密钥已经公开：

**重新生成通常比继续使用更可靠。**

---

# 十、Short ID 是什么？

Short ID 是 Reality 配置中另一个非常重要的字段。

服务端：

```yaml
short-id:
  - 0123456789abcdef
```

客户端：

```yaml
reality-opts:
  short-id: 0123456789abcdef
```

两边需要对应。

简单理解：

```text
Server
允许 Short ID：
0123456789abcdef

Client
发送 Short ID：
0123456789abcdef
```

这样才匹配。

---

# 十一、Short ID 为什么经常导致连接失败？

因为它看起来非常不起眼。

很多人检查配置时会重点看：

```text
IP
Port
UUID
```

然后忽略：

```text
short-id
```

实际上：

```text
server
√

port
√

uuid
√

public-key
√

short-id
×
```

仍然可能导致连接失败。

所以 Reality 排障时：

**Short ID 应该和 UUID 一样认真检查。**

---

# 十二、Short ID 不要随便加空格

例如：

```yaml
short-id: 0123456789abcdef
```

和：

```yaml
short-id: "0123456789abcdef"
```

在很多 YAML 场景中都可以表达字符串。

但不要写成：

```yaml
short-id: 0123 4567
```

或者：

```yaml
short-id: "0123456789abcdef "
```

尾部空格这种肉眼很难发现的问题，有时候会浪费大量排查时间。

建议：

**统一使用连续的十六进制字符串。**

---

# 十三、Server Name / SNI 是什么？

Reality 配置里：

```yaml
servername: example.com
```

是一个非常关键的字段。

它经常被称为：

```text
SNI
Server Name
servername
```

实际配置时需要明确：

**客户端填写的 servername，需要与服务端允许的 server-names 相匹配。**

例如：

服务端：

```yaml
server-names:
  - example.com
```

客户端：

```yaml
servername: example.com
```

这才是一个清晰的对应关系。

---

# 十四、Server IP 和 Server Name 不是一回事

这是另一个高频误区。

例如：

```yaml
server: 203.0.113.10
servername: example.com
```

这两个字段表达的是不同信息。

可以理解为：

```text
server
→ 你实际连接到哪里

servername
→ TLS / Reality 握手使用的名称
```

因此：

```text
server = VPS IP
servername = 某个允许的名称
```

这种结构并不奇怪。

不要看到：

```text
server
```

和：

```text
servername
```

不同，就认为配置一定错误。

---

# 十五、Destination 是干什么的？

服务端 Reality 配置中经常会出现：

```yaml
dest: example.com:443
```

它可以理解为：

**Reality 服务端需要处理相关连接时所使用的目标地址。**

不要简单理解为：

> “客户端最终一定访问这个网站。”

这是两个不同层次的概念。

Reality 配置里的：

```text
dest
```

是服务端配置的一部分。

客户端真正访问的目标网站：

```text
www.example.com
github.com
api.example.com
```

则属于代理流量本身。

因此：

```text
dest
≠
用户最终访问的网站
```

---

# 十六、为什么 Destination 必须认真选择？

因为 Reality 服务端需要一个合理的目标配置。

如果：

```yaml
dest: something.invalid:443
```

那么服务端本身的处理逻辑就可能出现问题。

更重要的是：

**不要把一个随便找到的域名直接当成永远可靠的目标。**

目标站点可能发生：

* 域名变更；
* TLS 行为变化；
* 网络不可达；
* 证书配置变化；
* IP 变化；
* CDN 调整。

所以 Reality 服务端不是：

> 配好一次就永远不用维护。

---

# 十七、Client Fingerprint 是什么？

客户端通常会看到：

```yaml
client-fingerprint: chrome
```

这个字段用于指定客户端握手时使用的 TLS 指纹类型。

Mihomo 当前 VLESS 示例中提供了 `chrome`、`firefox`、`safari`、`random` 等可选客户端指纹。

很多教程会简单写：

```yaml
client-fingerprint: chrome
```

然后结束。

但真正使用时需要知道：

**它不是“让浏览器变快”的参数。**

也不是：

> 设置成 Chrome 就变成 Chrome 浏览器。

它主要参与 TLS 客户端特征的构造。

因此：

```text
client-fingerprint
```

应该理解为：

**连接握手特征的一部分。**

---

# 十八、为什么推荐先使用固定 Fingerprint？

如果你正在排查问题：

```yaml
client-fingerprint: chrome
```

通常更容易复现。

例如：

```text
今天连接失败
↓
明天重新测试
```

如果每次都：

```yaml
client-fingerprint: random
```

那么排障时会增加变量。

所以：

**排障阶段尽量减少随机因素。**

等连接稳定之后，再根据自己的实际需求考虑是否调整。

---

# 十九、Flow：xtls-rprx-vision 到底是什么？

常见 Reality 配置会看到：

```yaml
flow: xtls-rprx-vision
```

它不是：

```text
Reality 的别名。
```

也不是：

```text
VLESS 的别名。
```

而是 VLESS 连接中使用的特定 flow。

可以简单理解：

```text
VLESS
 ↓
TCP
 ↓
TLS / Reality
 ↓
Vision Flow
```

如果服务端按照 Vision 配置，而客户端没有按照对应方式配置：

```text
客户端
flow = 空

服务端
flow = xtls-rprx-vision
```

就可能产生兼容性问题。

---

# 二十、完整的 Mihomo Reality 客户端配置

下面给出一个适合作为理解模板的配置。

**注意：所有 `YOUR_` 字段都需要替换成你自己的实际参数。**

```yaml
proxies:
  - name: "Reality-VLESS"
    type: vless
    server: YOUR_SERVER_IP
    port: 443
    uuid: YOUR_UUID
    encryption: none

    network: tcp
    tls: true

    flow: xtls-rprx-vision

    servername: YOUR_REALITY_SERVER_NAME

    client-fingerprint: chrome

    reality-opts:
      public-key: YOUR_REALITY_PUBLIC_KEY
      short-id: YOUR_SHORT_ID

    udp: true
```

这份配置最重要的不是直接复制。

而是理解：

```text
server
port
uuid
network
tls
flow
servername
client-fingerprint
public-key
short-id
```

每个字段分别负责什么。

Mihomo 当前公开示例中同样采用 VLESS + TCP + TLS + `xtls-rprx-vision` + `servername` + `client-fingerprint` + `reality-opts` 的组合。

---

# 二十一、为什么 encryption 通常写 none？

VLESS 配置中常见：

```yaml
encryption: none
```

不要看到：

```text
none
```

就理解成：

> “没有加密。”

这里讨论的是 VLESS 自身的 encryption 字段。

Reality / TLS 层的安全机制是另一回事。

因此：

```text
VLESS encryption
```

和：

```text
TLS / Reality
```

不是同一层。

这也是很多初学者容易产生误解的地方。

---

# 二十二、UDP 要不要打开？

如果你的实际应用需要 UDP：

```yaml
udp: true
```

通常更合适。

例如一些应用会使用：

* UDP；
* QUIC；
* DNS；
* 游戏通信；
* 实时通信。

但不要把：

```yaml
udp: true
```

理解成：

> “开启 UDP 后所有 UDP 都一定能正常工作。”

实际能否使用，还与：

```text
客户端
+
Mihomo
+
VLESS
+
服务端
+
网络环境
```

有关。

因此：

**UDP 是能力链，不是单个开关。**

---

# 二十三、Reality 服务端配置应该怎么看？

如果服务端也是 Mihomo，可以看到类似：

```yaml
listeners:
  - name: vless-reality
    type: vless
    port: 443
    listen: 0.0.0.0

    users:
      - name: user01
        uuid: YOUR_UUID
        flow: xtls-rprx-vision

    reality-config:
      dest: YOUR_DESTINATION:443

      private-key: YOUR_PRIVATE_KEY

      short-id:
        - YOUR_SHORT_ID

      server-names:
        - YOUR_SERVER_NAME
```

Mihomo 当前文档中的 VLESS Listener 使用 `reality-config` 开启 Reality，并明确列出 `dest`、`private-key`、`short-id` 和 `server-names` 等字段。

---

# 二十四、客户端和服务端参数对应表

这是整个 Reality 配置最值得保存的一张表。

| 客户端          | 服务端              | 是否需要对应   |
| ------------ | ---------------- | -------- |
| `uuid`       | `users.uuid`     | 必须对应     |
| `flow`       | `users.flow`     | 按服务端方案对应 |
| `servername` | `server-names`   | 必须匹配     |
| `public-key` | `private-key`    | 密钥对关系    |
| `short-id`   | `short-id`       | 必须匹配     |
| `server`     | 服务端监听地址          | 必须可达     |
| `port`       | 服务端监听端口          | 必须一致     |
| `network`    | 服务端网络方式          | 必须兼容     |
| `tls`        | Reality / TLS 配置 | 必须对应     |

如果只记住一个排障原则：

> **先做“客户端 ↔ 服务端参数对照表”，不要凭感觉改参数。**

---

# 二十五、Reality 配置最容易错的地方

实际排障中，优先检查：

### 1. UUID 不一致

```text
Client UUID
≠
Server UUID
```

---

### 2. Public Key 错误

客户端使用了旧服务器的 Public Key。

---

### 3. Short ID 不一致

```text
Client Short ID
≠
Server Short ID
```

---

### 4. Server Name 不匹配

客户端：

```yaml
servername: a.example.com
```

服务端：

```yaml
server-names:
  - b.example.com
```

---

### 5. Flow 不一致

服务端使用：

```text
xtls-rprx-vision
```

客户端却没有对应配置。

---

### 6. 端口不一致

服务器监听：

```text
443
```

客户端：

```text
8443
```

---

### 7. 服务器端口被防火墙拦截

配置完全正确。

但：

```text
Internet
 ↓
VPS
 ↓
443
 ×
```

仍然连接不上。

---

# 二十六、先不要用复杂配置测试 Reality

这是一个非常实用的经验。

第一次测试时：

不要同时加入：

```text
TUN
+
Fake-IP
+
DNS Fallback
+
Rule Provider
+
多个代理组
+
脚本
+
链式代理
```

先做到：

```text
一个 Reality 节点
+
一个代理组
+
一个测试网站
```

确认：

```text
Reality
√
```

再逐渐加入：

```text
TUN
DNS
Rules
```

这样排障速度会快很多。

---

# 二十七、Reality + Clash Verge Rev 的推荐测试顺序

建议：

```text
Reality Server
       ↓
Mihomo Client
       ↓
Clash Verge Rev
       ↓
System Proxy
       ↓
浏览器
```

先不要打开 TUN。

确认：

```text
浏览器
↓
Reality 节点
↓
正常访问
```

再开启：

```text
TUN
```

如果：

```text
System Proxy
√

TUN
×
```

那么问题就不应该继续怀疑 Reality。

应该转向：

[[TUN Mode Not Working]]

以及：

[[DNS Configuration Guide]]

---

# 二十八、为什么 Reality 节点测速失败，但网页偶尔可以打开？

这种情况非常值得单独记录。

因为测速通常只测试：

```text
TCP / HTTP
```

而实际应用可能还会使用：

```text
DNS
UDP
HTTPS
QUIC
```

因此：

```text
测速失败
```

并不一定意味着：

```text
所有连接都失败
```

反过来也一样：

```text
测速正常
```

也不能证明：

```text
TUN + DNS + UDP + 实际应用
```

全部正常。

所以 Reality 排障最好采用：

**实际业务测试 + 日志**

而不是只看节点延迟。

---

# 二十九、如何判断 Reality 是“服务器问题”还是“客户端问题”？

可以用一个非常简单的方法。

假设：

```text
手机端
Reality
√

Clash Verge Rev
Reality
×
```

那么服务端本身完全坏掉的可能性下降。

这时重点比较：

```text
客户端配置
Mihomo 版本
网络环境
DNS
系统防火墙
```

反过来：

```text
手机 ×
电脑 ×
其他客户端 ×
```

那么更值得检查：

```text
服务器
端口
UUID
Private Key
Short ID
Server Name
防火墙
```

---

# 三十、同一个 Reality 节点在不同设备表现不同怎么办？

不要马上改服务器。

先记录：

```text
Windows
×
```

```text
macOS
√
```

或者：

```text
Android
√
iOS
√
Windows
×
```

这说明：

**网络节点未必是唯一变量。**

可能是：

* Mihomo 版本；
* TLS 行为；
* 系统网络栈；
* 防火墙；
* IPv6；
* 网络环境。

社区中也存在同一个 VLESS Reality 节点在不同操作系统 / 客户端表现不同的实际案例，因此排障时记录客户端版本和操作系统非常重要。

---

# 三十一、Reality 连接失败时不要第一时间换节点

建议先检查：

```text
① UUID
② Short ID
③ Public Key
④ Servername
⑤ Port
⑥ Flow
⑦ Client Fingerprint
⑧ Server Firewall
⑨ Mihomo Version
⑩ Client Logs
```

如果这些都正确：

再考虑节点本身。

否则：

```text
原节点
×
↓
换新节点
×
↓
再换
×
```

最后你仍然不知道真正的问题在哪里。

---

# 三十二、Reality 的日志应该看什么？

出现：

```text
连接失败
```

不要只看：

```text
Timeout
```

最好关注：

```text
dial
connect
tls
reality
handshake
timeout
refused
network unreachable
```

例如：

```text
connection refused
```

通常更应该看：

```text
端口
服务是否监听
防火墙
```

如果：

```text
timeout
```

则可以检查：

```text
网络路径
服务器端口
防火墙
路由
```

如果是：

```text
handshake
```

相关错误，则优先检查：

```text
Reality 参数
SNI
Public Key
Short ID
Flow
```

---

# 三十三、服务器端先确认端口真的在监听

如果 Reality 服务端使用：

```text
443
```

不要只看配置文件。

要确认：

**程序真的在监听。**

例如 Linux：

```bash
ss -lntp | grep :443
```

如果没有结果：

```text
Reality 配置写得再正确
```

也没有意义。

因为：

```text
客户端
 ↓
443
 ↓
没有程序监听
```

自然无法建立连接。

---

# 三十四、服务器防火墙也要检查

如果：

```text
ss
```

显示：

```text
443 LISTEN
```

但是外部依旧无法连接。

继续检查：

```text
UFW
iptables
nftables
云厂商安全组
```

例如：

```text
应用监听
√

系统防火墙
？

云安全组
？
```

服务器端口需要形成完整链路：

```text
Internet
 ↓
云安全组
 ↓
服务器防火墙
 ↓
TCP 443
 ↓
Reality
```

任何一层阻断，客户端都会表现为：

```text
连接失败
```

---

# 三十五、为什么“443 端口开放”也不代表 Reality 正常？

因为：

```text
443 可访问
```

只能证明：

**网络层面存在某种可达性。**

并不代表：

```text
Reality handshake
√
UUID
√
Public Key
√
Short ID
√
SNI
√
```

全部正确。

因此：

**端口测试只是第一层测试。**

---

# 三十六、Reality + TUN 的正确测试顺序

如果你的最终目标是：

```text
Clash Verge Rev
+
Reality
+
TUN
```

推荐：

### 第一阶段

```text
Reality
+
System Proxy
```

确认浏览器正常。

### 第二阶段

```text
Reality
+
Rule Mode
```

确认分流正常。

### 第三阶段

```text
Reality
+
DNS
```

确认域名解析正常。

### 第四阶段

```text
Reality
+
TUN
```

确认系统流量接管。

### 第五阶段

```text
Reality
+
TUN
+
UDP
```

再测试 UDP 应用。

这样每次只增加一个变量。

---

# 三十七、Reality + DNS 的一个常见误区

Reality 本身正常：

```text
Reality
√
```

但：

```text
example.com
×
```

这时不要立即重新生成 Reality Key。

因为：

```text
Reality
```

解决的是连接层的问题。

而：

```text
DNS
```

负责：

```text
域名 → IP
```

如果 DNS 错误：

```text
Reality 节点完全正常
```

也可能打不开网站。

因此可以继续查看：

[[DNS Configuration Guide]]

以及：

[[DNS Leak Protection]]

---

# 三十八、Reality + Fake-IP 的关系

如果 Clash Verge Rev 使用：

```text
Fake-IP
```

那么 DNS 层和代理层之间会增加一层映射。

因此：

```text
域名
 ↓
Fake-IP
 ↓
Mihomo
 ↓
Reality
 ↓
目标地址
```

任何一层出现异常，都可能让用户感觉：

> Reality 节点坏了。

因此，如果：

```text
Reality 节点测试正常
```

但：

```text
某些网站打不开
```

优先检查：

[[Fake-IP vs Redir-Host]]

而不是立刻重新配置 Reality。

---

# 三十九、Reality 配置中的 `servername` 不要随意更换

这是一个非常重要的维护习惯。

很多人看到教程：

```yaml
servername: example.com
```

觉得：

> 换一个更热门的网站是不是更好？

然后直接改。

结果：

```text
服务器
server-names:
  - example.com
```

客户端：

```yaml
servername: another.example.com
```

参数不再匹配。

所以：

**servername 不是客户端随便填写的备注字段。**

它属于 Reality 配置链的一部分。

---

# 四十、不要把“伪装域名”理解成普通网站代理

Reality 经常会被简单描述成：

> “伪装成某个 HTTPS 网站。”

这种说法对于入门理解有帮助，但实际配置时不够准确。

你真正需要关注的是：

```text
Server Name
Reality 验证
Destination
TLS 握手
```

而不是简单地：

```text
“把节点伪装成某网站”
```

因此，配置 Reality 时不要把重点放在“找一个看起来很像的网站”。

应该放在：

**参数之间是否一致，以及服务器和客户端是否能完成正确的 Reality 握手。**

---

# 四十一、为什么 Reality 配置不建议长期照抄旧教程？

Reality 相关生态变化比较快。

客户端：

```text
Mihomo
Xray
其他客户端
```

的实现可能不同。

甚至同一个字段：

```text
flow
network
reality
fingerprint
```

在不同版本中的支持情况也可能发生变化。

近期 Mihomo 的 Issue 中就出现过 Reality 客户端与较新 Xray 服务端版本之间的兼容性问题，这说明遇到“旧客户端突然连不上新服务端”时，版本本身也应该进入排查范围。

因此：

**配置文件不是永久不变的标准答案。**

遇到升级后连接异常：

```text
先看客户端版本
+
服务端版本
+
变更记录
```

再决定是否修改参数。

---

# 四十二、为什么 Reality 最适合使用“最小可复现配置”排查？

假设你当前配置有：

```text
20 个代理
10 个 Proxy Group
多个 Rule Provider
TUN
Fake-IP
DNS Fallback
脚本
自动选择
```

然后 Reality 不能用。

你实际上不知道：

```text
Reality
还是
Rule
还是
DNS
还是
Proxy Group
```

出了问题。

所以建议建立一个：

```text
reality-test
```

节点。

只包含：

```yaml
proxies:
  - name: "Reality-Test"
    type: vless
    server: YOUR_SERVER_IP
    port: 443
    uuid: YOUR_UUID
    encryption: none
    network: tcp
    tls: true
    flow: xtls-rprx-vision
    servername: YOUR_SERVER_NAME
    client-fingerprint: chrome
    reality-opts:
      public-key: YOUR_PUBLIC_KEY
      short-id: YOUR_SHORT_ID
```

然后：

```text
只测试这个节点
```

---

# 四十三、为什么测试节点最好不要加入复杂 Proxy Group？

因为如果你看到：

```text
Reality-Test
↓
Auto Group
↓
Random
```

最后到底走的是哪个节点，你可能都不知道。

排障时最好：

```text
Reality-Test
↓
手动选择
```

等确认：

```text
Reality-Test
√
```

再加入：

```text
Proxy Group
```

---

# 四十四、Reality 配置的“参数检查卡”

以后新建 Reality 节点，可以直接按照下面检查：

```text
[ Server ]

Server IP:
________________

Port:
________________

UUID:
________________

Server Name:
________________

Private Key:
________________

Public Key:
________________

Short ID:
________________

Flow:
________________

Fingerprint:
________________

Destination:
________________
```

然后做：

```text
客户端
        服务端
--------------------------
UUID     ↔ UUID
Flow     ↔ Flow
SNI      ↔ Server Name
Public   ↔ Private
Short ID ↔ Short ID
Port     ↔ Port
```

这样比盯着 YAML 一行一行找错误更高效。

---

# 四十五、Reality 配置的安全习惯

Reality 配置中可能包含：

```text
UUID
Private Key
服务器 IP
Short ID
```

其中最应该保护的是：

```text
Private Key
```

以及你的服务器管理凭据。

不要把：

```text
完整服务端配置
```

直接上传到公开 GitHub 仓库。

如果需要在 Issue 中求助：

应该脱敏：

```yaml
uuid: REDACTED
private-key: REDACTED
public-key: REDACTED
short-id: REDACTED
server: REDACTED
```

同时保留：

```text
Mihomo version
OS
network
错误日志
配置结构
```

这样别人仍然可以帮助你。

---

# 四十六、一个适合 GitHub Issue 的 Reality 故障报告

以后如果 Reality 不能连接，可以使用下面这个结构：

````markdown
## Environment

- OS:
- Clash Verge Rev:
- Mihomo:
- Network:
- TUN: Enabled / Disabled

## Reality

- Protocol: VLESS
- Network: TCP
- Flow: xtls-rprx-vision
- TLS: Enabled
- Fingerprint: chrome
- Servername: redacted
- Short ID: redacted
- Public Key: redacted

## Symptoms

- Node latency:
- Connection:
- Browser:
- DNS:
- UDP:

## Logs

```text
Paste relevant Mihomo logs here
````

## Reproduction

1. Start Clash Verge Rev
2. Select Reality node
3. Enable System Proxy
4. Open test website
5. Observe connection failure

````

这个格式比：

> Reality 节点不能用，有没有人知道为什么？

有价值很多。

---

# 四十七、Reality 故障快速判断表

| 现象 | 优先检查 |
|---|---|
| 完全连接不上 | IP、端口、防火墙 |
| TCP 连接超时 | 网络、端口、安全组 |
| Connection refused | 服务是否监听 |
| 握手失败 | Public Key、Short ID、SNI |
| 身份验证失败 | UUID |
| 节点测速失败 | Reality 参数、服务端、网络 |
| 浏览器无法访问但节点正常 | DNS、Rule |
| 部分网站异常 | DNS、Fake-IP、Rule |
| TUN 开启后异常 | [[TUN Mode Not Working]] |
| UDP 异常 | UDP 支持链路 |
| 更新后突然失效 | 客户端 / 服务端版本 |
| 手机正常、电脑异常 | 客户端、系统网络、Mihomo |
| 所有客户端都失败 | 服务端优先 |

---

# 四十八、Reality 最小排障树

遇到问题时可以直接按照这张图走：

```text
Reality 无法连接
        │
        ▼
关闭 TUN
        │
        ▼
System Proxy 测试
        │
        ├── 正常
        │     │
        │     └── 再检查 TUN
        │
        └── 异常
              │
              ▼
        检查 Reality 本身
              │
              ├── 端口
              ├── UUID
              ├── Public Key
              ├── Short ID
              ├── Servername
              ├── Flow
              └── Fingerprint
````

然后：

```text
Reality 本身正常
        │
        ▼
DNS 是否正常？
        │
        ▼
Rule 是否正确？
        │
        ▼
TUN 是否正常？
```

这个顺序非常重要。

---

# 四十九、Reality 配置与其他 Wiki 页面如何串起来

为了让这篇 Guide 不成为一个孤立页面，建议在 Wiki 中建立下面这套内容关系。

### 基础入口

[[Clash Verge Rev Configuration Guide]]

↓

### 网络入口

[[DNS Configuration Guide]]

↓

### Reality

[[Reality Configuration Tutorial]]

↓

### 系统接管

[[TUN Mode Not Working]]

↓

### DNS 深入

[[DNS Leak Protection]]

↓

### Fake-IP

[[Fake-IP vs Redir-Host]]

↓

### 分流

[[Rule-Based Proxy Configuration]]

↓

### 故障排查

[[Clash Verge Rev Troubleshooting]]

这样用户从一个页面进入以后，可以继续沿着：

```text
配置
↓
DNS
↓
Reality
↓
TUN
↓
Fake-IP
↓
Rules
↓
Troubleshooting
```

阅读。

这比在每篇文章最后简单放：

> “相关阅读：xxx、xxx、xxx”

更自然。

---

# 五十、推荐的 Wiki 内链结构

如果你的 Wiki 页面名称采用英文，可以建立：

```text
Guide/
│
├── Clash-Verge-Rev-Configuration-Guide
├── Reality-Configuration-Tutorial
├── TUN-Mode-Not-Working
├── DNS-Configuration-Guide
├── DNS-Leak-Protection
├── Fake-IP-vs-Redir-Host
├── Rule-Based-Proxy-Configuration
├── Proxy-Group-Configuration
├── Mihomo-Configuration-Guide
├── Hysteria2-Server-Setup
├── Hysteria2-UDP-Diagnostics
└── Clash-Verge-Rev-Troubleshooting
```

其中：

```text
Reality
```

页面重点解决：

> Reality 怎么配置？

```text
TUN
```

页面重点解决：

> TUN 为什么不能工作？

```text
DNS
```

页面重点解决：

> DNS 怎么配置？

```text
Fake-IP
```

页面重点解决：

> Fake-IP 为什么影响部分应用？

```text
Troubleshooting
```

页面重点解决：

> 出问题以后怎么定位？

这样每个页面都有独立搜索意图，不会出现十几个 Wiki 都在重复讲“Clash Verge Rev 是什么”。

---

# 五十一、本文适合放在哪里？

如果你的仓库是：

`Clashforwinodws/clash-verge-rev-download`

那么这篇文章最适合归入：

```text
Guide
```

而不是：

```text
FAQ
```

或者：

```text
Troubleshooting
```

因为本文的核心不是：

> “Reality 连不上怎么办？”

而是：

> **“从零理解并正确配置 Reality。”**

排障内容只是 Guide 的后半部分。

这会让 Wiki 的内容层级更加清楚。

---

# 五十二、Google 内容建设上，这篇文章真正应该覆盖什么？

这篇页面不要只围绕一个关键词：

```text
Reality Configuration Tutorial
```

自然覆盖的搜索意图还包括：

```text
Clash Verge Rev Reality 配置
Clash Verge Rev VLESS Reality
Mihomo Reality 配置
VLESS Reality 配置
Reality 节点配置
Reality public key
Reality short id
Reality servername
Reality xtls-rprx-vision
Mihomo VLESS Reality
Clash Reality 节点
Reality 连接失败
Reality 握手失败
Reality Public Key 错误
Reality Short ID 错误
Reality SNI 配置
```

但不要为了 SEO 把这些词机械地堆到文章里。

更自然的方法是：

**每个关键词都对应一个真实问题。**

例如：

```text
Public Key
→ 为什么客户端不能使用 Private Key？

Short ID
→ 为什么 Short ID 不一致会连接失败？

Servername
→ server 和 servername 有什么区别？

Flow
→ 为什么服务端 Vision，客户端也需要对应配置？

TUN
→ 为什么 Reality 正常，开启 TUN 后却不能联网？

DNS
→ 为什么 Reality 节点正常，但域名打不开？
```

这样文章既有关键词覆盖，也有真正的信息密度。

---

# 五十三、最后：不要把 Reality 配置理解成一份 YAML

这是整篇 Guide 最重要的一点。

一份 Reality 配置真正有价值的地方，不是：

```yaml
复制
粘贴
启动
```

而是你能够理解：

```text
UUID
    ↓
用户身份

Private Key
    ↓
服务器密钥

Public Key
    ↓
客户端对应密钥

Short ID
    ↓
连接标识

Servername
    ↓
Reality / TLS 名称

Destination
    ↓
服务端目标

Fingerprint
    ↓
客户端 TLS 特征

Flow
    ↓
VLESS 流模式

TUN
    ↓
系统流量接管

DNS
    ↓
域名解析

Rules
    ↓
最终分流
```

这些东西组合起来，才构成你在 Clash Verge Rev 中看到的一个 Reality 节点。

所以当节点出现问题时，不需要马上：

```text
换服务器
换客户端
换节点
重装软件
重新生成全部配置
```

先问自己：

> **到底是哪一层没有对上？**

如果：

```text
端口不通
```

查服务器。

如果：

```text
UUID 不匹配
```

查用户身份。

如果：

```text
Public Key / Short ID / SNI 不匹配
```

查 Reality 参数。

如果：

```text
Reality 节点正常，但网页打不开
```

查 DNS 和 Rules。

如果：

```text
System Proxy 正常，TUN 异常
```

查 TUN 路由、虚拟网卡和系统网络。

如果：

```text
升级之后突然异常
```

查客户端和服务端版本。

这套思路比记住某一份“万能配置”更有用。

---

# 延伸阅读

* [[Clash Verge Rev Configuration Guide]]
* [[Mihomo Configuration Guide]]
* [[TUN Mode Not Working]]
* [[DNS Configuration Guide]]
* [[DNS Leak Protection]]
* [[Fake-IP vs Redir-Host]]
* [[Rule-Based Proxy Configuration]]
* [[Proxy Group Configuration]]
* [[Hysteria2 Server Setup]]
* [[Hysteria2 UDP Diagnostics]]
* [[Clash Verge Rev Troubleshooting]]
* [[Clash Verge Rev FAQ]]

---

## 本页更新说明

Reality 属于客户端、内核和服务端都会持续变化的配置主题。

如果你发现：

```text
旧版本正常
新版本异常
```

不要直接修改一堆参数。

建议首先记录：

```text
Clash Verge Rev 版本
Mihomo 版本
服务端版本
操作系统
网络环境
Reality 参数
完整错误日志
```

然后使用**最小配置**复现。

这样不仅更容易解决自己的问题，也更容易在 GitHub Issues / Discussions 中获得有效反馈。

对于本仓库而言，这也是为什么 Reality Guide 不应该只是一份静态 YAML：真正长期有价值的是**参数之间的关系、验证方法以及出现问题之后如何定位**。