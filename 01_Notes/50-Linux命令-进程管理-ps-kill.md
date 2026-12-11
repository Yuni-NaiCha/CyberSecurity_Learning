# 50-Linux命令-进程管理-ps-kill

> 命令笔记：程序跑起来就是进程；ps 看快照，kill 结束进程；实时监控放在 51 号。

## 一、进程是什么

- 程序运行在操作系统中，由操作系统管理。
- 每个运行中的程序，会被系统登记为一个“进程”。
- 每个进程有一个唯一的进程号：PID。

**大白话：** 程序是菜谱，进程是正在灶上做的那锅菜；PID 是这锅菜的编号。

## 二、ps：查看进程快照

**语法：**

```bash
ps -ef
```

- `-e`：显示全部进程。
- `-f`：完全格式显示完整信息。
- 常用固定写法：`ps -ef`。

**字段：**

| 字段 | 含义 |
|---|---|
| UID | 用户 ID |
| PID | 进程 ID |
| PPID | 父进程 ID |
| C | CPU 占用 |
| STIME | 启动时间 |
| TTY | 终端号 |
| TIME | 占用 CPU 时间 |
| CMD | 进程名/启动路径/启动命令 |

**过滤：**

```bash
ps -ef | grep ssh
```

**注意：** `ps` 是快照，不是实时刷新；看实时用 `top`（见 51 号）。

## 三、kill：结束进程

**语法：**

```bash
kill [-9] 进程ID
```

- 不加 `-9`：默认发送 TERM，进程可以先清理再退出。
- `-9`：强制关闭，进程来不及收尾；只在必要时用。

**注意：**

- 先确认 PID，不要凭感觉杀。
- 不要随便杀 `systemd`、网络、SSH、日志服务。
- 杀了 PID 以后，父进程可能重新拉起它。

## 四、终端实操（2026-12-11）

**ps 快照：**

```bash
ps -ef | head
```

**看到的是开机进程/内核线程：**

```
root 1 0 /sbin/init
root 2 0 [kthreadd]
```

**top 实时：**

```bash
top
```

**本次结果：**

```
load average: 0.16, 0.28, 0.17
%Cpu(s): 99.1 id
Tasks: 252 total, 1 running
```

- `id` 高 = CPU 空闲。
- `1 running` = 当前只有 top 自己在跑。
- `q` 退出。

![ps -ef 终端输出](images/50-ps-ef.png)

![top 终端输出](images/50-top.png)

## 五、纸质原稿

![进程、ps、kill 纸质笔记](images/50-process-ps-kill.JPG)

## 六、关联

- [49-Linux命令-端口与nmap-netstat](49-Linux命令-端口与nmap-netstat.md)
- [51-Linux命令-主机状态监控-top-df-iostat-sar](51-Linux命令-主机状态监控-top-df-iostat-sar.md)
