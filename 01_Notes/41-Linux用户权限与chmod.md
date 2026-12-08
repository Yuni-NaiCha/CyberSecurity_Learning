# 41-Linux用户权限与chmod

> 纸质原稿在文末。

## 一、root、su 与 sudo

🎯 **总体解释**：Linux 是多用户系统；root 是超级管理员，普通用户只在 HOME 内权限较大，出了 HOME 多数地方只能读/执行，不能修改。

🔧 **硬核解析**：

```bash
su - [用户名]
exit        # 或 Ctrl+D，退回上一用户
sudo 命令
```

- `su -`：切换用户；`-` 表示同时加载目标用户的环境变量，建议带上。
- 不写用户名，默认切到 root。
- 普通用户切 root 要输 root 密码；root 切普通用户不需要密码。
- `sudo`：让普通用户临时以 root 权限执行一条命令。
- `sudo` 权限配置在 `/etc/sudoers`，必须用 `visudo` 改，避免语法错误锁死。

💬 **大白话翻译**：`su` 是“整个人换过去”，`sudo` 是“借 root 的手做一件事”；能借一次，不要长期住在 root 里。

⚠️ **安全提醒**：

- 不建议长期使用 root，误操作会直接损坏系统。
- `/etc/sudoers` 里 `NOPASSWD: ALL` 等于免密给全部权限，只适合一次性实验机；生产/日常机不要这么写。
- 实验后要删除这行并 `visudo` 检查。

---

## 二、用户与用户组管理

🎯 **总体解释**：Linux 用用户和组来分配权限；一个用户可以属于多个组。

🔧 **硬核解析**：

```bash
groupadd test          # 创建组
groupdel test          # 删除组

useradd [-g 组] [-d HOME路径] 用户名
userdel [-r] 用户名
id [用户名]
usermod -aG 组 用户名
usermod -rG 组 用户名
```

- `useradd`：不指定 `-g` 会创建同名组并加入；`-d` 指定 HOME，默认 `/home/用户名`。
- `userdel -r`：同时删除 HOME；不用 `-r` 保留 HOME。
- `id`：查看用户所属组；不写用户名看自己。
- `usermod -aG`：把用户**追加**到组；`-rG` 从组中移除（不同发行版参数可能不同，以 `usermod --help` 为准）。
- 这些命令通常需要 root 或 sudo。

💬 **大白话翻译**：组是“权限口袋”，用户放进哪个口袋，就拿到那袋权限；`-aG` 是加口袋，别把原来的口袋弄丢。

---

## 三、getent：查看用户与组

🎯 **总体解释**：`getent` 查询系统用户/组数据库。

🔧 **硬核解析**：

```bash
getent passwd
getent group
```

`passwd` 每行字段：

```
用户名:密码(x):UID:GID:描述信息:HOME目录:登录Shell
```

`group` 每行字段：

```
组名:组密码(x):GID
```

💬 **大白话翻译**：`getent passwd` 是“把系统里所有用户名单拉出来”，`getent group` 是“把组名单拉出来”。

---

## 四、看权限：ls -l 的十位

🎯 **总体解释**：`ls -l` 第一位是文件类型，后面九位分三组：属主、属组、其他用户。

🔧 **硬核解析**：

```
drwxr-xr-x. 3 itheima itheima ...
```

```
d          rwx        r-x        r-x
文件类型   属主权限   属组权限   其他用户权限
```

- 文件类型：`-` 普通文件，`d` 目录，`l` 软链接。
- `r` 读：文件可看内容；目录可列出内容（`ls`）。
- `w` 写：文件可改内容；目录可创建/删除/改名。
- `x` 执行：文件可执行；目录可进入/穿过（`cd`）。

💬 **大白话翻译**：目录的 `r` 是“能看名单”，`w` 是“能增删改”，`x` 是“能进门”；只有 `r` 没有 `x`，看得到名字也进不去。

---

## 五、权限码：4 / 2 / 1

🎯 **总体解释**：`r=4`、`w=2`、`x=1`，三个数字相加就是一位权限码。

🔧 **硬核解析**：

```
0 = ---
1 = --x
2 = -w-
3 = -wx
4 = r--
5 = r-x
6 = rw-
7 = rwx
```

**拆法：从 4、2、1 里能减就减。**

```
7：4 + 2 + 1 = rwx
5：4 + 1     = r-x
3：2 + 1     = -wx
6：4 + 2     = rw-
640：6=rw- / 4=r-- / 0=---
751：7=rwx / 5=r-x / 1=--x
```

**常见：**

```
755 = rwx r-x r-x   目录/可执行文件
644 = rw- r-- r--   普通文件
600 = rw- --- ---   私有文件
700 = rwx --- ---   私有目录
777 = 全开，别用
```

💬 **大白话翻译**：不用背 0—7 全表，记住 4/2/1，像找零钱一样拆。

---

## 六、chmod：改权限

🎯 **总体解释**：`chmod` 修改文件/目录权限；只有属主或 root 能改。

🔧 **硬核解析**：

```bash
chmod [-R] 权限 文件或目录
chmod 755 test.sh
chmod -R 755 目录
chmod u=rwx,g=rx,o=x 文件
```

- 数字模式：`755`、`644`。
- 符号模式：`u` 属主、`g` 属组、`o` 其他；`a` 全部。
- `-R`：递归应用到目录内全部内容；危险，先确认路径。
- 不要随手 `chmod -R 777`；权限过宽会扩大攻击面。

💬 **大白话翻译**：`chmod` 就是“改门锁”；`-R` 是把整栋楼的门锁一起改，改错很难收拾。

⚠️ **危险操作提醒**：

- `chmod 000` 会让文件/目录暂时不可访问；实验后要改回来。
- 对系统目录乱改权限，可能导致服务启动失败。
- 改之前先 `ls -ld` 看清属主和当前权限。

---

## 七、chmod 危险操作实操（沙盒）

只在 `~/practice/danger-test` 里做，不碰系统目录。

**先建一个可毁的沙盒：**

```bash
cd ~/practice
rm -rf danger-test
mkdir -p danger-test/keep danger-test/trash danger-test/locked
echo "hello" > danger-test/keep/a.txt
echo "secret" > danger-test/keep/b.txt
echo "tmp1" > danger-test/keep/old.tmp
cp -r danger-test/keep/. danger-test/trash/
ls -R danger-test
```

![危险操作沙盒初始结构](images/41-chmod-danger-1.png)

**把文件锁死，再验证读不了：**

```bash
chmod 000 danger-test/keep/a.txt
ls -l danger-test/keep/a.txt
cat danger-test/keep/a.txt
```

**结果：**

```text
---------- ... a.txt
cat: ...: 权限不够
```

**改回来：**

```bash
chmod 644 danger-test/keep/a.txt
cat danger-test/keep/a.txt
```

**结果：**

```text
-rw-r--r-- ... a.txt
hello
```

![chmod 000 锁文件与 644 恢复](images/41-chmod-danger-2.png)

**记住：**

- 属主即使把权限改成 `000`，仍然可以 `chmod` 改回来。
- `chmod -R 000 目录` 会让目录进不去，实验后要 `chmod -R 755` 恢复。
- 删除用 `rm -rf` 前，先 `ls -R` 看清路径；Linux 没有回收站。

### 恢复目录、删除与覆盖（实机输出）

**目录被 `chmod -R 000` 锁住后，普通用户会读不了子项：**

```bash
chmod -R 000 danger-test/locked
# chmod: 无法读取目录 'danger-test/locked': 权限不够
sudo chmod -R 000 danger-test/locked
ls -ld danger-test/locked
# d--------- ... danger-test/locked
sudo chmod -R 755 danger-test/locked
ls -ld danger-test/locked
# drwxr-xr-x ... danger-test/locked
```

**原因：目录的 `x` 是“能进入”，`000` 后普通用户无法遍历；root 可以绕过。**

![锁定目录与恢复](images/41-chmod-danger-3.png)

**继续练删除和覆盖：**

```bash
ls -R danger-test/trash
rm -rf danger-test/trash

find danger-test -name "*.tmp" -print
find danger-test -name "*.tmp" -delete
find danger-test -name "*.tmp"

echo "old" > danger-test/keep/a.txt
echo "new" > danger-test/keep/b.txt
mv danger-test/keep/b.txt danger-test/keep/a.txt
cat danger-test/keep/a.txt
# new
```

**结论：**

- `find -print` 先预览，再 `-delete`。
- `mv` 覆盖目标文件时没有提示；生产环境先备份。
- 最后 `rm -rf danger-test` 清空沙盒。

![删除、find 与 mv 覆盖测试](images/41-chmod-danger-4.png)

---

## 八、身份与权限排查四件套（安全常用）

🎯 **总体解释**：拿到一台 Linux 主机，先确认“我是谁、我属于哪些组、系统里有哪些用户、我能借到多大权限”。这四条是权限排查、提权检查和应急响应的入口。

🔧 **硬核解析**：

```bash
whoami
id
getent passwd | head -5
sudo -l
```

- `whoami`：显示当前有效用户名。
- `id`：显示 UID、GID、所属组；重点看是否在 `sudo`、`wheel`、`adm` 等组里。
- `getent passwd | head -5`：从系统用户数据库拉前 5 行；每行格式为  
  `用户名:密码(x):UID:GID:描述:HOME:登录Shell`。  
  安全排查时看有没有异常 UID 0 账号、不该有的登录 Shell。
- `sudo -l`：列出当前用户能通过 sudo 执行哪些命令；重点看有没有 `NOPASSWD: ALL`、可写脚本、可提权的命令。

### `sudo` / `wheel` / `adm` 三个组

- **sudo**：Debian/Ubuntu 体系里最常见的“可提权”组；成员能否 sudo、能执行什么，最终由 `/etc/sudoers` 决定。Ubuntu 安装时创建的第一个用户通常在这个组。
- **wheel**：RHEL/CentOS/Fedora 体系传统的管理员组；很多发行版在 sudoers 里配置了 `%wheel ALL=(ALL) ALL`。Debian/Ubuntu 上也可能存在这个组，但不一定是默认提权组。
- **adm**：Debian/Ubuntu 里偏“看日志”的组，常用来读取 `/var/log` 下的日志；它**不默认等于 sudo 管理员**，不要看到 adm 就以为能提权。

**排查时：**

```bash
id
getent group sudo wheel adm
```

- `id` 看自己实际在不在这些组。
- `getent group` 看组里有哪些成员。
- 真正能不能 sudo，仍要看 `sudo -l`，不能只看组名。

### 实机记录（2026-12-08）

```text
$ whoami
user

$ id
uid=1000(user) gid=1000(user) groups=1000(user),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),122(lpadmin),135(lxd),136(sambashare)
```

**读法：**

- 普通用户 `user`，UID 1000；UID 0 才是 root。
- 在 `sudo` 组（27）→ 具备通过 sudo 提权的入口。
- 在 `adm` 组（4）→ 可读部分日志，不等于 root。
- 不在 `wheel` 组；Ubuntu 默认也不用 wheel 作为提权组。

```text
$ getent passwd | head -5
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
...
```

- 系统账号很多是 `nologin`，不能登录，正常。
- 重点看有没有“非 root 但 UID=0”的异常账号；本次没有。

```text
$ sudo -l
[sudo] user 的密码：
匹配 %2$s 上 %1$s 的默认条目：
    env_reset, mail_badpass,
    secure_path=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin,
    use_pty

用户 user 可以在 user-VirtualBox 上运行以下命令：
    (ALL : ALL) ALL
```

**读法：**

- `(ALL : ALL) ALL` = 该用户可以通过 sudo 以任意用户/任意组执行任意命令；权限很大，但当前仍需输入自己的密码（没有 `NOPASSWD`）。
- 这是 Ubuntu 安装时第一个用户加入 `sudo` 组后的常见默认配置。

```text
$ getent group sudo wheel adm
sudo:x:27:user
adm:x:4:syslog,user
```

- `sudo` 组：27，成员 `user`。
- `adm` 组：4，成员有 `syslog` 和 `user`；偏日志读取。
- `wheel` 没有输出：这台 Ubuntu 上默认没有这个组，正常。

**注意：** `sudo -l` 结尾是小写字母 `l`（list），不是数字 `1`。

![sudo -l 正确输出与 sudo/wheel/adm 组成员](images/41-identity-sudo-l.png)



💬 **大白话翻译**：先问“我是谁”，再问“我属于哪个圈子”，再看“系统里还有谁”，最后看“我能借到多大的权力”。四条连起来，就是权限排查的第一步。

⚠️ **安全边界**：

- `getent passwd` 是只读枚举，但只在自己有授权的机器/靶场上用。
- `sudo -l` 只是查看，不等于可以随便提权；发现配置问题要报告，不要擅自利用。
- 真实单位/他人系统，没有书面授权不碰。

---

## 九、纸质原稿

![root、su、sudo 纸质笔记](images/41-linux-root-su-sudo.JPG)

![用户与用户组管理纸质笔记](images/41-linux-user-group.JPG)

![getent 与权限查看纸质笔记](images/41-linux-getent-permissions.JPG)

![chmod 与权限码纸质笔记](images/41-linux-chmod.JPG)

![身份与权限排查四件套纸质笔记 1](images/41-identity-1.JPG)

![身份与权限排查四件套纸质笔记 2](images/41-identity-2.JPG)

## 十、关联

- [40-Linux命令-vim](40-Linux命令-vim.md)
- [39-Linux命令-echo-tail-重定向](39-Linux命令-echo-tail-重定向.md)
- [37-Linux命令进阶-mkdir-touch-cp-mv-rm](37-Linux命令进阶-mkdir-touch-cp-mv-rm.md)
