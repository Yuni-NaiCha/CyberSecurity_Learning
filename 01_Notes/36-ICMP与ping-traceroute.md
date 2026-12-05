# 36-ICMP 与 ping / traceroute

> 2026-12-03 中午：网络层 ICMP。只写已学和已敲过的内容。
> 纸质原稿在文末。

## 一、ICMP 是什么

- ICMP = 网际控制报文协议（Internet Control Message Protocol）。
- 工作在网络层，报文**封装在 IP 数据报**里发送（IP 协议号 1）。
- 主机和路由器用它发送：
  - **差错报告报文**：告诉源点哪里出了问题。
  - **询问报文**：测试可达性、时间等。
- 目的：更有效地转发 IP 数据报，提高交付成功的机会。

## 二、差错报告报文

| 类型 | 什么时候发 | 备注 |
|---|---|---|
| 终点不可达 | 主机/协议/端口不可达、网络/主机未知等 | 有多个 code |
| 源点抑制 | 路由器/主机拥塞丢包，通知源点降速 | 已废弃，现代网络不用 |
| 时间超过 | TTL 减到 0，或终点在规定时间内收不齐分片 | traceroute 靠它 |
| 参数问题 | 首部字段有误 | 较少见 |
| 改变路由（重定向） | 路由器告诉主机下次走另一个路由器 | 历史/特定场景 |

### 不发送 ICMP 差错报文的情况

1. 对 ICMP 差错报文本身，不再发差错。
2. 对不是第一片的分片，不发差错。
3. 对多播地址的数据报，不发差错。
4. 对特殊地址（如 127.0.0.0/8、0.0.0.0）的数据报，不发差错。

## 三、询问报文

- **回送请求 / 回答**：Echo Request / Echo Reply，用来测试目的主机是否可达。
- **时间戳请求 / 回答**：取当前日期和时间，用于时钟同步/测量；现在很少用。

## 四、ping

- 应用层直接使用网络层的 ICMP，**不经过 TCP/UDP**，没有端口。
- 用 **Echo Request（type 8）** 发出去，对方回 **Echo Reply（type 0）**。
- 能测：通不通、往返时延、丢包率。
- 防火墙可能禁 ICMP，所以“ping 不通”不等于“主机一定挂了”。

```bash
ping -c 4 8.8.8.8
```

## 五、traceroute / tracert

**目标：** 看 IP 数据报从源到目的经过哪些路由器。

原理：TTL 从 1 开始递增；每经过一台路由器 TTL 减 1，减到 0 时路由器回 **ICMP 时间超过**，从而暴露这一跳地址。

| 系统 | 命令 | 默认探测 |
|---|---|---|
| Windows | `tracert` | ICMP Echo |
| Linux | `traceroute` | UDP 高端口（可 `-I` 用 ICMP，`-T` 用 TCP） |

**Linux 默认用 UDP 探测，收到的是 ICMP 差错报文（时间超过/端口不可达）。**

```bash
traceroute 8.8.8.8
traceroute -I 8.8.8.8     # 用 ICMP，更像 Windows
traceroute -T 8.8.8.8     # 用 TCP，常用来穿防火墙
```

**出现 `* * *`：** 该跳没回 ICMP，可能被防火墙/路由器禁了，不代表路径断了。

## 六、Wireshark 看什么

```
icmp
icmp.type == 8     # Echo Request
icmp.type == 0     # Echo Reply
icmp.type == 11    # Time Exceeded
```

**ping 抓包：** 先 8 后 0，成对出现。
**traceroute 抓包：** 多组 TTL 递增的包，配合 Time Exceeded。

## 七、练习

```bash
ping -c 4 8.8.8.8
ping -c 4 www.baidu.com
traceroute 8.8.8.8
traceroute -I 8.8.8.8
```

**Windows 上：**

```cmd
ping -n 4 8.8.8.8
tracert 8.8.8.8
```

## 八、Wireshark 抓包记录

**环境：** Ubuntu 虚拟机（VirtualBox NAT），Wireshark 抓 `enp0s3`，过滤 `icmp`。

**命令：**

```bash
ping -c 4 8.8.8.8
```

**抓到的包：**

```
4 次 Echo Request（Type 8）
4 次 Echo Reply（Type 0）
源地址：10.0.2.15（VirtualBox NAT 地址，不是真实公网 IP）
目的地址：8.8.8.8
```

**Echo Request（Frame 4）：**

```
Type: 8 (Echo (ping) request)
Code: 0
Identifier: 1
Sequence Number: 1
```

![ICMP Echo Request Type 8](images/36-icmp-wireshark-request.png)

**Echo Reply（Frame 5）：**

```
Type: 0 (Echo (ping) reply)
Code: 0
Identifier: 1
Sequence Number: 1
```

![ICMP Echo Reply Type 0](images/36-icmp-wireshark-reply.png)

**终端结果：**

```
4 packets transmitted, 4 received, 0% packet loss
ttl=113
rtt min/avg/max/mdev = 37.573/37.898/38.329/0.274 ms
```

**观察：**

- 先 8 后 0，成对出现；4 组请求/应答。
- 请求和应答的 Identifier、Sequence Number 对应。
- NAT 下源地址是 `10.0.2.15`（VirtualBox NAT 默认地址，不是真实内网 IP）。
- 截图里的 MAC 地址已打码，避免把本机/虚拟机硬件标识带进公开仓库。
- 回包 TTL 113，说明中间经过若干跳（初始 TTL 通常 128 或 64，被路由器递减）。
- ping 的 RTT 与 Wireshark 时间差可以互相核对。

## 九、纸质原稿

![ICMP 差错报告纸质笔记](images/36-icmpnote1.JPG)

![ICMP 不发送差错/询问报文纸质笔记](images/36-icmpnote2.JPG)

![ping/traceroute 纸质笔记](images/36-icmpnote3.JPG)

## 十、关联

- [33-Linux目录结构](33-Linux目录结构.md)
- [34-Linux命令基础](34-Linux命令基础-ls-cd-pwd.md)
- [35-Linux基础命令实操](35-Linux命令实操-pwd-ls-cd.md)
- [04-Linux网络命令实操](04-Linux网络命令实操.md)
- [22-IPv4数据报首部格式](22-IPv4数据报首部格式.md)
