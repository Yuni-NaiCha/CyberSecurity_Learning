# 48-Linux网络请求与下载

> 命令笔记：ping 查连通，wget 下载，curl 发请求。curl -v 不是抓包。

## 一、ping：检查连通性

**语法：**

```bash
ping [-c 次数] IP或主机名
```

- `-c`：指定发送次数；不加会一直 ping。
- 参数：目标 IP 或域名。
- 只能说明“ICMP 通/不通”，不能说明端口是否开放。

**例：**

```bash
ping -c 4 example.com
```

## 二、wget：下载文件

**语法：**

```bash
wget [-b] URL
```

- 参数：下载链接。
- `-b`：后台下载，日志写入当前目录 `wget-log`。
- 监控后台下载：

```bash
tail -f wget-log
```

**例：**

```bash
wget -O page.html https://example.com/
wget -b https://example.com/file.zip
```

## 三、curl：发 HTTP 请求

**语法：**

```bash
curl [选项] URL
```

### 最常用的 6 个

| 选项 | 作用 |
|---|---|
| `-I` | 只看响应头 |
| `-i` | 响应头 + 正文 |
| `-v` | 详细过程：DNS、TCP、TLS、请求头 |
| `-L` | 跟随 301/302 重定向 |
| `-H` | 自定义请求头 |
| `-o` | 保存响应到指定文件 |

**例：**

```bash
curl -I https://example.com
curl -i https://example.com
curl -v https://example.com
curl -L https://example.com
curl -H "Host: example.com" http://192.0.2.10/
curl -o page.html https://example.com
```

### 不冲突的短选项可以合并

```bash
curl -LvO https://example.com/file.zip
```

- `-L` 跟随跳转
- `-v` 详细
- `-O` 用远程文件名保存

### 注意

- `-I` 和 `-d` 冲突：一个 HEAD，一个 POST 数据。
- `-o` 和 `-O` 是两种保存方式。
- `-k` 跳过证书校验，只在靶场用。
- `-v` 不是抓包；抓包要用 Wireshark/tcpdump。
- 密码不要直接写进命令行，会进历史/进程列表。

## 四、实机验证

**wget 版本：**

```text
GNU Wget 1.21.2 在 linux-gnu 上编译
```

![wget 版本与配置](images/48-wget-version.png)

**ping / wget / curl -I：**

```text
ping -c 3 127.0.0.1     3 packets transmitted, 3 received, 0% packet loss
wget -O test.html ...   200 OK，test.html 已保存
curl -I ...             HTTP/2 200，server: cloudflare
```

![ping、wget 与 curl -I 输出](images/48-ping-wget-curl.png)

**curl -v 关键结果：**

```text
TLSv1.3 (OUT), TLS handshake, Client hello
TLSv1.3 (IN), TLS handshake, Server hello
SSL certificate verify ok.
ALPN, server accepted to use h2
Connection state changed (HTTP/2 confirmed)
```

![curl -v 的 TLS 握手与证书校验](images/48-curl-v.png)

**记住：`curl -v` 显示的是 curl 自己的请求过程，不是 Wireshark 抓包。**

## 五、纸质原稿

![ping、wget 与 curl 纸质笔记](images/48-network.JPG)

## 六、关联

- [04-Linux网络命令实操](04-Linux网络命令实操.md)
- [13-Wireshark双端DNS抓包实操](13-Wireshark双端DNS抓包实操.md)
- [47-Linux终端快捷键与history](47-Linux终端快捷键与history.md)
