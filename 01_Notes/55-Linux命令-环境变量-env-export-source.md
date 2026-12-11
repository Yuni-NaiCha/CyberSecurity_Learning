# 55-Linux命令-环境变量-env-export-source

> 命令笔记：环境变量是“系统/程序运行时读的键值对”；PATH 决定命令去哪找。

## 一、环境变量是什么

- Key-Value 结构：名称 = 值。
- 系统/程序运行时，从环境变量里读取关键信息。
- `env`：查看当前系统的环境变量。

```bash
env
```

**大白话：** 环境变量是系统的“公共便签”，程序启动时先看便签上写了什么。

## 二、PATH：命令去哪找

- `PATH` 记录系统执行命令时搜索的路径。
- 执行任何命令，都会按顺序从 `PATH` 的路径里找可执行程序。
- 找到第一个就执行；前面的路径优先。

```bash
echo $PATH
```

**注意：**

```
不要把 . 或不可信目录放在 PATH 最前面
否则可能执行到假命令/恶意程序
```

## 三、取变量的值

```bash
$变量名
${变量名}
```

**例：**

```bash
echo $PATH
echo ${PATH}ABC
```

- 变量和其他内容混在一起时，用 `${}` 明确变量边界。
- `${PATH}ABC` 表示“PATH 的值 + ABC”，不是变量名 `PATHABC`。

## 四、临时设置

```bash
export 变量名=变量值
```

**例：**

```bash
export MYNAME=itheima
echo $MYNAME
```

**注意：**

```
等号两边不要有空格
export 只在当前 shell/会话有效，关掉就没了
```

## 五、永久生效

**当前用户：**

```bash
vim ~/.bashrc
export MYNAME=itheima
source ~/.bashrc
```

**所有用户：**

```bash
sudo vim /etc/profile
export MYNAME=itheima
source /etc/profile
```

**或者重新登录。**

**注意：**

```
改 /etc/profile 影响所有用户，先备份
source 是让当前 shell 立刻重读配置
```

## 六、修改 PATH

```bash
export PATH=$PATH:/home/itheima/myenv
```

- `$PATH` 保留原有路径。
- `:` 是分隔符。
- 新目录追加在末尾，优先级最低。

**改永久：**

```bash
vim ~/.bashrc
export PATH=$PATH:/home/itheima/myenv
source ~/.bashrc
```

## 七、安全注意

```
不要把密码/token 写进环境变量再提交仓库
不要盲目把当前目录加进 PATH
改 PATH 前先 echo $PATH 备份
```

## 八、终端实操（2026-12-12）

```bash
echo $PATH
export FISH_TEST=hello
echo $FISH_TEST
env | grep FISH_TEST
echo ${FISH_TEST}ABC
```

**实际输出：**

```
PATH：/usr/local/sbin:...:/snap/bin
FISH_TEST=hello
helloABC
```

- `export` 只在当前 shell 生效。
- `$FISH_TEST` 取值；`${FISH_TEST}ABC` 用 `{}` 划清变量边界。

![环境变量终端实操](images/55-env-practice.png)

## 九、纸质原稿

![环境变量纸质笔记](images/55-env.JPG)

![修改 PATH 纸质笔记](images/55-path.JPG)

## 十、关联

- [47-Linux命令-终端快捷键-history](47-Linux命令-终端快捷键-history.md)
- [56-Linux命令-文件上传下载-scp-sftp-rz-sz](56-Linux命令-文件上传下载-scp-sftp-rz-sz.md)
