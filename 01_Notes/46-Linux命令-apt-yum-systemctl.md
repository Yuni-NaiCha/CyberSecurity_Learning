# 46-Linux软件安装与systemctl

> 命令笔记：软件包管理与服务管理是 Linux 运维/安全的基本盘；先记语法，再在 Ubuntu 里验证。

## 一、yum：RHEL/CentOS 系包管理器

**语法：**

```bash
yum [-y] install|remove|search 软件名
```

- `install`：安装。
- `remove`：卸载。
- `search`：搜索。
- `-y`：自动确认，不再逐次询问。
- 需要 root 权限，通常用 `sudo`。
- 需要联网；自动处理依赖。
- 软件包格式：`.rpm`。
- 新一些的 CentOS/RHEL 使用 `dnf`，用法基本一致。

**大白话：** yum 是红帽系的“应用商店 + 自动装依赖”。

## 二、apt：Debian/Ubuntu 系包管理器

**语法：**

```bash
apt [-y] install|remove|search 软件名
```

- 用法和 yum 对应。
- 需要 root 权限，通常用 `sudo`。
- 软件包格式：`.deb`。
- 常用补充：

```bash
sudo apt update          # 更新软件源索引
sudo apt upgrade         # 升级已安装软件
apt list --installed     # 查看已安装
```

**大白话：** apt 是 Ubuntu 的“应用商店”；`apt update` 是刷新货架，不是升级软件。

## 三、systemctl：管理系统服务

**语法：**

```bash
systemctl start|stop|restart|status|enable|disable 服务名
```

- `start`：启动。
- `stop`：停止。
- `restart`：重启。
- `status`：看状态、最近日志。
- `enable`：开机自启。
- `disable`：取消开机自启。
- `is-enabled`：看是否开机自启。

**常用：**

```bash
systemctl status ssh
systemctl is-enabled ssh
journalctl -u ssh -n 50
```

**大白话：** systemctl 是“服务开关 + 状态灯”；`enable` 不是现在启动，是“下次开机也自动启动”。

## 四、需要认得的服务

| 服务 | 作用 |
|---|---|
| `ssh` / `sshd` | 远程登录 |
| `NetworkManager` | 网络管理 |
| `nginx` / `apache2` / `httpd` | Web 服务 |
| `mysql` / `mariadb` | 数据库 |
| `cron` / `crond` | 定时任务 |
| `ufw` / `firewalld` | 防火墙 |
| `auditd` | 安全审计 |
| `fail2ban` | 防暴力破解 |
| `rsyslog` / `systemd-journald` | 日志 |
| `docker` | 容器 |

**注意：**

- Ubuntu 与 RHEL 的服务名不完全一样。
- 不是所有软件安装后都自动注册为 systemd 服务。
- 不要随便 `stop`/`disable` 网络、SSH、日志服务。

## 五、实机验证

**`sudo apt update` 实际输出：**

```text
命中:1 http://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy InRelease
...
已下载 33.5 MB，耗时 1 分 54 秒（293 kB/s）
```

**看到提示符回到 `$`，并且没有 `E:` 错误，才算完成。**

![apt update 实机输出](images/46-apt-update.png)

## 六、纸质原稿

![yum 与 apt 纸质笔记](images/46-package.JPG)

![systemctl 与服务清单纸质笔记](images/46-systemctl.JPG)

## 七、关联

- [41-Linux用户权限与chmod](41-Linux命令-chmod-用户权限.md)
- [44-Linux命令-chown与chgrp](44-Linux命令-chown-chgrp.md)
- [45-Linux危险操作沙盒实操](45-Linux危险操作沙盒实操.md)
