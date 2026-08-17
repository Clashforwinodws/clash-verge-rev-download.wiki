# Hysteria2 Server Setup：从零搭建 Hysteria 2 服务端与 Clash Verge Rev 配置指南

Hysteria 2 是一个基于 QUIC 的现代代理协议。

它和传统的 TCP 代理有一个比较明显的区别：

**Hysteria 2 的核心传输建立在 UDP / QUIC 之上。**

这意味着，搭建 Hysteria 2 服务端时，很多问题和普通的 Shadowsocks、VMess、Trojan 服务端并不完全一样。

例如：

服务器明明已经启动。

端口也显示正常监听。

但是 Clash Verge Rev 就是连接不上。

进一步检查才发现：

* TCP 443 已经放行；
* 但 UDP 443 没有放行；
* 云服务器安全组没有开放 UDP；
* 系统防火墙只允许 TCP；
* 域名解析到了错误的 IPv6 地址；
* TLS 证书对应的域名不一致；
* 客户端 SNI 配置错误；
* Hysteria 2 密码前后不一致；
* 开启了 Salamander，但客户端没有配置对应的混淆密码；
* 设置了一个很高的带宽参数，却没有考虑服务器实际出口能力。

这些问题比“把程序运行起来”本身更加常见。

所以，一份真正有用的 Hysteria2 Server Setup 文档，不应该只告诉你：

```text
下载程序
↓
修改 YAML
↓
启动
```

而应该把整个链路讲清楚：

```text
域名
  ↓
DNS
  ↓
服务器公网 IP
  ↓
UDP 443
  ↓
防火墙 / 安全组
  ↓
Hysteria 2
  ↓
TLS
  ↓
身份认证
  ↓
QUIC
  ↓
Clash Verge Rev / Mihomo
```

本文就是按照这个思路，从一台干净的 Linux VPS 开始，逐步搭建一个可以被 Clash Verge Rev 使用的 Hysteria 2 服务端。

---

## 一、Hysteria 2 到底是什么？

Hysteria 2 可以理解为一个以 QUIC 为基础的代理协议。

它使用 UDP 作为底层传输，并利用 QUIC 的连接管理、加密和拥塞控制机制处理代理流量。

与传统 TCP 代理相比，它最大的特点不是简单的“速度更快”，而是：

**它采用了不同的传输模型。**

简单看起来：

```text
传统 TCP 代理：

客户端
   ↓
TCP
   ↓
TLS / 加密
   ↓
服务器
```

Hysteria 2：

```text
客户端
   ↓
UDP
   ↓
QUIC
   ↓
TLS
   ↓
Hysteria 2
   ↓
目标网络
```

Hysteria 2 官方服务端默认监听 `:443`，如果只写端口而不指定 IP，默认可以监听 IPv4 和 IPv6；也可以通过 `0.0.0.0:443` 或 `[::]:443` 明确指定监听地址。

这里有一个非常容易误解的地方：

**443 并不意味着它就是普通 HTTPS TCP 服务。**

Hysteria 2 默认使用的是 HTTP/3 / QUIC 所对应的 UDP 传输。

因此：

```text
TCP 443
```

和：

```text
UDP 443
```

是两件完全不同的事情。

如果你只开放 TCP 443，而没有开放 UDP 443，Hysteria 2 仍然可能无法连接。

---

# 二、为什么 Hysteria 2 对服务器要求和普通代理不同？

很多人第一次部署 Hysteria 2 时，会按照普通代理的经验操作。

例如：

```text
开放 443
↓
申请证书
↓
启动服务
```

然后发现客户端无法连接。

原因通常是：

**你开放的是 TCP 443，而 Hysteria 2 需要 UDP。**

因此部署之前，最好先理解三个关键组件：

```text
域名
+
TLS
+
UDP
```

缺一不可。

其中：

### 域名

用于访问服务器，并且通常也参与 TLS 服务器名称验证。

### TLS

用于建立加密连接。

### UDP

是 Hysteria 2 / QUIC 的基础传输。

所以一个最基本的 Hysteria 2 连接可以理解成：

```text
Clash Verge Rev
      │
      │ UDP
      ▼
服务器:443
      │
      ▼
QUIC / TLS
      │
      ▼
Hysteria 2
      │
      ▼
目标地址
```

---

# 三、开始之前需要准备什么？

建议准备一台 Linux VPS。

不需要一开始就追求非常高配置。

对于个人使用，真正需要关注的反而是：

* 公网 IPv4；
* UDP 可用；
* 网络质量；
* 出口带宽；
* 稳定的公网 IP；
* 一个自己的域名；
* 可以配置 DNS；
* 可以管理防火墙；
* 可以使用 SSH 登录服务器。

Hysteria 2 官方服务端教程也要求服务器具备公网 IP，并准备一个解析到服务器的域名。

一个典型环境可以是：

```text
操作系统：Ubuntu / Debian
架构：x86_64
公网 IPv4：有
IPv6：可选
域名：hy2.example.com
服务端口：443/UDP
客户端：Clash Verge Rev
内核：Mihomo
```

这里不建议把服务器配置写死成：

```text
1 核 1G
2 核 2G
4 核 4G
```

因为 Hysteria 2 的实际表现不仅由 CPU 和内存决定。

网络质量、UDP 丢包、出口带宽、线路距离以及服务器商家的网络策略往往更加重要。

---

# 四、第一步：准备域名

假设你拥有：

```text
example.com
```

可以创建一个专门用于 Hysteria 2 的子域名：

```text
hy2.example.com
```

然后添加 DNS 记录：

```text
类型：A
主机名：hy2
值：服务器 IPv4
```

如果你的服务器同时使用 IPv6，也可以增加：

```text
类型：AAAA
主机名：hy2
值：服务器 IPv6
```

完成后检查：

```bash
dig hy2.example.com
```

或者：

```bash
nslookup hy2.example.com
```

理想情况下应该能够看到：

```text
hy2.example.com
    ↓
服务器 IP
```

---

# 五、这里不要急着配置 Hysteria 2

很多部署失败，其实不是 Hysteria 2 配置的问题。

而是域名根本没有解析到正确服务器。

所以建议先验证：

```bash
dig +short hy2.example.com
```

如果服务器 IPv4 是：

```text
203.0.113.10
```

那么应该看到：

```text
203.0.113.10
```

如果你配置了 AAAA：

```bash
dig AAAA +short hy2.example.com
```

也应该返回正确的 IPv6 地址。

---

# 六、IPv6 是不是必须？

不是。

Hysteria 2 并不要求服务器一定拥有 IPv6。

你完全可以：

```text
客户端
 ↓
IPv4
 ↓
服务器
```

正常使用。

如果服务器同时拥有 IPv4 和 IPv6，也可以让服务端监听：

```yaml
listen: :443
```

官方配置说明中，省略监听地址时会监听所有接口；也可以使用 `0.0.0.0:443` 明确只监听 IPv4。

如果你当前对 IPv6 并不熟悉，第一次搭建时反而建议先：

**IPv4 跑通，再考虑 IPv6。**

这样排查问题会简单很多。

---

# 七、第二步：开放 UDP 端口

这是 Hysteria 2 部署中最容易漏掉的一步。

至少需要确认：

```text
UDP 443
```

可以正常到达服务器。

如果你的 VPS 提供商有：

* Security Group
* Firewall
* Network ACL
* Cloud Firewall
* Security Rules

需要在那里允许：

```text
协议：UDP
端口：443
来源：根据自己的安全策略设置
```

不要只配置：

```text
TCP 443
```

---

# 八、Linux 防火墙也需要检查

如果使用 UFW：

```bash
sudo ufw status
```

如果需要开放 UDP 443：

```bash
sudo ufw allow 443/udp
```

如果你还需要 SSH：

```bash
sudo ufw allow 22/tcp
```

然后：

```bash
sudo ufw reload
```

再次查看：

```bash
sudo ufw status
```

应该能看到类似：

```text
443/udp
22/tcp
```

---

# 九、不要忘记云厂商安全组

这是一个非常典型的场景。

服务器内部：

```text
UFW
```

已经允许：

```text
443/udp
```

但是：

云厂商安全组：

```text
UDP 443
DENY
```

那么外部请求仍然到不了服务器。

因此排查 UDP 问题时，应该同时检查：

```text
客户端网络
      ↓
互联网
      ↓
云厂商安全组
      ↓
服务器防火墙
      ↓
Hysteria 2
```

任何一层阻断，都可能表现为：

**客户端连接超时。**

---

# 十、第三步：准备 Hysteria 2 程序

Hysteria 2 官方项目提供不同平台的程序。

建议始终根据服务器 CPU 架构选择对应版本。

例如：

```text
Linux x86_64
Linux ARM64
```

下载之后，可以先检查：

```bash
chmod +x hysteria
```

然后：

```bash
./hysteria version
```

确认程序可以正常运行。

---

# 十一、建议单独创建服务目录

不要把配置文件、程序和证书全部丢在：

```text
/root
```

里面。

可以建立：

```bash
sudo mkdir -p /etc/hysteria
```

例如：

```text
/etc/hysteria/
├── hysteria
├── config.yaml
├── server.crt
└── server.key
```

如果使用 ACME 自动申请证书，则证书路径由对应配置和程序管理，不一定需要手动把证书复制到这里。

这样做的好处是：

以后排查问题时，不容易把：

```text
程序
配置
证书
日志
```

混在一起。

---

# 十二、第四步：配置 TLS

Hysteria 2 的服务端需要 TLS。

常见方式有两种：

### 方案 A：ACME 自动申请

适合大多数个人部署。

### 方案 B：使用已有证书

适合已经有：

```text
server.crt
server.key
```

的用户。

Hysteria 2 官方服务端配置同时提供了 ACME 和自有证书两种方式。

---

# 十三、最简单的 ACME 配置

例如：

```yaml
acme:
  domains:
    - hy2.example.com
  email: [email protected]

auth:
  type: password
  password: CHANGE_THIS_TO_A_LONG_RANDOM_PASSWORD
```

这里至少需要修改：

```text
hy2.example.com
```

和：

```text
[email protected]
```

以及：

```text
CHANGE_THIS_TO_A_LONG_RANDOM_PASSWORD
```

不要直接使用教程里的密码。

---

# 十四、为什么密码不能随便写？

Hysteria 2 的密码属于身份认证信息。

如果别人获得：

```text
服务器地址
+
端口
+
密码
```

就可能尝试连接你的服务。

因此不要使用：

```text
123456
```

也不要使用：

```text
password
```

更不要直接复制：

```text
your_password
```

建议使用随机生成的长字符串。

例如：

```bash
openssl rand -base64 32
```

得到随机值之后，将其放入：

```yaml
auth:
  type: password
  password: YOUR_RANDOM_PASSWORD
```

客户端必须使用完全一致的密码。

---

# 十五、一个更完整的基础服务端配置

如果采用 ACME，可以从下面这个结构开始：

```yaml
listen: :443

acme:
  domains:
    - hy2.example.com
  email: [email protected]

auth:
  type: password
  password: CHANGE_THIS_TO_A_RANDOM_PASSWORD

masquerade:
  type: proxy
  proxy:
    url: https://example.com/
    rewriteHost: true
```

这里的：

```yaml
listen: :443
```

意味着服务端监听 443。

注意：

**Hysteria 2 这里主要使用的是 UDP。**

---

# 十六、Masquerade 到底是什么？

`masquerade` 可以理解为：

**当请求并不是一个经过认证的 Hysteria 2 客户端时，服务端可以表现得更像普通 HTTP/3 服务。**

官方文档说明，Hysteria 2 可以通过 HTTP/3 伪装处理普通 HTTP 请求，并提供包括反向代理在内的多种方式。

例如：

```yaml
masquerade:
  type: proxy
  proxy:
    url: https://example.com/
    rewriteHost: true
```

这里的目标并不是“把网站变成代理服务器”。

它主要涉及：

**未通过 Hysteria 2 认证的 HTTP 请求应该如何处理。**

如果你的使用场景不需要这种行为，也可以根据官方配置选择不启用 `masquerade`。官方说明指出，删除该部分后，对普通 HTTP 请求会返回 `404 Not Found`。

---

# 十七、不要随便复制别人的伪装地址

这是一个经常被忽略的问题。

网上很多教程会直接写：

```yaml
url: https://some-website.example/
```

然后让所有人复制。

不建议这样做。

因为你自己的服务端配置应该至少明确：

```text
这个域名是否长期可访问？
这个目标站点是否稳定？
是否允许这种代理方式？
TLS 是否正常？
```

更重要的是：

**不要把某个具体网站当成“万能伪装目标”。**

Masquerade 是服务器行为配置，不是一个必须存在的神秘参数。

---

# 十八、第五步：启动 Hysteria 2

如果配置文件叫：

```text
config.yaml
```

可以运行：

```bash
./hysteria server
```

或者：

```bash
./hysteria server -c /etc/hysteria/config.yaml
```

官方服务端教程也是通过 `server` 子命令启动服务。

启动成功后，应该能够在日志中看到类似：

```text
server up and running
```

---

# 十九、启动成功不代表客户端一定能连接

这是排查 Hysteria 2 时一个非常重要的判断。

如果日志显示：

```text
server up and running
```

只能说明：

**Hysteria 2 进程成功启动。**

并不能证明：

```text
公网 UDP
↓
服务器
↓
Hysteria 2
```

整个链路都是通的。

因此还需要继续验证：

* DNS；
* UDP；
* TLS；
* 密码；
* 客户端配置。

---

# 二十、查看服务是否监听

可以使用：

```bash
sudo ss -lunp | grep 443
```

重点是：

```text
udp
```

如果你只看到：

```text
tcp
```

不要直接认为 Hysteria 2 已经正常。

Hysteria 2 的核心传输依赖 UDP / QUIC，因此 UDP 监听状态非常重要。

---

# 二十一、建议使用 systemd 管理服务

测试阶段可以手动：

```bash
./hysteria server
```

但长期运行不建议一直开着 SSH 窗口。

可以创建：

```text
/etc/systemd/system/hysteria-server.service
```

内容例如：

```ini
[Unit]
Description=Hysteria 2 Server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/hysteria server -c /etc/hysteria/config.yaml
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

然后：

```bash
sudo systemctl daemon-reload
```

启动：

```bash
sudo systemctl enable --now hysteria-server
```

查看：

```bash
sudo systemctl status hysteria-server
```

---

# 二十二、日志应该怎么看？

如果服务启动失败，不要第一时间重新安装。

先看：

```bash
sudo journalctl -u hysteria-server -n 100 --no-pager
```

实时查看：

```bash
sudo journalctl -u hysteria-server -f
```

重点观察：

```text
certificate
TLS
permission
bind
address already in use
authentication
configuration
```

这些关键词通常比“客户端连不上”更有价值。

---

# 二十三、最常见的问题：443 已经被其他程序占用

例如你的服务器已经运行：

```text
Nginx
Caddy
Apache
其他 HTTP/3 服务
```

那么：

```yaml
listen: :443
```

可能无法正常绑定。

检查：

```bash
sudo ss -lntup | grep :443
```

以及：

```bash
sudo lsof -i :443
```

如果发现其他服务已经占用了相关地址或端口，就需要重新规划服务端口和反向代理结构。

---

# 二十四、为什么 Hysteria 2 默认喜欢使用 443？

因为 Hysteria 2 使用 QUIC / HTTP/3 体系。

官方配置将默认监听端口设为：

```text
443
```

并且其协议设计可以表现为 HTTP/3 流量。

但需要再次强调：

```text
TCP 443 ≠ UDP 443
```

不要因为：

```text
网站 HTTPS = TCP 443
```

就认为：

```text
Hysteria 2 = TCP 443
```

这是两个不同的传输路径。

---

# 二十五、第六步：在 Clash Verge Rev 中配置 Hysteria 2

Clash Verge Rev 使用 Mihomo 内核时，可以直接在代理配置中定义 Hysteria 2 节点。

Mihomo 当前文档中的 Hysteria2 配置字段包括：

```text
type
server
port
password
up
down
obfs
obfs-password
sni
skip-cert-verify
fingerprint
alpn
```

并支持端口跳跃等相关配置。

一个基础客户端节点可以写成：

```yaml
proxies:
  - name: "HY2-Server"
    type: hysteria2
    server: hy2.example.com
    port: 443
    password: "CHANGE_THIS_TO_YOUR_PASSWORD"
    sni: hy2.example.com
    skip-cert-verify: false
    alpn:
      - h3
```

---

# 二十六、为什么客户端必须配置 SNI？

TLS 连接需要知道：

**你希望验证哪个服务器名称。**

例如：

```yaml
server: hy2.example.com
```

通常可以直接：

```yaml
sni: hy2.example.com
```

Hysteria 2 官方客户端配置中也说明，如果没有显式指定 SNI，服务器名称可以从 `server` 字段提取。

所以最简单的配置：

```yaml
server: hy2.example.com
sni: hy2.example.com
```

通常是最容易理解的。

---

# 二十七、不要随便打开 skip-cert-verify

很多教程为了“先跑起来”，会写：

```yaml
skip-cert-verify: true
```

然后问题解决了。

这实际上绕开了证书验证。

如果你使用正常的公网域名和有效证书，更建议：

```yaml
skip-cert-verify: false
```

也就是：

**让客户端正常验证服务器证书。**

只有在你明确理解风险和使用场景时，才考虑关闭验证。

---

# 二十八、TLS 证书错误应该怎么排查？

如果客户端提示类似：

```text
certificate verify failed
```

首先检查：

```text
server
sni
证书域名
系统时间
证书有效期
```

例如：

```yaml
server: hy2.example.com
sni: hy2.example.com
```

而证书却签发给：

```text
other.example.com
```

就可能产生验证失败。

---

# 二十九、可以使用 OpenSSL 检查证书

例如：

```bash
openssl s_client \
  -connect hy2.example.com:443 \
  -servername hy2.example.com
```

然后查看证书信息。

如果需要查看证书 SHA-256 指纹：

```bash
openssl x509 \
  -noout \
  -fingerprint \
  -sha256 \
  -in server.crt
```

Hysteria 2 客户端也支持通过 `pinSHA256` 对服务器证书指纹进行验证；Mihomo 则提供对应的 `fingerprint` 配置。

---

# 三十、什么情况下需要 fingerprint？

普通用户通常不需要一开始就配置。

例如：

```yaml
fingerprint: xxxx
```

属于更进一步的证书固定策略。

如果你只是想：

```text
域名
+
正常证书
+
正常 TLS 验证
```

那么先保持：

```yaml
skip-cert-verify: false
```

就足够了。

不要为了让配置看起来复杂而添加自己不了解的字段。

---

# 三十一、第七步：客户端和服务端密码必须完全一致

服务端：

```yaml
auth:
  type: password
  password: ABC123
```

客户端：

```yaml
password: "ABC123"
```

必须完全一致。

下面这些都会导致认证失败：

```text
ABC123
abc123
ABC123 
ABC123!
```

密码是区分大小写的。

如果客户端一直出现：

```text
authentication failed
```

第一件应该检查的事情就是：

**密码。**

---

# 三十二、Hysteria 2 URI 也可以用于客户端

Hysteria 2 定义了 URI Scheme。

基本形式：

```text
hysteria2://[auth@]hostname[:port]/?[key=value]
```

也可以使用：

```text
hy2://
```

形式。

例如概念上：

```text
hysteria2://PASSWORD@hy2.example.com:443/?sni=hy2.example.com
```

但实际分享时一定要注意：

**URI 中可能直接包含认证信息。**

因此不要把包含真实密码的 URI：

* 提交到公开 GitHub；
* 放进 Issue；
* 放进 README；
* 发到公共论坛；
* 上传到公开日志。

---

# 三十三、为什么 GitHub 上不能放真实 Hysteria2 配置？

这是非常重要的一点。

不要提交：

```yaml
password: your-real-password
```

也不要提交：

```text
hysteria2://real-password@server.example.com
```

即使仓库删除了文件，也不代表历史提交一定不存在。

更安全的 Wiki 示例应该使用：

```yaml
server: hy2.example.com
password: CHANGE_THIS
```

或者：

```yaml
password: YOUR_HYSTERIA2_PASSWORD
```

---

# 三十四、第八步：是否需要设置 up / down？

Mihomo 支持：

```yaml
up: "30 Mbps"
down: "200 Mbps"
```

Hysteria 2 本身也提供带宽相关配置。Mihomo 文档将 `up/down` 标记为 Brutal 速率控制相关字段，并支持单位写法。

但是：

**不要看到 VPS 标称 1 Gbps，就直接写：**

```yaml
down: "1000 Mbps"
```

服务器实际出口能力可能根本没有那么高。

---

# 三十五、带宽参数应该怎么理解？

假设服务器实际能够稳定提供：

```text
100 Mbps
```

你却告诉客户端：

```yaml
down: "1000 Mbps"
```

这并不会凭空创造：

```text
1 Gbps
```

网络容量仍然受到：

```text
服务器出口
线路
运营商
拥塞
客户端网络
```

等因素限制。

因此更合理的做法是：

**先测试实际网络，再考虑是否需要调整带宽参数。**

---

# 三十六、不要把 Hysteria 2 当成“带宽放大器”

这是非常常见的误解。

Hysteria 2 可以利用 QUIC 和拥塞控制等机制适应不同网络条件。

但它无法突破：

```text
服务器出口带宽
```

和：

```text
物理线路质量
```

的上限。

如果 VPS：

```text
出口只有 50 Mbps
```

配置：

```yaml
down: "500 Mbps"
```

并不会让它变成 500 Mbps。

---

# 三十七、第九步：是否需要开启 Salamander？

Hysteria 2 支持 QUIC 流量混淆。

官方当前服务端文档提供了：

```yaml
obfs:
  type: salamander
  salamander:
    password: YOUR_OBFS_PASSWORD
```

等配置方式。

Mihomo 的 Hysteria2 配置则使用：

```yaml
obfs: salamander
obfs-password: YOUR_OBFS_PASSWORD
```

目前 Mihomo 文档标注 Hysteria2 的 `obfs` 类型为 `salamander`。

---

# 三十八、混淆密码和认证密码不是一回事

这是配置中非常容易混淆的地方。

例如：

```yaml
password: AUTH_PASSWORD
```

这是：

**Hysteria 2 身份认证密码。**

而：

```yaml
obfs-password: OBFS_PASSWORD
```

是：

**混淆密码。**

两者可以设置成不同值。

例如：

```text
认证密码：
A-long-random-auth-password

混淆密码：
Another-random-obfs-password
```

这样管理起来更加清晰。

---

# 三十九、服务端开启 Salamander 后，客户端也要匹配

如果服务端：

```yaml
obfs:
  type: salamander
```

客户端却没有：

```yaml
obfs: salamander
```

以及正确的：

```yaml
obfs-password
```

那么连接就不会正常工作。

因此：

```text
Server obfs
        ↕
Client obfs
```

必须匹配。

---

# 四十、什么时候不要开启 obfs？

如果你的目标只是：

```text
正常使用 Hysteria 2
```

并且当前网络：

```text
UDP / QUIC 正常
```

那么不需要为了“高级配置”强行打开 obfs。

官方文档明确说明，启用 obfuscation 后会使服务器与标准 QUIC 连接不兼容，也就不再作为标准 HTTP/3 服务工作。

所以：

**obfs 是针对特定网络条件的配置，不应该被当成默认性能开关。**

---

# 四十一、第十步：检查 Clash Verge Rev 配置

一个基础节点可以保持非常简单：

```yaml
proxies:
  - name: "Hysteria2-Server"
    type: hysteria2
    server: hy2.example.com
    port: 443
    password: "YOUR_PASSWORD"
    sni: hy2.example.com
    skip-cert-verify: false
    alpn:
      - h3
```

然后加入代理组：

```yaml
proxy-groups:
  - name: "Proxy"
    type: select
    proxies:
      - "Hysteria2-Server"
      - DIRECT
```

再根据自己的规则选择：

```yaml
rules:
  - MATCH,Proxy
```

这只是测试用结构。

实际使用时，可以根据你的规则体系继续扩展。

---

# 四十二、为什么测试阶段不要一开始就加入几十条规则？

因为这样很难定位问题。

例如：

```text
Hysteria2
DNS
TUN
Fake-IP
Rule
Proxy Group
IPv6
Fallback
```

全部同时修改。

最后出现：

```text
打不开网站
```

你根本不知道是哪一层出了问题。

更推荐：

```text
第一阶段
Hysteria2 节点直连测试

↓

第二阶段
加入 Proxy Group

↓

第三阶段
加入 Rules

↓

第四阶段
开启 TUN

↓

第五阶段
优化 DNS
```

这是一种非常实用的排错顺序。

---

# 四十三、先测试节点，再测试 TUN

第一次部署时，不建议直接：

```text
Hysteria2
+
TUN
+
Fake-IP
+
DNS
+
复杂规则
```

全部一起开启。

先确认：

```text
Clash Verge Rev
       ↓
Hysteria2
       ↓
服务器
       ↓
目标网站
```

能够正常工作。

然后再加入：

```text
TUN
```

最后再处理：

```text
DNS
Fake-IP
Rule
```

这样排错速度会快很多。

---

# 四十四、Hysteria2 连接失败时，先判断是哪一层失败

可以把故障分成四类。

### 第一类：根本连接不到服务器

重点检查：

```text
DNS
UDP 443
安全组
UFW
服务器监听
```

---

### 第二类：能够连接，但 TLS 失败

重点检查：

```text
域名
SNI
证书
系统时间
skip-cert-verify
```

---

### 第三类：TLS 正常，但认证失败

重点检查：

```text
password
```

---

### 第四类：节点连接成功，但是访问网站失败

重点检查：

```text
DNS
代理规则
IPv4 / IPv6
目标站点
服务器出口
```

这个分类比“反复换节点”有效得多。

---

# 四十五、故障一：客户端一直 Timeout

这是最典型的问题。

如果：

```text
Clash Verge Rev
       ↓
Timeout
```

优先检查：

```text
1. 域名是否正确
2. UDP 443 是否开放
3. 云安全组是否允许 UDP
4. UFW 是否允许 UDP
5. Hysteria2 是否监听 UDP
6. 服务器 IP 是否正确
```

不要第一时间怀疑密码。

因为：

**如果 UDP 根本没有到达服务器，密码甚至还没有机会被验证。**

---

# 四十六、故障二：服务端正常，但是客户端没有任何反应

先看服务器：

```bash
sudo journalctl -u hysteria-server -f
```

然后在 Clash Verge Rev 中重新连接。

如果服务器日志：

**完全没有任何连接记录。**

那么问题更可能发生在：

```text
客户端
↓
互联网
↓
安全组
↓
服务器防火墙
```

而不是：

```text
Hysteria 2 password
```

---

# 四十七、故障三：服务端能看到连接，但认证失败

如果日志已经能够看到客户端连接。

说明：

```text
UDP
↓
服务器
↓
Hysteria2
```

基本已经打通。

此时重点检查：

```yaml
password:
```

客户端：

```yaml
password:
```

是否完全一致。

如果使用了：

```text
userpass
```

还要检查用户名和密码格式。

Hysteria 2 官方服务端支持 password、userpass、HTTP 和 command 等认证方式。

---

# 四十八、故障四：证书验证失败

检查：

```yaml
server: hy2.example.com
sni: hy2.example.com
skip-cert-verify: false
```

然后确认：

```text
证书域名
=
SNI
=
实际服务器域名
```

如果三者没有对应关系，就容易出现 TLS 错误。

---

# 四十九、故障五：Hysteria2 能连，但网页打不开

这种情况通常已经不是 Hysteria 2 服务端启动问题。

可以继续检查：

```text
DNS
```

例如：

```text
节点：
Connected

但是：

example.com
打不开
```

可以分别测试：

```text
IPv4
IPv6
DNS
代理规则
```

如果只有部分域名打不开，则更加需要检查 DNS 和规则。

---

# 五十、故障六：只有部分网站无法访问

例如：

```text
GitHub 正常
Google 正常
某个网站打不开
```

不要马上重装 Hysteria 2。

可能是：

```text
DNS 返回问题
IPv6 路由
目标站点限制
MTU
代理规则
```

尤其是：

**IPv4 正常，IPv6 异常。**

如果客户端优先选择 IPv6，而服务器到目标站点的 IPv6 路由质量不好，就可能出现：

```text
某些网站打开很慢
某些网站完全超时
```

---

# 五十一、IPv6 问题怎么定位？

如果你怀疑 IPv6，可以临时进行 IPv4-only 测试。

在支持的客户端配置中指定：

```yaml
ip-version: ipv4
```

然后重新测试。

如果：

```text
IPv4 正常
IPv6 异常
```

那么问题就缩小到了：

```text
IPv6 DNS
+
IPv6 路由
+
IPv6 出口
```

而不是 Hysteria 2 本身。

---

# 五十二、UDP 丢包为什么会影响 Hysteria 2？

Hysteria 2 建立在 QUIC 之上。

因此：

```text
UDP 丢包
```

会直接影响连接质量。

如果服务器：

```text
CPU 很强
内存很多
```

但是线路：

```text
UDP 丢包严重
```

最终体验仍然可能很差。

所以判断 Hysteria 2 好不好用时：

**不要只看 VPS 的 CPU 和内存。**

更应该关注：

```text
延迟
丢包
抖动
UDP 连通性
出口带宽
```

---

# 五十三、为什么测速很快，但网页体验一般？

这是一个非常典型的问题。

测速主要反映：

```text
吞吐能力
```

网页打开还受到：

```text
DNS
TLS
TCP / QUIC 建连
首包
目标服务器
规则
资源数量
```

影响。

因此：

```text
测速 500 Mbps
```

并不意味着：

```text
每个网页都能瞬间打开。
```

---

# 五十四、不要只用一个测速网站判断 Hysteria 2

更可靠的方式是：

```text
网站访问
+
文件下载
+
视频
+
GitHub
+
DNS
+
延迟
```

综合判断。

例如：

| 测试项目   | 观察内容     |
| ------ | -------- |
| 延迟     | 首次连接响应   |
| 小文件    | 建连效率     |
| 大文件    | 持续吞吐     |
| 视频     | 长连接稳定性   |
| GitHub | 国际网络稳定性  |
| DNS    | 域名解析速度   |
| IPv6   | 双栈表现     |
| UDP    | QUIC 连通性 |

这样得到的结果更接近真实使用。

---

# 五十五、端口跳跃是什么？

Hysteria 2 支持端口跳跃相关配置。

服务端可以配置端口范围，例如：

```text
443-8443
```

客户端则可以使用对应的：

```yaml
ports:
```

Mihomo 当前 Hysteria2 配置中提供 `ports` 与 `hop-interval` 字段；配置 `ports` 后会启用端口跳跃，并忽略单独的 `port`。

但这不是普通用户必须开启的功能。

---

# 五十六、端口跳跃什么时候有意义？

它更适合：

```text
需要多个 UDP 端口
+
网络环境对单一 UDP 端口不稳定
```

的场景。

但端口跳跃会增加：

```text
服务器防火墙规则
云安全组
客户端配置
排查复杂度
```

所以第一次部署：

**先使用单一 UDP 端口。**

例如：

```text
UDP 443
```

确认稳定之后，再考虑是否需要扩展。

---

# 五十七、为什么不要一开始就改很多 QUIC 参数？

Hysteria 2 / QUIC 有很多高级参数。

例如：

```text
窗口
拥塞控制
MTU
带宽
QUIC 参数
```

这些配置确实可以调整。

但是：

**默认值通常应该作为第一阶段基准。**

如果你一次修改：

```text
MTU
窗口
BBR
带宽
obfs
端口
IPv6
```

然后速度下降。

你很难知道到底是哪一项造成的。

---

# 五十八、正确的性能优化顺序

更建议：

```text
第一步
确认 UDP 正常

↓

第二步
确认 TLS 正常

↓

第三步
确认认证正常

↓

第四步
测试基础速度

↓

第五步
测试延迟和丢包

↓

第六步
观察 CPU / 内存

↓

第七步
针对瓶颈调整
```

而不是：

```text
看到别人配置什么
就全部复制。
```

---

# 五十九、服务器 CPU 很高怎么办？

先确认：

```bash
top
```

或者：

```bash
htop
```

观察：

```text
hysteria
```

进程是否持续占用大量 CPU。

如果 CPU 很高：

不要直接认为 Hysteria 2 有问题。

还需要排除：

```text
服务器是否同时运行网站
数据库
Docker
监控
其他代理
挖矿程序
```

等因素。

---

# 六十、服务器内存很高怎么办？

Hysteria 2 服务端本身不是一个应该无限吃内存的服务。

可以检查：

```bash
free -h
```

然后：

```bash
ps aux --sort=-%mem | head
```

如果发现真正占用大量内存的是：

```text
其他服务
```

那么应该从系统整体排查。

---

# 六十一、不要为了“性能”关闭 TLS 验证

有些所谓优化教程会建议：

```yaml
skip-cert-verify: true
```

这种做法并不是性能优化的正确方向。

正常情况下：

```yaml
skip-cert-verify: false
```

更合理。

如果 TLS 验证真的存在问题：

应该解决：

```text
域名
证书
SNI
CA
```

而不是直接跳过验证。

---

# 六十二、Hysteria 2 与 Clash Verge Rev 的关系

可以把它们理解成：

```text
Hysteria 2
=
代理协议 / 服务端与传输机制

Clash Verge Rev
=
图形化客户端

Mihomo
=
实际负责代理协议处理的内核
```

因此：

你在 Clash Verge Rev 中看到：

```text
Hysteria2
```

并不意味着 Clash Verge Rev 自己提供 Hysteria 2 服务端。

真正的结构更接近：

```text
Clash Verge Rev
        ↓
Mihomo
        ↓
Hysteria2 Client
        ↓
Internet
        ↓
Hysteria2 Server
```

Mihomo 当前文档提供了独立的 Hysteria2 代理配置项。

---

# 六十三、Hysteria2 服务端和 Mihomo 服务端不是同一套配置

这是另一个很容易混淆的问题。

服务端：

```yaml
listen: :443

auth:
  type: password
  password: ...

acme:
  ...
```

客户端：

```yaml
proxies:
  - name: HY2
    type: hysteria2
    server: ...
    port: 443
    password: ...
```

它们不是把同一份 YAML 放到两边。

而是：

```text
Server Config
        ↕
协议参数匹配
        ↕
Client Config
```

---

# 六十四、如果使用 Clash Verge Rev，建议先使用最小配置

第一次连接时：

```yaml
proxies:
  - name: "HY2-Test"
    type: hysteria2
    server: hy2.example.com
    port: 443
    password: "YOUR_PASSWORD"
    sni: hy2.example.com
    skip-cert-verify: false
    alpn:
      - h3
```

先不要加入：

```text
obfs
port hopping
fingerprint
复杂 DNS
复杂 Rule
TUN
```

等节点确认正常，再逐项增加。

---

# 六十五、一个完整的测试思路

可以按照这个顺序操作。

## 第一步

测试域名：

```bash
dig +short hy2.example.com
```

---

## 第二步

检查 UDP 443：

```text
云安全组
+
UFW
```

---

## 第三步

检查 Hysteria 2：

```bash
sudo ss -lunp | grep 443
```

---

## 第四步

检查服务：

```bash
sudo systemctl status hysteria-server
```

---

## 第五步

查看日志：

```bash
sudo journalctl -u hysteria-server -f
```

---

## 第六步

Clash Verge Rev 添加最小节点。

---

## 第七步

测试：

```text
节点连接
↓
网页
↓
DNS
↓
下载
↓
视频
```

---

# 六十六、一个非常实用的排错表

| 现象                    | 优先检查                    |
| --------------------- | ----------------------- |
| 完全 Timeout            | UDP / 防火墙 / 安全组         |
| 服务器无连接日志              | UDP 链路                  |
| TLS 错误                | SNI / 证书 / 时间           |
| Authentication Failed | password                |
| 开启 obfs 后失败           | obfs 类型 / obfs-password |
| 节点连接但网页打不开            | DNS / Rule              |
| 部分网站打不开               | IPv6 / DNS / 目标站        |
| 速度很慢                  | 丢包 / 路由 / 带宽            |
| 速度忽快忽慢                | UDP / 拥塞 / 线路           |
| 重启服务器后失效              | systemd                 |
| 443 无法绑定              | 端口冲突                    |
| 配置修改后启动失败             | YAML / 字段版本             |

---

# 六十七、YAML 最容易出现的问题

Hysteria 2 配置大量使用 YAML。

因此：

```yaml
auth:
  type: password
  password: "example"
```

和：

```yaml
auth:
    type: password
      password: "example"
```

并不是一回事。

YAML 对缩进非常敏感。

建议：

**统一使用两个空格。**

不要在同一份文件中混用：

```text
Tab
空格
```

---

# 六十八、密码中包含特殊字符怎么办？

如果密码包含：

```text
:
#
@
!
&
```

等特殊字符，建议使用引号：

```yaml
password: "your-special-password"
```

这样可以减少 YAML 解析问题。

尤其是：

```text
#
```

在 YAML 中可能被解释成注释。

例如：

```yaml
password: abc#123
```

就可能产生与你预期不同的解析结果。

因此：

```yaml
password: "abc#123"
```

更加稳妥。

---

# 六十九、不要把注释写进真实密码后面

例如：

```yaml
password: abc123 # my password
```

YAML 可能把：

```text
# my password
```

解释为注释。

如果你的密码本身包含：

```text
#
```

就更应该使用引号。

---

# 七十、如何安全地更新 Hysteria 2？

长期运行服务器时，不要：

```text
下载新版
覆盖文件
直接启动
```

更建议：

```text
备份配置
↓
确认当前版本
↓
替换程序
↓
检查配置兼容性
↓
重启
↓
查看日志
↓
测试客户端
```

备份：

```bash
sudo cp /etc/hysteria/config.yaml \
  /etc/hysteria/config.yaml.bak
```

然后再进行升级。

---

# 七十一、升级之后发现无法启动怎么办？

首先：

```bash
sudo systemctl status hysteria-server
```

然后：

```bash
sudo journalctl -u hysteria-server -n 100 --no-pager
```

如果出现配置字段相关错误：

不要立即继续修改十几个参数。

应该：

```text
确认版本
↓
查看当前版本对应文档
↓
确认字段
↓
逐项恢复
```

因为协议软件的配置项会随着版本变化。

---

# 七十二、为什么不能长期照抄旧教程？

Hysteria 2 的配置文档本身会随着版本持续更新。

例如目前的官方文档已经包含：

```text
TLS
ECH
Obfuscation
QUIC
Bandwidth
Authentication
DNS
Sniff
ACL
Outbounds
Masquerade
Realms
```

等更多功能。

Mihomo 的 Hysteria2 配置也在持续增加和调整，例如当前文档已经包含：

```text
bbr-profile
realm-opts
ports
hop-interval
fingerprint
alpn
```

等字段。

所以：

**看到一年前的配置，不要直接全部复制。**

先确认当前版本支持什么。

---

# 七十三、Hysteria 2 的性能优化应该从哪里开始？

如果基础连接已经正常，可以从四个方向观察：

```text
1. 网络线路
2. UDP 质量
3. 服务器出口
4. 拥塞控制
```

而不是一上来修改几十个参数。

---

# 七十四、第一优先级：线路

如果：

```text
服务器 → 客户端
```

距离很远。

那么：

```text
延迟
丢包
抖动
```

都会影响体验。

例如：

```text
服务器配置很好
CPU 很强
```

但是：

```text
客户端 → VPS
```

本身线路质量很差。

最终体验仍然不会理想。

---

# 七十五、第二优先级：UDP

因为 Hysteria 2 使用 QUIC / UDP。

所以应该关注：

```text
UDP 是否被限制
UDP 丢包
UDP 延迟
UDP 抖动
```

如果 UDP 本身质量差：

再怎么调 YAML，也很难得到稳定结果。

---

# 七十六、第三优先级：出口带宽

服务器本身：

```text
1 Gbps
```

不代表：

```text
任何时间
任何方向
任何目标
```

都能跑到 1 Gbps。

实际速度还受到：

```text
服务器商家策略
国际出口
目标网站
线路拥塞
客户端网络
```

影响。

因此不要把：

```text
VPS 套餐标称带宽
```

直接当作：

```text
Hysteria2 实际速度
```

---

# 七十七、第四优先级：拥塞控制

Hysteria 2 的设计中包含带宽和拥塞控制相关机制。

官方完整配置文档也专门提供了：

```text
QUIC 参数
带宽
拥塞控制
带宽协商
```

等章节。

因此，如果你真的要做性能调优，应该先理解：

```text
网络发生了什么
```

再修改：

```text
参数
```

而不是把所有高级参数直接复制过来。

---

# 七十八、为什么“配置越复杂”不等于“性能越高”？

一个很常见的配置：

```yaml
server: ...
port: ...
password: ...
up: ...
down: ...
obfs: ...
obfs-password: ...
sni: ...
fingerprint: ...
alpn: ...
ports: ...
hop-interval: ...
```

看起来非常专业。

但如果你：

```text
不知道每个字段的作用
```

那么实际上是在增加：

```text
故障点
```

对于第一套服务器：

**最简单的可用配置往往是最好的起点。**

---

# 七十九、推荐的第一套生产配置思路

如果目标是：

```text
个人长期使用
```

可以从：

```text
单域名
+
单 UDP 端口
+
有效 TLS
+
强密码
+
默认 QUIC 参数
+
正常 DNS
```

开始。

也就是：

```text
Domain
   ↓
TLS
   ↓
UDP 443
   ↓
Hysteria2
   ↓
Mihomo
   ↓
Clash Verge Rev
```

等稳定运行之后，再考虑：

```text
obfs
port hopping
fingerprint
ECH
Realm
```

等高级功能。

---

# 八十、一个值得长期保留的服务端目录结构

可以考虑：

```text
/etc/hysteria/
├── config.yaml
├── config.yaml.bak
├── server.crt
└── server.key
```

如果使用 ACME：

```text
/etc/hysteria/
└── config.yaml
```

让证书由 ACME 机制管理。

这样更新程序时不会把：

```text
程序文件
证书
配置
```

混为一谈。

---

# 八十一、Hysteria 2 是否适合所有网络？

不是。

它最大的特点之一就是：

**使用 UDP / QUIC。**

因此：

如果当前网络：

```text
UDP 很稳定
```

那么 Hysteria 2 可能非常适合。

如果当前网络：

```text
UDP 经常丢包
UDP 被限制
QUIC 表现很差
```

那么即使服务器配置非常好，也不一定有好的体验。

所以协议选择应该建立在：

**实际网络条件**

而不是“哪个协议看起来更新”之上。

---

# 八十二、Hysteria 2 与 TCP 协议应该怎么比较？

不要简单问：

```text
Hysteria2 快不快？
```

更合理的问题是：

```text
在我的网络环境中，
Hysteria2 是否比 TCP 协议更加稳定？
```

可以测试：

```text
Hysteria2
vs
其他 TCP 协议
```

观察：

```text
平均延迟
连接成功率
下载速度
视频稳定性
网页首开
长时间运行
```

然后再决定。

---

# 八十三、不要只看 Speedtest

Speedtest 可以反映某一类网络吞吐。

但它不能完全代表：

```text
GitHub
Google
视频网站
API
小文件
大量短连接
```

等场景。

因此 Hysteria 2 的实际体验应该通过：

**真实应用场景测试。**

---

# 八十四、如何判断服务器真的部署成功？

可以用下面这个标准。

### 第一层：进程

```text
Hysteria 2 正常启动
```

### 第二层：监听

```text
UDP 443 正常监听
```

### 第三层：公网

```text
云安全组允许 UDP 443
```

### 第四层：TLS

```text
证书有效
SNI 正确
```

### 第五层：认证

```text
密码正确
```

### 第六层：客户端

```text
Clash Verge Rev 节点 Connected
```

### 第七层：实际访问

```text
网页正常
DNS 正常
下载正常
```

做到第七层，才算真正完成。

---

# 八十五、一个完整的部署检查清单

部署完成之后，可以逐项检查：

```text
[ ] 域名已经解析
[ ] A / AAAA 记录正确
[ ] 服务器公网 IP 正确
[ ] UDP 443 已开放
[ ] 云安全组已开放 UDP
[ ] Linux 防火墙已开放 UDP
[ ] Hysteria 2 程序可以运行
[ ] config.yaml 没有 YAML 错误
[ ] TLS 证书正常
[ ] 证书域名正确
[ ] auth password 已设置
[ ] 服务成功启动
[ ] systemd 已配置
[ ] UDP 443 正常监听
[ ] Clash Verge Rev 节点已添加
[ ] server 正确
[ ] port 正确
[ ] password 正确
[ ] sni 正确
[ ] skip-cert-verify 设置合理
[ ] alpn 与服务端匹配
[ ] 首次连接成功
[ ] 网页访问正常
[ ] DNS 正常
[ ] IPv4 正常
[ ] IPv6 已单独测试
[ ] 长时间连接稳定
```

---

# 八十六、最小可用配置与生产配置不要混在一起

这是部署 Hysteria 2 时一个非常重要的思维方式。

### 最小配置

目标：

```text
先跑起来
```

包含：

```text
listen
TLS
auth
```

---

### 稳定配置

目标：

```text
长期运行
```

增加：

```text
systemd
日志
备份
防火墙
监控
```

---

### 优化配置

目标：

```text
针对特定线路调优
```

再考虑：

```text
bandwidth
congestion control
obfs
port hopping
fingerprint
IPv6
```

这样结构会清晰很多。

---

# 八十七、为什么建议先建立“基准配置”？

假设第一天：

```text
Hysteria2 默认参数
```

测试结果：

```text
下载 200 Mbps
延迟 80 ms
丢包 0.5%
```

之后你修改：

```text
MTU
+
窗口
+
up/down
+
obfs
```

变成：

```text
下载 120 Mbps
延迟 90 ms
丢包 1.2%
```

这时候你知道：

**优化没有带来正收益。**

如果没有基准数据，你只能凭感觉判断。

所以：

**每次只修改一个重要变量。**

---

# 八十八、适合 Clash Verge Rev 用户的最终思路

如果你使用 Clash Verge Rev + Mihomo，建议把 Hysteria 2 当成整个代理系统中的一个节点。

不要把它孤立看待。

完整结构可以是：

```text
                 ┌── DNS
                 │
Clash Verge Rev ─┼── Rules
                 │
                 ├── TUN
                 │
                 └── Mihomo
                         │
                         ▼
                    Hysteria2
                         │
                         ▼
                       VPS
                         │
                         ▼
                      Internet
```

当某个网站打不开时：

不要只检查 Hysteria 2。

还应该检查：

```text
DNS
Rule
TUN
IPv4/IPv6
```

---

# 八十九、关于 DNS 的一个额外提醒

Hysteria 2 本身解决的是：

```text
代理传输
```

它并不意味着：

```text
DNS 自动变得完美
```

如果 Clash Verge Rev 开启了：

```text
TUN
Fake-IP
DNS
```

那么 DNS 仍然应该单独规划。

例如：

```text
应用
 ↓
Mihomo DNS
 ↓
规则
 ↓
Hysteria2
```

而不是简单认为：

```text
Hysteria2 = DNS 解决方案
```

这也是为什么 Hysteria2 Server Setup 最好和：

```text
DNS-Leak-Protection-Setup
Fake-IP-vs-Redir-Host
Enable-TUN-Mode
```

等 Wiki 文章互相连接。

---

# 九十、Hysteria 2 Server Setup 最容易犯的十个错误

## 1. 只开放 TCP 443

正确检查：

```text
UDP 443
```

---

## 2. 域名没有解析到 VPS

检查：

```bash
dig +short hy2.example.com
```

---

## 3. 云安全组没有开放 UDP

服务器内部防火墙正确也没有用。

---

## 4. 客户端密码错误

确认：

```text
Server password
=
Client password
```

---

## 5. SNI 写错

例如证书是：

```text
hy2.example.com
```

客户端却写：

```text
server.example.com
```

---

## 6. 随意打开 skip-cert-verify

这不是正常的 TLS 优化方法。

---

## 7. 服务端开启 obfs，客户端没有同步

两边参数必须匹配。

---

## 8. 一开始修改太多高级参数

先用默认配置建立基准。

---

## 9. 没有使用 systemd

服务器重启后服务可能不会自动恢复。

---

## 10. 把真实密码提交到 GitHub

这是最不应该发生的错误之一。

---

# 九十一、最终推荐的部署路线

如果你第一次搭建 Hysteria 2，可以直接按照下面路线：

```text
准备 VPS
   ↓
准备域名
   ↓
配置 A / AAAA
   ↓
确认 DNS
   ↓
开放 UDP 443
   ↓
安装 Hysteria 2
   ↓
配置 TLS
   ↓
设置强密码
   ↓
启动服务
   ↓
检查 UDP 监听
   ↓
配置 systemd
   ↓
Clash Verge Rev 添加节点
   ↓
测试连接
   ↓
测试网页
   ↓
测试 DNS
   ↓
测试 IPv4 / IPv6
   ↓
记录基准速度
   ↓
再考虑性能优化
```

不要跳过前面的基础步骤，直接进入：

```text
obfs
port hopping
ECH
QUIC tuning
```

否则后面出现问题时，很难定位。

---

# 九十二、总结

Hysteria 2 Server Setup 真正困难的地方，并不是把一个二进制文件启动起来。

真正需要注意的是：

**服务器网络、UDP、TLS、认证、客户端配置以及 Mihomo 的代理链路必须同时匹配。**

一个正常工作的 Hysteria 2 环境大致应该是：

```text
Domain
   ↓
DNS
   ↓
VPS Public IP
   ↓
UDP 443
   ↓
Firewall
   ↓
Hysteria 2
   ↓
TLS / QUIC
   ↓
Authentication
   ↓
Mihomo
   ↓
Clash Verge Rev
```

其中最值得记住的几个问题是：

### 第一

**Hysteria 2 依赖 UDP / QUIC。**

所以不要只检查 TCP 443。

### 第二

**TLS 证书、域名和 SNI 应该保持一致。**

### 第三

**服务端密码和客户端密码必须完全一致。**

### 第四

**obfs 不是必须开启的性能开关。**

需要使用时，两端参数必须匹配。

### 第五

**不要一开始修改大量 QUIC 参数。**

先建立一个稳定的基准配置。

### 第六

**Clash Verge Rev 只是客户端界面，实际 Hysteria 2 节点由 Mihomo 内核负责。**

所以客户端配置应该同时参考：

```text
Clash Verge Rev
+
Mihomo
+
Hysteria 2
```

三个层面的文档。

---

# 下一部分

如果已经成功搭建 Hysteria 2 服务端，下一步就不应该继续重复安装过程。

更有价值的内容是进入实际使用和优化，例如：

* [[Hysteria2-Client-Configuration]]
* [[Hysteria2-Clash-Verge-Rev-Setup]]
* [[Hysteria2-Troubleshooting]]
* [[Hysteria2-Performance-Optimization]]
* [[Hysteria2-UDP-Diagnostics]]
* [[Hysteria2-TLS-Certificate-Setup]]
* [[Hysteria2-Port-Hopping]]
* [[Hysteria2-Obfs-Salamander]]
* [[Mihomo-Configuration-Guide]]
* [[Enable-TUN-Mode]]
* [[DNS-Leak-Protection-Setup]]
* [[Fake-IP-vs-Redir-Host]]
* [[Rule-Based-Proxy-Configuration]]

---

## 参考资料

本文涉及 Hysteria 2 服务端字段、TLS、认证、混淆、QUIC、端口跳跃以及 Mihomo Hysteria2 节点字段时，应优先以当前版本官方文档为准。

* Hysteria 2 服务端文档：[Hysteria 2 Server Documentation](https://v2.hysteria.network/zh/docs/getting-started/Server/?utm_source=chatgpt.com)
* Hysteria 2 完整服务端配置：[Hysteria 2 Full Server Config](https://v2.hysteria.network/zh/docs/advanced/Full-Server-Config/?utm_source=chatgpt.com)
* Hysteria 2 客户端配置：[Hysteria 2 Full Client Config](https://v2.hysteria.network/zh/docs/advanced/Full-Client-Config/?utm_source=chatgpt.com)
* Hysteria 2 URI Scheme：[Hysteria 2 URI Scheme](https://v2.hysteria.network/zh/docs/developers/URI-Scheme/?utm_source=chatgpt.com)
* Mihomo Hysteria2 配置：[Mihomo Hysteria2 Documentation](https://wiki.metacubex.one/config/proxies/hysteria2/?utm_source=chatgpt.com)

> **安全提示：** Wiki 示例中的域名、邮箱、密码、证书路径均为占位内容。部署自己的服务器时，请替换为真实配置；不要将真实密码、私钥或包含认证信息的 Hysteria2 URI 提交到公开 GitHub 仓库。