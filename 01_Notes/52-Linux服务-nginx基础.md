# 52-Linux服务-nginx基础

> 服务笔记：nginx 是网站服务；先会装、启停、查配置、验证，再谈反向代理。

## 一、nginx 是什么

- Web 服务器：把网页/文件发给浏览器。
- 反向代理：把请求转给后面的应用。
- 默认端口：80 HTTP、443 HTTPS。

**大白话：** nginx 是站门口的前台，先接客，再决定把客人带到哪间房。

## 二、Ubuntu 安装

```bash
sudo apt update
sudo apt install -y nginx
```

- 装完自动启动。
- 默认监听 80 端口。

## 三、状态与启停

```bash
systemctl status nginx
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl enable nginx
```

| 命令 | 作用 |
|---|---|
| `status` | 看状态 |
| `start/stop` | 启动/停止 |
| `restart` | 重启，连接会断 |
| `reload` | 重读配置，不断连接 |
| `enable` | 开机自启 |

**注意：** 服务名是 `nginx`，完整 unit 是 `nginx.service`；不是 `nginxd`。

## 四、配置位置

```
主配置：/etc/nginx/nginx.conf
站点配置：/etc/nginx/sites-available/
启用链接：/etc/nginx/sites-enabled/
默认站点：/etc/nginx/sites-available/default
日志：/var/log/nginx/access.log、error.log
```

## 五、改完配置先检查

```bash
sudo nginx -t
sudo systemctl reload nginx
```

- 出现 `syntax is ok` / `test is successful` 才能 reload。
- 配置错时不要 restart，先修 `nginx -t` 报的行。

## 六、验证

```bash
curl -I http://127.0.0.1
```

**看到：**

```
HTTP/1.1 200 OK
Server: nginx
```

**说明本机访问成功。**

## 七、安全注意

```
只在自己的 Ubuntu 虚拟机里练
不要把 80/443 随便开到公网
改配置前先备份原文件
不要在不懂的服务器上 restart
```

## 八、实操记录（2026-12-11）

**环境：Ubuntu 22.04 虚拟机，nginx 1.18.0。**

**安装：**

```bash
sudo apt update
sudo apt install -y nginx
```

**结果：**

```
Loaded: enabled
Active: active (running)
Main PID: 3475 (nginx)
Tasks: 5
```

**主进程 + 4 个 worker，正常。**

**配置检查：**

```bash
sudo nginx -t
```

```
syntax is ok
test is successful
```

**访问验证：**

```bash
curl -I http://127.0.0.1
```

```
HTTP/1.1 200 OK
Server: nginx/1.18.0 (Ubuntu)
Content-Type: text/html
```

**浏览器访问 `http://127.0.0.1`，显示 “Welcome to nginx!”，说明安装、启动、访问都成功。**

![curl 验证 200 OK](images/52-nginx-curl.png)

![浏览器 Welcome to nginx](images/52-nginx-browser.png)

**结论：**

```
安装成功
开机自启已开启
配置语法正确
本机 80 端口访问成功
```

## 九、纸质原稿

![nginx 服务纸质笔记](images/52-nginx.JPG)

## 十、关联

- [46-Linux命令-apt-yum-systemctl](46-Linux命令-apt-yum-systemctl.md)
- [48-Linux命令-ping-wget-curl](48-Linux命令-ping-wget-curl.md)
