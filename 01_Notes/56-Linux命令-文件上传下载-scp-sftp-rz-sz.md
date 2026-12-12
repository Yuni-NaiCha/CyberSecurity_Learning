# 56-Linux命令-文件上传下载-scp-sftp-rz-sz

> 命令笔记：上传是“本地 → 远程”，下载是“远程 → 本地”；文件传输走 SSH，不是明文 FTP。

## 一、核心概念

```
上传：本地 → 远程
下载：远程 → 本地
常用协议：SSH / SFTP
默认端口：22
```

**SFTP 是 SSH 上的文件传输，内容加密；不是明文 FTP。**

## 二、scp

**上传：**

```bash
scp 本地文件 用户名@主机:/目标路径
```

**下载：**

```bash
scp 用户名@主机:/远程文件 ./本地路径
```

**传目录加 `-r`：**

```bash
scp -r 本地目录 用户名@主机:/目标路径
```

**例：**

```bash
scp test.txt user@192.168.0.1:/home/user/
scp user@192.168.0.1:/home/user/test.txt ./
```

**注意：**

```
scp 的冒号两边不要加空格
远端路径写绝对路径更稳
```

## 三、sftp（交互式）

```bash
sftp 用户名@主机
```

**进去后：**

```
ls      看远程目录
pwd     看远程路径
put     上传
get     下载
exit    退出
```

**put / get 可直接加文件名：**

```bash
put 本地文件
put 本地文件 /远程路径/新名字
get 远程文件
get 远程文件 ./本地名字
```

**传目录加 `-r`：**

```bash
put -r 本地目录
get -r 远程目录
```

**本地/远程目录切换：**

```
cd    切远程目录
lcd   切本地目录
lpwd  看本地当前目录
```

## 四、rz / sz（了解）

```bash
sudo apt install -y lrzsz
rz          # 上传
sz 文件名    # 下载
```

- 使用 ZMODEM 协议。
- 需要终端支持；FinalShell 支持，不是所有终端都支持。
- 有些公司环境会禁用 rz/sz。

## 五、必背

```
SSH 默认 22
上传：scp 本地 用户@主机:/路径
下载：scp 用户@主机:/路径 ./
目录加 -r
sftp 里 put 上传、get 下载
```

## 六、安全注意

```
只对自己的虚拟机/授权主机传
不要把密码写进脚本
不要把 22 端口随便暴露公网
传完检查权限，不要放 /tmp
```

## 七、终端实操（2026-12-12）

**先在本机装 SSH 服务：**

```bash
sudo apt install -y openssh-server
systemctl status ssh --no-pager
```

**scp 上传（本机 127.0.0.1 模拟远程）：**

```bash
mkdir -p ~/practice
echo "fish-test" > ~/practice/scp-test.txt
scp ~/practice/scp-test.txt user@127.0.0.1:/tmp/
ls -l /tmp/scp-test.txt
cat /tmp/scp-test.txt
```

**结果：**

```
/tmp/scp-test.txt 存在，内容 fish-test
```

**sftp put/get：**

```bash
sftp user@127.0.0.1
pwd
lpwd
put scp-test.txt
ls
get scp-test.txt /tmp/sftp-get.txt
exit
ls -l /tmp/sftp-get.txt
cat /tmp/sftp-get.txt
```

**实际操作中的一个坑：**

```
put ~/practice/scp-test.txt
→ stat ~/practice/scp-test.txt: No such file or directory
```

**原因：sftp 里 `~` 不一定展开；`lpwd` 已在 `/home/user/practice`，直接 `put scp-test.txt` 就成功。**

**结果：**

```
上传 100% 10 bytes
下载 100% 10 bytes
/tmp/sftp-get.txt 内容 fish-test
```

![scp 上传实操](images/56-scp-practice.png)

![sftp put/get 实操](images/56-sftp-practice.png)

![sftp 下载后验证](images/56-sftp-get.png)

## 八、纸质原稿

![Linux 文件上传下载纸质笔记](images/56-upload-download.JPG)

## 九、关联

- [55-Linux命令-环境变量-env-export-source](55-Linux命令-环境变量-env-export-source.md)
- [57-Linux命令-压缩与解压-tar-zip](57-Linux命令-压缩与解压-tar-zip.md)
- [49-Linux命令-端口与nmap-netstat](49-Linux命令-端口与nmap-netstat.md)
