# 37-Linux命令进阶与路径

> 2026-12-03 晚：第二章 07—09 后的命令练习。
> 记录已经学过并实际练习的内容：目录/文件创建、查看、复制、移动、删除，路径与特殊字符，以及 root 身份下的风险。

## 一、学习范围

- 创建目录与文件：`mkdir`、`touch`
- 查看文件内容：`cat`
- 复制、移动、改名：`cp`、`mv`
- 删除：`rm`
- 路径：绝对路径、相对路径、`.`、`..`、`~`、`-`
- 特殊字符：空格、引号、反斜杠、通配符
- 身份切换：`su - root`、`sudo -i`、`exit`
- 高危操作：`rm -rf /`、`rm -rf /*`

## 二、创建目录与文件

### mkdir：创建目录

```bash
mkdir testdir
mkdir -p ~/practice/{logs,scripts,web}
```

- `mkdir 目录名`：创建单个目录。
- `-p`：父目录不存在时一并创建；目录已存在时不报错。
- 一次创建多个目录可用花括号展开（bash 特性）。

### touch：创建空文件 / 更新时间戳

```bash
touch a.txt
touch b.txt c.txt
```

- 文件不存在：创建空文件。
- 文件已存在：更新访问/修改时间，不覆盖内容。

### cat：查看文件内容

```bash
cat a.txt
```

- 适合短文件；长文件会一次刷屏。
- 不修改文件，只输出到终端。

## 三、复制、移动与删除

### cp：复制

```bash
cp a.txt a.bak
cp -r demo demo_copy
```

- `cp 源 目标`：复制文件。
- `-r`：递归复制目录及其内容。
- 目标不存在：创建新文件/新目录。
- 目标已存在：文件会被覆盖；目录可能变成“目标目录/源目录名”，执行前先用 `ls` 确认。

### mv：移动 / 改名

```bash
mv a.txt b.txt
mv testdir ~/practice/
```

- 同一目录内移动就是改名。
- 目标存在时可能覆盖；重要文件先备份。

### rm：删除

```bash
rm a.txt
rm -r testdir
rm -f a.txt
```

- `rm` 删除文件；`-r` 递归删除目录；`-f` 强制、不提示。
- **Linux 没有回收站式确认；删掉通常不可恢复。**
- 删除前先用 `ls` 看清目标，再执行。

## 四、路径与特殊字符

### 绝对路径与相对路径

```bash
cd /etc          # 绝对路径：从根开始
cd practice      # 相对路径：从当前目录开始
cd ..            # 上一级
cd ~             # 当前用户家目录
cd -             # 上一个所在目录
```

- `/`：根目录。
- `.`：当前目录。
- `..`：上一级目录。
- `~`：当前用户家目录。
- `-`：上一次所在目录（`cd -`）。

### WSL 下访问 Windows 盘

```bash
cd /mnt/d
```

- WSL 中 Windows 的 D 盘是 `/mnt/d`，不是 `/d`。

### 路径里有空格或特殊字符

```bash
cd "my dir"
cat 'a b.txt'
touch a\ b.txt
```

- 空格、引号、`$`、`!` 等字符容易被 shell 解释。
- 最稳的做法：路径整体加双引号 `"..."`；需要保留字面量时用单引号 `'...'`。
- 反斜杠 `\` 可以转义单个字符，例如 `a\ b.txt`。

### 通配符

```bash
ls *.txt
rm *.tmp
```

- `*` 匹配任意多个字符，`?` 匹配一个字符。
- **通配符 + `rm` 很危险；先 `ls` 预览，再删。**

## 五、身份切换与 root 风险

```bash
su - root
exit

sudo -i
exit
```

- `su - root`：切换到 root，需要 root 密码；`-` 表示同时加载 root 的环境。
- `sudo -i`：用当前用户密码提权到 root 环境。
- `exit`：退出当前 shell，回到普通用户。
- 普通用户提示符常见 `$`；root 常见 `#`。

**高危提醒：**

```bash
rm -rf /
rm -rf /*
```

- 这两条会删除系统关键内容，等同于在 Windows 上格式化 C 盘。
- **不要在真机、root 身份下执行；只在隔离虚拟机里理解原理。**
- 练习删除时，只删除自己创建的测试目录，并先 `pwd`、`ls` 确认位置。

## 六、练习记录

```bash
mkdir -p ~/practice/{logs,scripts,web}
touch a.txt
cat a.txt
cp a.txt a.bak
cp -r demo demo_copy
mv a.bak b.bak
rm b.bak
rm -r testdir
```

**练习原则：**

- 先 `pwd` 确认当前位置；
- 再 `ls` 确认目标；
- 删除只删自己创建的测试文件/目录；
- 不在 root 下练 `rm -rf`。

## 七、易错点

- `cp -r` 的目标已存在时，可能多套一层目录；先看 `ls`。
- `rm` 没有回收站；`rm -rf` 少一个空格、多一个 `/` 都可能出事。
- 路径有空格必须加引号或转义。
- `ls -h` 单独用没意义；`-h` 要配合 `-l`。
- WSL 的 Windows 盘是 `/mnt/d`，不是 `/d`。
- `su - root` 与 `sudo -i` 的密码来源不同：前者 root 密码，后者当前用户密码。

## 八、纸质原稿

![Linux 命令进阶纸质笔记 1](images/37-linuxcmd1.JPG)

![Linux 命令进阶纸质笔记 2](images/37-linuxcmd2.JPG)

![Linux 命令进阶纸质笔记 3](images/37-linuxcmd3.JPG)

![Linux 命令进阶纸质笔记 4](images/37-linuxcmd4.JPG)

![Linux 命令进阶纸质笔记 5](images/37-linuxcmd5.JPG)

![Linux 命令进阶纸质笔记 6](images/37-linuxcmd6.JPG)

## 九、关联

- [33-Linux目录结构](33-Linux目录结构.md)
- [34-Linux命令基础](34-Linux命令基础.md)
- [35-Linux基础命令实操](35-Linux基础命令实操.md)
- [04-Linux网络命令实操](04-Linux网络命令实操.md)
