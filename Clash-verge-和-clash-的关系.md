![Image](https://images.openai.com/static-rsc-4/ujhyA5Xb3kgeRVzbSKsr7-qM2PobsAX2njxSxc6-OW2HK799hS96X1XGMoSz6RvEBhFRgWI3HISWISv1exQZ8ZT4ceHows8N-LuZd4NYPoL1g7U2sQAU3Kz3XtXlIjEUF00AWfQ2xYSpmuFWuahxCD0SUgxZfykesD3mEsFNlQBASBhc2YvBq0UkjVZXUzoQ?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/mfhHkI1fnqGS62xF_tSTt0mmvE4dHJmE7-iQaCKAlEy-cPJliIwhMIaJafoaWiU3xhZbbgFzn22MOhX9-MJAOCM4CWItfS44Hh8OjZGPwU0QFAFNSSedwwVu37s78XffrZhK71YwF2sDR6WISZpMuZzTJMMZXqWj6FuCJQlf592e-vch_JouPcxbqX76kKzk?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/T6KzAYa_M7IttEDQ5UtOviqBM9ujLSGj_Vt7z678ej4RdObT_cAUKkxAzCvftJEPHxuu3KWwjwrJnlmekf8i86m5o-6WiJxVI8dFa7a0Jl6VwyS1yZzS3cxzblkiVbQkT67u_3y35JI2Mwh11sQL2J8uqCoMcmfm0fBXJyEYsweCjVvbFJW1PpvKGLuI4XC6?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/USR-0xOvRM_hPzcudbUvvkCYVQtawDOrTpOF0Se8Lwhi83O-nVvVuJ0rynAefvNrxF-7WK-_ddG2g-L5tusTgEskRF5yktFwDcc55gT4CtU-Ztg_JYhdv_nrwzVdW7SCFZp52T-Q1Txs3x76KFtXWgtQGAH2AiZTKV4yFBnNT54PzNck6VVhlxmm0--m6HvA?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/lk5JBB5KS-UNU_pjcV3bKZR5GBXXLp0-3xS3rnzixOgAez0YGG1ExXnLf6eksr_5pQoFSdeqQ1qWxlMGtVdAMf5LhLTCUUw0oxedmYQnQQ-eIDD4_LKGSz97dbbstt-qbkidHvanqH83aToB1lSYgrLTq7hL4bf_uCX95WVQlB9yMIAUShwtlWNXxTQSAegh?purpose=fullsize)

# Clash Verge 和 Clash 的关系

简单来说：

> **Clash 是核心代理引擎，Clash Verge 是基于 Clash 内核开发的图形化客户端。**

两者不是竞争关系，而是**“发动机”和“汽车外壳”的关系**。

---

## 一句话理解

```text
Clash（核心）
        +
图形界面（GUI）
        =
Clash Verge Rev（完整应用）
```

类似：

```text
Chromium（浏览器内核）
        +
Chrome界面
        =
Google Chrome
```

---

# 1. Clash 是什么？

Clash 最初是一个**代理规则引擎（Proxy Rule Engine）**。

它主要负责：

* 接收网络请求
* 解析规则
* 选择代理节点
* 转发流量
* 管理 DNS
* 执行分流逻辑

核心结构：

```text
应用程序

    ↓

Clash Core

    ↓

规则判断

    ↓

代理节点 / 直连

    ↓

互联网
```

Clash 本身更像一个“后台服务”。

它并不负责：

* 漂亮界面
* 鼠标操作
* 托盘菜单
* 用户交互

---

# 2. Clash Verge 是什么？

Clash Verge Rev 是一个**基于 Clash 内核的桌面客户端**。

它增加了：

* 图形界面
* 配置管理
* 节点切换
* 订阅管理
* 系统代理控制
* TUN 开关
* 日志查看

结构：

```text
                用户

                 ↓

          Clash Verge Rev
          （图形界面）

                 ↓

          Mihomo / Clash Core
          （代理核心）

                 ↓

          网络流量处理
```

---

# 3. 两者核心区别

| 项目      | Clash  | Clash Verge Rev |
| ------- | ------ | --------------- |
| 定位      | 代理核心   | 桌面客户端           |
| 作用      | 处理网络流量 | 让用户方便使用         |
| 是否有界面   | ❌ 无    | ✅ 有             |
| 配置方式    | YAML文件 | 图形化操作           |
| 节点管理    | 手动配置   | 点击管理            |
| 系统代理    | 需要配置   | 一键开启            |
| TUN模式   | 核心支持   | 界面控制            |
| 普通用户友好度 | 低      | 高               |

---

# 4. 为什么后来出现 Clash Verge？

早期：

```text
Clash Core
      +
用户手动编辑yaml
```

使用门槛较高：

例如：

```yaml
proxies:
  - name: Japan
    type: ss
    server: xxx.com
```

普通用户需要理解：

* YAML格式
* 代理协议
* DNS配置
* 路由规则

于是出现大量 GUI 客户端。

---

发展路线：

```text
2018

Clash Core

↓

2020

Clash for Windows

↓

2022

Clash Meta / Mihomo

↓

2023+

Clash Verge Rev
```

---

# 5. Clash Verge 使用的是哪个 Clash？

这里容易混淆。

现在很多人说：

“我用 Clash Verge”

实际上通常是：

```text
Clash Verge Rev

        ↓

Mihomo Core

        ↓

Clash Meta 分支
```

而不是最初的：

```text
原版 Clash Core
```

---

## 原版 Clash

特点：

* Go语言
* 基础规则系统
* 已停止官方维护

---

## Mihomo（Clash Meta）

特点：

* 继承 Clash 架构
* 增加更多协议
* 增强 TUN
* 增强 DNS
* 支持更多网络场景

因此：

现在主流关系：

```text
Clash生态

       Clash理念

            ↓

       Clash Meta

            ↓

        Mihomo

            ↓

     Clash Verge Rev
```

---

# 6. Clash Verge 的优势在哪里？

## ① 降低使用门槛

以前：

```text
编辑config.yaml
修改规则
重启核心
```

现在：

```text
导入订阅

↓

点击节点

↓

开启代理
```

---

## ② 更好的系统集成

支持：

* Windows托盘
* macOS菜单栏
* Linux桌面环境

---

## ③ TUN模式管理

传统：

```text
浏览器
 ↓
系统代理
 ↓
Clash
```

问题：

部分程序不走代理。

TUN：

```text
整个系统

 ↓

虚拟网卡

 ↓

Clash核心

 ↓

规则分流
```

覆盖范围更广。

---

# 7. 一个实际例子

假设你打开浏览器访问：

```
github.com
```

流程：

### 没有 Clash Verge

```text
浏览器

↓

系统网络

↓

互联网
```

---

### 使用 Clash Verge

```text
浏览器

↓

Clash Verge

↓

Mihomo核心

↓

检查规则

↓

选择日本节点

↓

访问GitHub
```

---

# 8. 常见误区

## ❌ “Clash Verge就是新版Clash”

不准确。

正确：

> Clash Verge 是使用 Clash 类核心的客户端。

---

## ❌ “安装Clash Verge就自带节点”

不对。

Clash Verge：

只有软件。

你还需要：

* 配置文件
* 订阅链接
* 自建节点

---

## ❌ “Clash和机场是一回事”

不是。

关系：

```text
机场
↓
提供节点

Clash Verge
↓
管理节点
```

---

# 9. 最终关系图

```text
              用户

               ↓

       Clash Verge Rev
       （图形界面）

               ↓

          Mihomo核心
       （Clash生态核心）

               ↓

     ┌──────────────┐
     │              │
  规则系统       代理协议
     │              │
 DNS分流        节点连接

               ↓

          代理服务器
          （机场/VPS）

               ↓

            Internet
```

---

**总结：**

* **Clash = 代理核心技术**
* **Mihomo = Clash 的增强分支核心**
* **Clash Verge Rev = 使用 Mihomo 核心的现代图形客户端**
* **机场 = 提供代理节点的服务商**

如果把整个生态比作汽车：

> **机场提供道路，Mihomo/Clash 是发动机，Clash Verge Rev 是驾驶仪表盘。**
