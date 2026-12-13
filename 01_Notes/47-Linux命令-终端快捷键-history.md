# 47-Linux终端快捷键与history

> 命令笔记：快捷键不是考试重点，但能明显减少敲错和重复输入；先记最常用的。

## 一、控制类快捷键

| 快捷键 | 作用 |
|---|---|
| `Ctrl+C` | 中断当前命令（不是所有程序都“强杀”） |
| `Ctrl+D` | EOF；在空行退出当前 shell/登录 |
| `Ctrl+Z` | 挂起当前进程到后台 |
| `Ctrl+L` | 清屏，等同 `clear` |

**注意：**

- `Ctrl+C` 是发送中断信号，不是 `kill -9`。
- `Ctrl+D` 是输入结束，不是“退出某个程序页面”。
- `Ctrl+Z` 是挂起，不是终止。

## 二、光标移动与编辑

| 快捷键 | 作用 |
|---|---|
| `Ctrl+A` | 到行首 |
| `Ctrl+E` | 到行尾 |
| `Ctrl+←/→` | 按单词跳 |
| `Ctrl+W` | 删前一个词 |
| `Ctrl+U` | 删到行首 |
| `Ctrl+K` | 删到行尾 |

**大白话：** 这些是 bash/readline 的编辑键；终端和很多输入框都能用。

## 三、history：命令历史

```bash
history
history | grep ch
!前缀
Ctrl+R
```

- `history`：列出历史命令。
- `history | grep ch`：过滤含 `ch` 的命令。
- `!前缀`：执行最近一条以该前缀开头的命令。
- `Ctrl+R`：反向搜索历史；回车执行，左右键取出但不执行。

**例子：**

```bash
history | grep ssh
!ssh
```

## 四、安全注意

- 历史文件可能保存明文密码/Token；不要把密码直接写在命令行里。
- 临时避免记录：命令前加一个空格（需 `HISTCONTROL=ignorespace`）。
- 删除单条历史：先 `history` 找到编号，再 `history -d 编号`。
- 共享机器上，历史文件也是信息泄露点。

## 五、纸质原稿

![终端快捷键与 history 纸质笔记](images/47-shortcuts.JPG)

## 六、关联

- [46-Linux软件安装与systemctl](46-Linux命令-apt-yum-systemctl.md)
- [48-Linux网络请求与下载](48-Linux命令-ping-wget-curl.md)
