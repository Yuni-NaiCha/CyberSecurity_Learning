# 网络安全转行学习记录 (Yuni-NaiCha)

> **方向**：安全运营（蓝队）· 安全合规
> **技术栈**：Windows 10 / Ubuntu 22.04（VirtualBox）· TCP/IP 与协议分析 · Wireshark · Git · VS Code · Gpg4win
> **状态**：72 周学习计划进行中 · 持续更新

这是一个从0到1转行网络安全（安全运营/合规方向）的学习仓库。包含环境搭建、网络基础、Linux实操、合规笔记及靶场复现。

(在这里特别感谢DeepSeek老师对我的细心指导和耐心帮助！)

---

## 📚 学习笔记目录

### 🛠️ 一、基础环境与工具搭建
- [00-环境下载与安装清单](01_Notes/00-环境下载与安装清单.md)  
  *（虚拟机 (VirtualBox)、Linux系统 (Ubuntu 22.04) 和代码编辑器 (VS Code) 管理工具Git）*
- [01-虚拟机安装记录](01_Notes/01-虚拟机安装记录Linux.md)  
  *（将ISO安装到虚拟机平台VirtualBox内）*

### 🌐 二、计算机网络基础

> 按 TCP/IP 四层组织，便于按体系复习。**文件编号是学习顺序，不是层**；跨层的笔记按「主内容」归一处，描述里注明关联。

#### 📖 总览（不归层，先看这篇）
- [02-计算机网络概念与体系结构笔记](01_Notes/02-计算机网络概念与体系结构笔记.md)（附纸质笔记）  
  *（计算机网络微课堂：网络的概念，计算机网络性能指标，计算机网络体系结构）*
- [31-分层思维导图](01_Notes/31-分层思维导图.md)（附纸质笔记）  
  *（五层：协议 / PDU / 设备 / 一句话 / 字段；报文→段→包→帧→比特）*

#### 📱 应用层
- [12-DNS域名系统理论笔记](01_Notes/12-DNS域名系统理论笔记.md)（附纸质笔记 + 自测默写照片）  
  *（DNS层次结构、域名分类、常见域名名称、域名服务器分类、域名解析过程分类、使用UDP53端口；**响应码 RCODE（0/2/3/5）与抓包位置**；篇末附闭卷默写 A / AAAA / CNAME 的手写稿与转录）*
- [13-Wireshark双端DNS抓包实操](01_Notes/13-Wireshark双端DNS抓包实操.md)  
  *（Wireshark 抓包与过滤器语法；DNS 报文逐字段解析：Transaction ID 配对、Flags/QR/RCODE 判读、Answer 区 CNAME 别名链与 A 记录、TTL 设计、Authority/Additional(OPT) 区；含「加密 DNS 导致明文抓不到」的完整排查与防守视角分析）*
- [14-应用层WWW与HTTP理论笔记](01_Notes/14-应用层WWW与HTTP理论笔记.md)（附纸质笔记）  
  *（应用层概述、网络应用的两种方式、万维网WWW、超文本传输协议HTTP与报文收发解读、Cookie、Web缓存与代理服务器）*
- [21-HTTP请求结构抄录](01_Notes/21-HTTP请求结构抄录.md)（附实抓截图 ×3）  
  *（实抓 https://www.baidu.com/ 的首个请求：请求行 URL/GET/200、Remote Address 36.152.44.93:443；16 条请求头（Host、User-Agent、Accept、Accept-Encoding、Cookie、Sec-Fetch-* 等）；9 条响应头（Content-Type、Content-Encoding gzip、Server BWS/1.1、Set-Cookie 两条等）；响应体前 10 行；五个发现：Host 区分站点、压缩协商、Cookie 来回、keep-alive、Sec-Fetch 安全头）*
- [23-http 登录表单明文抓包标注](01_Notes/23-http登录表单明文抓包标注.md)（附实抓截图）  
  *（用 `http` 过滤器抓 `POST /login`，展开 `HTML Form URL Encoded` 看到 `username=test`、`password=123456`；含编码规则与 http/https 对比）*
- [24-一次网页访问的抓包分析报告](01_Notes/24-一次网页访问的抓包分析报告.md)（附纸质笔记）  
  *（手写默写与串链表；DNS → TCP → HTTP 一条链 + 三周抓包截图）*
- [25-HTTP 状态码对照表](01_Notes/25-HTTP状态码对照表.md)  
  *（8 个必会码 + 401/403、301/302、304/404 三对易混 + 工作与安全场景）*

#### 🚚 运输层
- [16-TCP三次握手与四次挥手-理论与实操](01_Notes/16-TCP三次握手与四次挥手-理论与实操.md)（附纸质笔记）  
  *（手写状态机图 + 虚拟机里实抓的三张握手截图；TCP 连接管理三阶段；三次握手的状态迁移与 SYN/ACK/seq 细节、第三次 ACK 为什么不多余；四次挥手与 TIME-WAIT 的 2MSL；保活计时器 2 小时 / 75 秒 / 10 次；虚拟机中访问 https 站点实抓的一组握手：相对序号与绝对序号、`0x002/0x012/0x010` 标志位位掩码、握手完成后紧接 TLS 握手）*
- [18-TCP与UDP对照表](01_Notes/18-TCP与UDP对照表.md)（附纸质笔记）  
  *（5.3 对照表手写稿；五项对照：连接 / 可靠 / 有序 / 速度 / 场景，逐行机制 + 大白话；TCP 20 字节首部与 UDP 8 字节首部的字段对比；选型决策图与 10 个应用层协议的传输层选择；Wireshark 里如何区分两者；5 条面试追问（粘包、QUIC、DNS 大响应、UDP 校验和、视频通话））*
- [19-TCP的可靠传输机制](01_Notes/19-TCP的可靠传输机制.md)（附纸质笔记）  
  *（流量控制：滑动窗口、零窗口探测、糊涂窗口综合症；拥塞控制：cwnd / ssthresh / 慢开始指数增长与拥塞避免的加法增大、超时后的乘法减小；快重传与快恢复：3 个连续重复 ACK 触发、cwnd = ssthresh + 3；超时重传时间 RTO：加权平均 RTTs 与偏差 RTTd、Karn 算法（重传不采样 + 指数退避）；手写稿分别贴在对应小节）*
- [20-运输层：端口复用分用与TCP可靠传输实现](01_Notes/20-运输层：端口复用分用与TCP可靠传输实现.md)（附纸质笔记）  
  *（五页手写稿；运输层的端到端与逻辑通信信道；端口号三段划分 0—1023 / 1024—49151 / 49152—65535；复用与分用、四元组；10 个常用协议的熟知端口与 IP 协议字段 6/17；TCP 以字节为单位的滑动窗口、后沿/前沿移动规则、按序交付、累计确认与捎带确认、0.5 秒推迟确认、全双工）*

#### 🗺️ 网络层
- [03-IP与MAC地址与ARP协议](01_Notes/03-IP与MAC地址与ARP协议.md)（附纸质笔记）  
  *（IP地址，MAC地址，ARP地址解析协议理论与手写图解；跨层：MAC 属链路层）*
- [10-IPv4地址理论笔记](01_Notes/10-IPv4地址理论笔记.md)（附纸质笔记）  
  *（IPv4地址概述、分类编址、划分子网、CIDR无分类编址、应用规划FLSM与VLSM）*
- [11-IPv4地址练习题](01_Notes/11-IPv4地址练习题.md)（附纸质笔记）  
  *（CIDR地址块全信息计算、子网划分实战练习、路由聚合推导、块大小法计算）*
- [15-IPv4手算子网练习](01_Notes/15-IPv4手算子网练习.md)（附纸质笔记）  
  *（完全纸笔、不用计算器的十道题：地址分类与默认掩码、/24 等分、/20 与 /11 大网段、同网段判断、可用主机数、路由聚合、VLSM 分配；含错题复盘与三条失分规律的自查）*
- [22-IPv4数据报首部格式](01_Notes/22-IPv4数据报首部格式.md)（附纸质笔记）  
  *（IPv4 首部手写表；含 4000 字节分片计算示例）*
- [36-ICMP 与 ping/traceroute](01_Notes/36-ICMP与ping-traceroute.md)（附纸质笔记 + Wireshark 抓包）  
  *（ICMP 差错/询问报文、ping 的 Echo、traceroute 的 TTL 原理；Windows tracert 与 Linux traceroute 差异；Type 8/0 抓包核对）*
- [42-DHCP、NAT/VPN 与网关路由](01_Notes/42-DHCP、NAT-VPN与网关路由.md)（附纸质笔记）<br>
  *（DHCP：DORA、租约 50%/87.5%/到期、67/68、Rogue DHCP 与 Snooping；NAT：私有地址三段、SNAT/DNAT/PAT、不加密；VPN：加密隧道、身份认证、远程接入/站点到站点；网关、路由表、最长前缀匹配、直连/间接路由；含纸质原稿）*
- [58-IPv6 地址与 NDP](01_Notes/58-IPv6地址与NDP.md)（附纸质笔记 + 终端实操）<br>
  *（128 位/8 组、前导 0 与 `::` 压缩、/64 前缀、`::1`/`fe80::/10`/`2000::/3`/`fc00::/7`/`ff00::/8`；NDP 的 NS/NA、RS/RA、SLAAC、DHCPv6、DAD；`ip -6 addr/route/neigh` 真机看邻居 MAC 与 REACHABLE/STALE）*

#### 🔌 网络接口层（数据链路层 + 物理层）
- [09-集线器与交换机的原理及自学习流程笔记](01_Notes/09-集线器与交换机的原理及自学习流程笔记.md)（附纸质笔记）  
  *（集线器与交换机的原理，以太网交换机自学习和转发帧的流程）*
- [60-VLAN、STP 与交换机分段](01_Notes/60-VLAN-STP与交换机分段.md)（附纸质笔记）<br>
  *（VLAN 广播域隔离、access/trunk、802.1Q 标签、STP 防二层环路；含安全视角与手写原稿）*
- [08-ARP表抓包记录与双端对比](01_Notes/08-ARP表抓包记录与双端对比.md)  
  *（Windows与Linux端ARP表抓包实操、DNS解析故障排错与网络工具安装；跨层：ARP 属网络层协议）*

### 🐧 三、Linux 系统与运维基础

#### 🌐 网络命令与排障

- [04-Linux网络命令实操](01_Notes/04-Linux网络命令实操.md)  
  *（ip a, ping, ping -c 5, traceroute, nslookup, curl -v, cat /etc/resolv.conf, systemctl status NetworkManager）*
- [48-Linux命令-ping-wget-curl](01_Notes/48-Linux命令-ping-wget-curl.md)（附纸质笔记 + 终端实操）<br>
  *（ping -c、wget -b、curl -I/-i/-v/-L/-H/-o、选项合并；curl -v 不是抓包；含 ping/wget/curl -v 实机输出）*
- [49-Linux命令-端口与nmap-netstat](01_Notes/49-Linux命令-端口与nmap-netstat.md)（附纸质笔记 + 终端实操）<br>
  *（物理/虚拟端口；nmap 扫端口；netstat/ss 看本机占用）*

#### 🧱 入门与环境

- [32-Linux基础与虚拟机](01_Notes/32-Linux基础与虚拟机.md)（附纸质笔记）  
  *（操作系统、Linux 内核与发行版、虚拟机、WSL、图形化与命令行、VirtualBox 快照）*
- [33-Linux目录结构](01_Notes/33-Linux目录结构.md)（附纸质笔记）  
  *（第 5 周：目录结构、路径、挂载）*
- [05-虚拟机网络配置](01_Notes/05-虚拟机网络配置.md)  
  *（VirtualBox由NAT改桥接网卡，获取双端IP，解决防火墙拦截问题并互ping成功记录，保护User与IP已做脱敏处理）*

#### ⌨️ 基础命令与终端

- [34-Linux命令基础-ls-cd-pwd](01_Notes/34-Linux命令基础-ls-cd-pwd.md)（附纸质笔记）  
  *（终端、命令格式、ls -a/-l/-h、cd、pwd）*
- [35-Linux命令实操-pwd-ls-cd](01_Notes/35-Linux命令实操-pwd-ls-cd.md)（附终端截图）  
  *（pwd、ls -lah、cd /etc、cd .. 的真实输出与观察记录）*
- [47-Linux命令-终端快捷键-history](01_Notes/47-Linux命令-终端快捷键-history.md)（附纸质笔记）<br>
  *（Ctrl+C/D/Z/L、Ctrl+A/E/←→/W/U/K；history、!前缀、Ctrl+R；历史中的密码风险）*

- [55-Linux命令-环境变量-env-export-source](01_Notes/55-Linux命令-环境变量-env-export-source.md)（附纸质笔记 + 终端实操）<br>
  *（Key-Value、env、PATH、$ 与 ${}、export、~/.bashrc、/etc/profile、source）*

#### 📄 文件与文本

- [37-Linux命令-文件操作-mkdir-touch-cp-mv-rm](01_Notes/37-Linux命令-文件操作-mkdir-touch-cp-mv-rm.md)（附纸质笔记 + 终端练习记录）<br>
  *（mkdir/touch/cat/more、cp -r、mv、rm、路径、特殊字符、su/exit；rm -rf 高危提醒）*
- [38-Linux命令-find-grep-wc-管道](01_Notes/38-Linux命令-find-grep-wc-管道.md)（附纸质笔记 + 终端实操）<br>
  *（which、find -name/-size、grep、wc、管道符、> 与 >>）*
- [39-Linux命令-echo-tail-重定向](01_Notes/39-Linux命令-echo-tail-重定向.md)（附纸质笔记 + 终端实操）<br>
  *（echo、反引号、> 覆盖/>> 追加、tail -f/-num）*
- [40-Linux命令-vim](01_Notes/40-Linux命令-vim.md)（附纸质笔记 + 终端实操）<br>
  *（vi/vim、三种模式、i/Esc/:wq、dd/yy/p/u、搜索）*

- [56-Linux命令-文件上传下载-scp-sftp-rz-sz](01_Notes/56-Linux命令-文件上传下载-scp-sftp-rz-sz.md)（附纸质笔记 + 终端实操）<br>
  *（本地↔远程、SSH/SFTP 22、scp -r、sftp put/get、rz/sz、ZMODEM 限制）*

- [57-Linux命令-压缩与解压-tar-zip](01_Notes/57-Linux命令-压缩与解压-tar-zip.md)（附纸质笔记 + 终端实操）<br>
  *（tar -cvf/-zcvf/-xvf/-xzvf/-C；zip -r、unzip -d；-f 必须最后）*

#### 👤 用户与权限

- [41-Linux命令-chmod-用户权限](01_Notes/41-Linux命令-chmod-用户权限.md)（附纸质笔记 + 终端实操）<br>
  *（root/su/sudo、用户与组、getent、ls -l、4/2/1、chmod、751；身份排查四件套 whoami/id/getent/sudo -l、sudo/wheel/adm）*
- [44-Linux命令-chown-chgrp](01_Notes/44-Linux命令-chown-chgrp.md)（附纸质笔记 + 终端实操）<br>
  *（chown 语法与 -R/-v/-c/--reference/-h；chgrp 只改属组；ls -l 第三列属主、第四列属组；含纸质原稿与前后对比截图）*
- [45-Linux危险操作沙盒实操](01_Notes/45-Linux危险操作沙盒实操.md)（附实机截图）<br>
  *（chmod 000/644、chmod -R 000 锁目录与恢复、rm -rf、find -print 后 -delete、mv 覆盖；只在 ~/practice 沙盒）*

#### ⚙️ 服务与系统监控

- [46-Linux命令-apt-yum-systemctl](01_Notes/46-Linux命令-apt-yum-systemctl.md)（附纸质笔记 + 终端实操）<br>
  *（yum/apt 安装、卸载、搜索、依赖；systemctl start/stop/status/enable/disable；常用服务名；含 apt update 实机输出）*
- [50-Linux命令-进程管理-ps-kill](01_Notes/50-Linux命令-进程管理-ps-kill.md)（附纸质笔记 + 终端实操）<br>
  *（进程/PID；ps -ef 字段；kill TERM/-9）*
- [51-Linux命令-主机状态监控-top-df-iostat-sar](01_Notes/51-Linux命令-主机状态监控-top-df-iostat-sar.md)（附纸质笔记 + 终端实操）<br>
  *（top 列与交互键；df -h；iostat -x 的 %util/await；sar -n DEV 的 rx/tx；journalctl 看日志）*
- [52-Linux服务-nginx基础](01_Notes/52-Linux服务-nginx基础.md)（附纸质笔记 + 终端实操）<br>
  *（Web 服务器/反向代理；apt 安装；systemctl 启停/reload；/etc/nginx 配置；nginx -t；curl -I 验证）*

### 🗄️ 四、数据库与 SQL
- [62-MySQL基础-数据库与SQL](01_Notes/62-MySQL基础-数据库与SQL.md)（附纸质笔记）  <br>
  *（DB/DBMS/SQL、表行列字段、MySQL 服务启停、登录退出、建库建表、查看表结构；含成功实操截图与手写原稿）*

### 🛡️ 五、安全合规与法规
- [06-网络安全法规与合规笔记](01_Notes/06-网络安全法规与合规笔记.md)（附纸质笔记）  
  *（总论，核心制度，监测预警与应急处置，⚠️ 从业者红线）*

### 🔐 六、密码学与密码存储
- [27-哈希与密码存储](01_Notes/27-哈希与密码存储.md)（附纸质笔记）  
  *（哈希五个性质：固定长度、确定性、单向、雪崩、抗碰撞；MD5 128 / SHA-1 160 / SHA-256 256 / SHA-512 512 位；哈希与加密的区别；加盐防彩虹表、bcrypt/PBKDF2/Argon2 防暴力；密码学碰撞与哈希表冲突的区别；用途：完整性校验、密码存储、数字签名、MAC）*
- [28-TLS 握手与证书链](01_Notes/28-TLS握手与证书链.md)（附纸质笔记）  
  *（TLS 1.2 七步中英对照、证书链、三个随机数与会话密钥、TLS 1.3 差异）*
- [29-GPG 签名实操](01_Notes/29-GPG签名实操.md)（附终端实操截图）  
  *（Good/BAD 实测：私钥签名、公钥验签，改一个字符验签失败；EdDSA 与 RSA 对比）*

### 🤖 七、AI 安全
- [59-AI安全：LLM 应用十大风险](01_Notes/59-AI安全-LLM应用十大风险.md)（附纸质笔记）<br>
  *（OWASP 2025 LLM Top 10 入门：提示注入、敏感信息泄露、供应链、投毒、输出处理、代理权限、系统提示泄露、向量弱点、错误信息、无界消耗；含十条联动与纵深防御）*

### 📝 八、定期复盘与总结
- [07-第一周复盘与总结](01_Notes/07-第一周复盘与总结.md)  
  *（第 1 周：学习流程回顾、踩坑注意事项、隐私保护准则、下周目标）*
- [17-第二周复盘与总结](01_Notes/17-第二周复盘与总结.md)  
  *（第 2 周：IPv4 分类与子网手算 10 题、DNS 理论与双端抓包、HTTP 报文与缓存；含 ARP 双端与交换机回顾、三个失分卡点）*
- [26-第三周复盘与总结](01_Notes/26-第三周复盘与总结.md)  
  *（第 3 周复盘：TCP 三次握手与可靠传输、HTTP 请求与响应、抓包链 DNS→TCP→HTTP、状态码）*
- [30-第 1 月验收表](01_Notes/30-第1月验收表.md)  
  *（五项全勾：报告齐 / 笔记齐 / 讲清分层 / 画全链路 / 虚机互 ping）*
- [54-第四周复盘与总结](01_Notes/54-第四周复盘与总结.md)  
  *（哈希与密码存储、TLS 握手与证书链、GPG 签名、第 1 月验收；含 RSA/ECDHE 区分与桥接排错顺序）*
- [43-第五周复盘与总结](01_Notes/43-第五周复盘与总结.md)  <br>
  *（Linux 目录与路径、文件操作、find/grep/管道、echo/tail、vim、用户与权限、身份排查四件套；含命令链与已纠正的理解）*
- [61-第 6 周复盘与总结](01_Notes/61-第6周复盘与总结.md)  <br>
  *（服务排查链、环境变量/传输/压缩、IPv6 与 NDP、LLM 应用十大风险、VLAN/STP 与交换机分段；含卡点纠正与下周调整）*

---

## 📁 仓库结构

| 路径 | 内容 |
|---|---|
| `01_Notes/` | 学习笔记（`编号-主题.md`），按主题归在上方各分类下 |
| `01_Notes/images/` | 笔记配图（`编号-描述.png`）；发布前已对内网 IP、MAC 地址与设备标识做脱敏 |
| `README.md` | 本文件，笔记与项目索引 |
| `LICENSE` | 开源协议 |

---

*持续更新中，目标：拿下安全运营/合规 Offer！*

---

本项目采用 [MIT 协议](LICENSE) 开源。
（请勿冒充本人经历用于求职面试；引用与转载遵循 MIT 条款。）