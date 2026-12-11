# 51-Linux命令-主机状态监控-top-df-iostat-sar

> 命令笔记：top 看 CPU/内存/进程，df 看磁盘空间，iostat 看磁盘忙不忙，sar 看网卡流量。

## 一、top：实时看 CPU/内存/进程

**语法：**

```bash
top
```

- 默认约 3 秒刷新一次。
- `q` 或 `Ctrl+C` 退出。

**顶部信息：**

```
第 1 行：当前时间、up 启动时长、用户数、load 1/5/15 分钟
第 2 行：Tasks 进程数、running、sleeping、stopped、zombie
第 3 行：%Cpu(s) us/sy/ni/id/wa/hi/si/st
第 4/5 行：KiB Mem / KiB Swap
```

**进程列：**

| 列 | 含义 |
|---|---|
| PID | 进程号 |
| USER | 用户 |
| PR | 优先级，数值越小优先级越高 |
| NI | nice 值，负值高优先，正值低优先 |
| VIRT | 虚拟内存 |
| RES | 实际物理内存 |
| SHR | 共享内存 |
| S | 进程状态：S 睡眠、R 运行、Z 僵尸、N 低优先、I 空闲 |
| %CPU | CPU 占用率 |
| %MEM | 内存占用率 |
| TIME+ | 累计 CPU 时间 |
| COMMAND | 命令 |

**常用交互键：**

```
q  退出
1  看每个 CPU 核
M  按内存排序
P  按 CPU 排序
c  显示完整命令
h  帮助
```

**注意：**

- `k` 是杀进程、`r` 是 renice；不熟练别乱按。
- 不用背整张表，先看 `%CPU`、`%MEM`、`COMMAND`。

## 二、df：硬盘使用情况

**语法：**

```bash
df -h
```

- `-h`：以人类可读单位显示（GB/MB）。
- 不加参数看所有挂载点；可加路径看单个。

**看什么：**

```
Filesystem  文件系统
Size        总大小
Used        已用
Avail       可用
Use%        使用率
Mounted on  挂载点
```

**注意：** `df` 看的是文件系统空间，不是某个目录占多少；目录占用用 `du`。

## 三、iostat：CPU/磁盘统计

**安装：**

```bash
sudo apt install -y sysstat
```

**语法：**

```bash
iostat -x 1
iostat -x 1 5
```

- `-x`：显示扩展统计。
- 第 1 个数字：刷新间隔（秒）。
- 第 2 个数字：刷新次数；不写就一直刷，`Ctrl+C` 停。

**重点指标：**

| 指标 | 含义 |
|---|---|
| `%util` | 磁盘利用率，越接近 100% 越忙 |
| `await` | 平均等待时间，越高越慢 |
| `r/s` | 每秒读次数 |
| `w/s` | 每秒写次数 |

**大白话：** `%util` 看排队有多满，`await` 看等得久不久。

## 四、sar -n DEV：网卡流量

**安装：**

```bash
sudo apt install -y sysstat
```

**语法：**

```bash
sar -n DEV 1 5
```

- `-n DEV`：看网络接口统计，固定写法。
- 第 1 个数字：刷新间隔（秒）。
- 第 2 个数字：次数。

**常用列：**

| 列 | 含义 |
|---|---|
| `IFACE` | 网卡名 |
| `rxpck/s` | 每秒收包数 |
| `txpck/s` | 每秒发包数 |
| `rxkB/s` | 每秒收 KB |
| `txkB/s` | 每秒发 KB |
| `%ifutil` | 网卡利用率 |

**记法：**

```
rx = 接收，tx = 发送
pck = 包，kB = 字节
```

**注意：**

- `rxcmp/s`、`txcmp/s`、`rxmcst/s` 知道有就行，不用背。
- `sar` 还能看 CPU、内存、历史数据；这里只记网络接口。

## 五、journalctl：看系统日志

**语法：**

```bash
journalctl -n 20
journalctl -u 服务名 -n 50
```

- `-n`：最近多少行。
- `-u`：指定服务，如 `-u nginx`。
- 不加 `-u` 看全部系统日志。

**例：**

```bash
journalctl -n 20
journalctl -u nginx -n 50
```

**注意：**

- 日志默认从旧到新，最新在最后。
- 看服务问题时，`systemctl status 服务名` 和 `journalctl -u 服务名` 一起用。

## 六、终端实操（2026-12-11）

**df：**

```bash
df -h
```

- 根分区 `/dev/sda3`：31%。
- `/dev/sr0` 100% 是 VirtualBox Guest Additions 光盘，只读，正常。

**iostat：**

```bash
iostat -x
```

- `sda` 的 `%util` 约 2.96%，磁盘基本不忙。
- `await` 约 0.81，等待不高。

**sar：**

```bash
sar -n DEV 1 3
```

- 虚拟机基本空闲，`rxkB/s` / `txkB/s` 多数为 0。
- `enp0s3` 偶尔有一个包，正常。

![df -h 终端输出](images/51-df.png)

![iostat -x 终端输出](images/51-iostat.png)

![sar -n DEV 终端输出](images/51-sar.png)

## 七、纸质原稿

![top 主机状态监控纸质笔记](images/51-top-monitor.JPG)

![df、iostat、sar 纸质笔记](images/51-df-iostat-sar.JPG)

## 八、关联

- [50-Linux命令-进程管理-ps-kill](50-Linux命令-进程管理-ps-kill.md)
- [49-Linux命令-端口与nmap-netstat](49-Linux命令-端口与nmap-netstat.md)
