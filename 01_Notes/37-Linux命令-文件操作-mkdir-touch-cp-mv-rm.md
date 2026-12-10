# 37-Linux命令进阶与路径

> 第二章 07—09 后的命令练习。以纸质笔记为主，查漏补缺；重点、难点加一句大白话。

## 一、mkdir：建目录

**语法：**

```bash
mkdir [-p] Linux路径
```

- 参数必填：要创建的目录路径，相对路径、绝对路径都可以。
- `-p` 可选：父目录不存在时，把整条目录链一起建好。
- 例：`mkdir -p itcast/good/666`
- `Ctrl + L`：清屏。

**大白话：** 不加 `-p`，缺一层父目录就报错；加了 `-p`，缺哪层补哪层。

**注意：** 创建目录需要修改权限。练习尽量在自己的 HOME 目录里做；在 HOME 外可能因权限失败。

## 二、touch、cat、more：建文件与看内容

### touch：建空文件

```bash
touch Linux路径
```

- 无选项，参数必填。
- 文件不存在：创建空文件。
- 文件已存在：更新访问/修改时间，不覆盖内容。

**大白话：** 不在就建一个空文件；已经在就只“摸一下”时间。

### cat：一次显示全部内容

```bash
cat Linux路径
```

- 无选项，参数必填。
- 内容直接全部显示在终端。
- 适合短文件；长文件会刷屏。

### more：分页查看

```bash
more /etc/services
```

- 内容多时一页一页显示。
- 空格：翻下一页。
- `q`：退出查看。

**大白话：** `cat` 是一口气倒完；`more` 是一页页翻，适合长文件。

## 三、cp、mv：复制与移动

### cp：复制

```bash
cp [-r] 参数1 参数2
```

- 参数1：被复制的文件/文件夹。
- 参数2：复制到哪里。
- `-r` 可选：递归复制文件夹及其内容。

```bash
cp test.txt test2.txt
cp -r itheima itheima2
```

**大白话：** `cp` 只搬文件；要搬整个文件夹，必须加 `-r`，连锅端。

### mv：移动 / 改名

```bash
mv 参数1 参数2
```

- 参数1：被移动的文件/文件夹。
- 参数2：移动到哪里。
- 目标不存在：相当于改名。
- 目标存在：移进去/覆盖，先 `ls` 看清。

```bash
mv test.txt Desktop/
mv test2.txt test3.txt
mv test Desktop/
```

**大白话：** 同一目录里 `mv` 就是改名；跨目录就是搬家；目标已存在时可能覆盖。

## 四、rm：删除

```bash
rm [-r -f] 参数1 参数2 ... 参数N
```

- `-r`：删除文件夹及其内容（和 `cp -r` 的 `-r` 一样是“递归”）。
- `-f`：force，强制删除，不再询问。
- 普通用户删自己的普通文件通常不会问；`-f` 主要用于强制跳过询问。
- 多个参数用空格隔开。

```bash
rm test3.txt
rm -r test2
rm -r test2 test3 test4
```

**大白话：** Linux 没有回收站；`rm` 删掉通常就回不来。删之前先 `ls` 看清，尤其是 `-r`。

### 通配符 `*`

```bash
test*    # 以 test 开头
*test    # 以 test 结尾
*test*   # 包含 test
rm -r test*
```

- `*` 匹配任意内容（包括空）。
- `rm -r test*` 会删掉所有以 `test` 开头的文件和文件夹。
- **先 `ls test*` 预览，再删。**

## 五、su、exit 与 rm -rf 高危提醒

```bash
su - root
exit
```

- `su - root`：输入 root 密码，切换到 root 用户；`-` 表示同时加载 root 的环境。
- `exit`：退出当前 shell，回到普通用户。
- 普通用户提示符常见 `$`；root 常见 `#`。

**高危：**

```bash
rm -rf /
rm -rf /*
```

- 在 root 下执行会删除系统关键内容，效果接近“把 C 盘格式化”。
- **不要在真机、root 身份下执行；只在隔离虚拟机里理解原理。**

## 六、路径：相对、绝对、特殊符

### 相对路径

- 以当前目录为起点，路径不以 `/` 开头。
- 例：`cd Desktop`。

**大白话：** 从“我现在站的地方”出发。

### 绝对路径

- 以根目录 `/` 为起点，路径以 `/` 开头。
- 例：`cd /etc`。

**大白话：** 从“地图最顶上”出发，不管我现在在哪。

### 特殊路径符

```bash
.        # 当前目录，如 cd .
..       # 上一级目录，如 cd ..
~        # 当前用户 HOME，如 cd ~ 或 cd ~/Desktop
-        # 上一次所在目录，如 cd -
```

**大白话：** `.` 是脚下，`..` 是上一层，`~` 是家，`-` 是刚才待过的地方。

### 补充：路径里有空格

```bash
cd "my dir"
cd my\ dir
```

- 空格会把路径拆成两段；用双引号包住，或用反斜杠转义空格。
- 通配符 `*` 也会被 shell 解释，删之前先预览。

**大白话：** 路径里有空格，就把它当“一整句话”递给 shell，别让它拆开。

## 七、终端练习记录

**环境：** Ubuntu 虚拟机，练习目录 `/home/user/practice`。

```bash
pwd
# /home/user/practice

mkdir -p demo
touch a.txt
cat a.txt
# 空文件，无输出

cp a.txt a.bak
mv a.bak b.bak
rm b.bak

touch demo/x.txt
cp -r demo demo_copy
rm -r demo_copy

ls
# a.txt  demo
```

**观察：**

- `cp` 成功后，`ls` 里多出 `a.bak`。
- `mv a.bak b.bak` 不输出；`ls` 里 `a.bak` 消失，出现 `b.bak`。
- `rm b.bak` 不输出；`ls` 里 `b.bak` 消失。
- `cp -r demo demo_copy` 后，`demo_copy` 里包含 `x.txt`。
- `rm -r demo_copy` 后，只剩 `a.txt` 和 `demo`。
- 一开始把 `demo_copy` 打成 `demo-copy`，报“没有那个文件或目录”；下划线 `_` 和连字符 `-` 不是同一个字符。

**真实终端记录（含一次 `demo-copy` 拼写错误，下一条已纠正）：**

![Linux 命令终端练习记录](images/37-linuxcmd-practice.png)

## 八、纸质原稿

![Linux 命令进阶纸质笔记 1](images/37-linuxcmd1.JPG)

![Linux 命令进阶纸质笔记 2](images/37-linuxcmd2.JPG)

![Linux 命令进阶纸质笔记 3](images/37-linuxcmd3.JPG)

![Linux 命令进阶纸质笔记 4](images/37-linuxcmd4.JPG)

![Linux 命令进阶纸质笔记 5](images/37-linuxcmd5.JPG)

![Linux 命令进阶纸质笔记 6](images/37-linuxcmd6.JPG)

## 九、关联

- [33-Linux目录结构](33-Linux目录结构.md)
- [34-Linux命令基础](34-Linux命令基础-ls-cd-pwd.md)
- [35-Linux基础命令实操](35-Linux命令实操-pwd-ls-cd.md)
- [04-Linux网络命令实操](04-Linux网络命令实操.md)
