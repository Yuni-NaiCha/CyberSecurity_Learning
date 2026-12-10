# 44-Linux命令-chown-chgrp

> 命令笔记：先记语法和参数，再用 `ls -l` 看属主/属组的变化。chmod 改权限，chown 改主人，别混。

## 一、chown：改属主/属组

**语法：**

```bash
chown [选项] 用户[:组] 文件或目录
```

- 参数 1：用户，必填；写成 `用户:组` 时，组也一起改。
- 参数 2：文件或目录，必填。
- 只改属组：`chown :组 文件`。
- `-R` 可选：递归，目录内全部改。
- `-v` 可选：显示处理过程。
- `-c` 可选：只显示实际改了的。
- `--reference=参考文件` 可选：照抄参考文件的属主/属组。
- `-h` 可选：改符号链接本身，不改它指向的文件。

**示例：**

```bash
sudo chown user note.txt
sudo chown user:user note.txt
sudo chown :developer note.txt
sudo chown -R user:user ~/practice
```

**大白话：** `chown` 是给文件换主人；`chmod` 是换门锁。换主人用 `chown`，改读写执行权限用 `chmod`。

**注意：**

- `chown` 通常要 root 或相应权限，所以常配合 `sudo`。
- `-R` 递归危险，先确认路径。
- 不要改系统目录的属主。

## 二、chgrp：只改属组

**语法：**

```bash
chgrp [选项] 组 文件或目录
```

- 参数 1：组名，必填。
- 参数 2：文件或目录，必填。
- `-R` 可选：递归改。
- 例：`sudo chgrp adm note.txt`。

**大白话：** `chgrp` 只换组，不换主人；效果等同于 `chown :组 文件`。

## 三、查看结果

```bash
ls -l 文件
```

- 第三列：属主。
- 第四列：属组。

**实操前：**

```text
-rw-rw-r-- 1 user user 0 12月 8 23:06 chown-test.txt
```

**改属组后：**

```text
-rw-rw-r-- 1 user adm  0 12月 8 23:06 chown-test.txt
```

只改了第四列，权限位没变。

## 四、易错与安全边界

- `chown` 不是改权限，`chmod` 才是改权限。
- `chown user:group 文件`：用户和组一起改。
- `chown :group 文件`：只改属组。
- `-R` 是递归，先确认路径。
- 不要写 `chown -R user:user /`。
- 只在自己有授权的机器/靶场练。

## 五、纸质原稿

![chown 语法与选项纸质笔记](images/44-chown-paper-1.JPG)

![chown 示例与 chgrp 纸质笔记](images/44-chown-paper-2.JPG)

## 六、终端实操

![chown 前查看属主属组](images/44-chown-terminal-1.png)

![chgrp 后属组变为 adm](images/44-chown-terminal-2.png)

## 七、关联

- [41-Linux用户权限与chmod](41-Linux命令-chmod-用户权限.md)
- [37-Linux命令进阶-mkdir-touch-cp-mv-rm](37-Linux命令-文件操作-mkdir-touch-cp-mv-rm.md)
- [40-Linux命令-vim](40-Linux命令-vim.md)
