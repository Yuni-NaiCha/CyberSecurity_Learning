# 49-Linux命令-端口与nmap-netstat

> 命令笔记：端口是“程序的门牌号”；nmap 从外面看门开没开，netstat 从本机看谁占着门。

## 一、端口是什么

- 物理端口：可见的接口，如 USB、RJ45 网口、HDMI。
- 虚拟端口：计算机内部的端口，不可见，供操作系统与外部程序交互。
- IP 只能定位到一台计算机；端口才能定位到具体程序。
- 程序之间通信，用“IP + 端口”确定对方。

**大白话：** IP 是小区地址，端口是门牌号；只写地址，快递不知道送哪户。

## 二、nmap：从外面看端口开没开

**安装：**

```bash
sudo apt update
sudo apt install -y nmap
```

**语法：**

```bash
nmap [选项] 目标IP
```

**常用：**

```bash
nmap 127.0.0.1
nmap -p 22,80,443 192.0.2.10
nmap -sT 127.0.0.1
```

- `-p`：指定端口。
- `-sT`：TCP 连接扫描。
- 目标可以是单 IP、网段或主机名。

**注意：**

- nmap 是“扫描”，不是“查看本机端口占用”。
- 只扫自己的机器、自己的虚拟机，或明确授权的靶场。
- 不要扫公司、学校、别人的网络。

## 三、netstat：看本机谁占着端口

**安装：**

```bash
sudo apt install -y net-tools
```

**语法：**

```bash
netstat -anp | grep 端口号
```

**过滤：**

```bash
netstat -anp | grep ':22 '
```

- 末尾的空格是为了匹配“端口 22”，不是 PID 里带 22。
- 只写 `grep 22` 会把 PID 220/221 之类的行也匹配出来。

**常用：**

```bash
netstat -tulnp
```

- `-a`：全部连接。
- `-n`：数字显示，不解析域名。
- `-p`：显示进程号/程序名（通常要 sudo）。
- `-t`：TCP；`-u`：UDP；`-l`：监听；`-n`：数字。

**大白话：** nmap 是站在门外数门牌；netstat 是进屋看谁坐在门后。

## 四、ss：看监听端口（netstat 的现代替代）

**语法：**

```bash
ss -lntp
```

- `-l`：只看监听。
- `-n`：数字显示，不解析域名。
- `-t`：TCP。
- `-p`：显示进程。

**例：**

```bash
ss -lntp
ss -lntp | grep ':22 '
```

**注意：**

- `ss` 通常比 `netstat` 快，现代 Linux 优先用 `ss`。
- 这台 Ubuntu 上能看到 `127.0.0.1:631`（CUPS 打印）和 `127.0.0.53%lo:53`（systemd-resolved），没有 `22` 是因为没装 ssh 服务端。

## 五、终端实操（2026-12-11）

**nmap 扫描本机：**

```bash
nmap 127.0.0.1
```

**结果：**

```
631/tcp open  ipp
999 closed
```

- 631 是 CUPS 打印服务。
- 没有 22，因为没装 ssh 服务端。

**ss 看监听：**

```bash
ss -lntp
```

```
127.0.0.1:631
127.0.0.53%lo:53
[::1]:631
```

**经验：**

```
grep ':22 ' 的末尾空格很重要
只写 grep 22 会匹配到 PID 里带 22 的行
```

![netstat 终端输出](images/49-netstat-terminal.png)

![nmap 与 ss 终端输出](images/49-nmap-ss-terminal.png)

## 六、纸质原稿

![端口、nmap 与 netstat 纸质笔记](images/49-port-nmap-netstat.JPG)

## 七、关联

- [48-Linux命令-ping-wget-curl](48-Linux命令-ping-wget-curl.md)
- [50-Linux命令-进程管理-ps-kill-top](50-Linux命令-进程管理-ps-kill-top.md)
