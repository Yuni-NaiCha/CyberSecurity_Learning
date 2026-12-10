# 38-Linux文件查找与管道

> 纸质原稿在文末。

## 一、which：命令本体在哪里

🎯 **总体解释**：`which` 用来查一个命令对应的可执行文件放在哪个目录；Linux 命令本体也是二进制程序，和 Windows 的 `.exe` 一个意思。

🔧 **硬核解析**：

```bash
which pwd
which mv
which cd
```

- 输出的是命令的完整路径，例如 `/usr/bin/pwd`。
- `cd` 是 shell 内置命令，不是独立程序，`which cd` 可能没有输出，这是正常的。
- `which` 只在 `PATH` 里找，不等于全盘搜索。

💬 **大白话翻译**：`which` 就是问“这个命令的程序文件住哪”；内置命令没有单独文件，所以问不到。

---

## 二、find：按文件名找

🎯 **总体解释**：`find` 从指定目录开始，按条件递归查找文件。

🔧 **硬核解析**：

```bash
find 起始路径 -name "被查找文件名"
find / -name "test"
find / -name "*test*"
```

- `-name` 按文件名匹配。
- `*` 是通配符，表示任意字符；`"*test*"` 表示文件名里包含 `test`。
- 从 `/` 开始会扫描整个系统，慢且常报权限错误，可加 `2>/dev/null` 屏蔽错误。

💬 **大白话翻译**：`find` 就是“从哪个目录开始，按什么名字找”；`*` 是“名字里随便有什么都行”。

---

## 三、find：按文件大小找

🎯 **总体解释**：`find -size` 按文件大小筛选，适合找大日志、清理磁盘。

🔧 **硬核解析**：

```bash
find 起始路径 -size +|-n[ckMG]
find / -size -10k
find / -size +100M
find / -size +1G
```

- `+` 大于，`-` 小于；`n` 是数字。
- 单位：`c` 字节、`k` KB、`M` MB、`G` GB。
- 例：`-10k` 小于 10 KB；`+100M` 大于 100 MB。

💬 **大白话翻译**：`+` 是“大于”，`-` 是“小于”，后面跟数字和单位；找大文件就用 `+100M`、`+1G`。

---

## 四、grep：按关键字过滤行

🎯 **总体解释**：`grep` 从文件或标准输入里，挑出包含关键字的行。

🔧 **硬核解析**：

```bash
grep [-n] "关键字" 文件路径
grep "itheima" test.txt
grep -n "code" test.txt
```

- `-n` 显示匹配行行号。
- 关键字有空格或特殊符号时，用双引号包起来。
- 文件路径可省略，此时从标准输入读，常和管道配合。

💬 **大白话翻译**：`grep` 就是“在一堆文字里，把含这个关键词的行挑出来”；`-n` 顺便告诉你第几行。

---

## 五、wc：统计行数、单词数、字节数

🎯 **总体解释**：`wc` 做数量统计，常用来看文件有多少行、多少单词、多少字节。

🔧 **硬核解析**：

```bash
wc [-c -m -l -w] 文件路径
wc test.txt
```

- `-l` 行数；`-w` 单词数；`-c` 字节数；`-m` 字符数。
- 默认输出顺序：行数、单词数、字节数。
- 也可以从标准输入读，常接管道。

💬 **大白话翻译**：`wc` 就是“数一数”：几行、几个词、多少字节；默认按“行、词、字节”排。

---

## 六、管道符：把左边结果交给右边

🎯 **总体解释**：`|` 把左边命令的输出，作为右边命令的输入。

🔧 **硬核解析**：

```bash
cat itheima.txt | grep "itheima"
ls -l /usr/bin | wc -l
cat test.txt | grep "itcast" | grep "itheima"
```

- 左边命令的“输出”变成右边命令的“输入”。
- 可以串多个管道，前一个的输出给后一个。
- `ls -l /usr/bin | wc -l`：统计 `/usr/bin` 下有多少行。

💬 **大白话翻译**：管道就是“把前一个命令的结果，直接递给下一个命令接着处理”，像流水线。

---

## 七、终端实操记录（2026-12-05）

**练习目录：** `~/practice`

```bash
printf '%s\n' apple banana apple cherry > fruits.txt
cat fruits.txt
echo "date" >> fruits.txt
cat fruits.txt
wc -l fruits.txt
grep apple fruits.txt
grep -n apple fruits.txt
cat fruits.txt | grep apple
cat fruits.txt | grep apple | wc -l
```

**实际输出：**

```
apple
banana
apple
cherry
date

wc -l：5 fruits.txt
grep apple：apple、apple（两行）
grep -n：1:apple、3:apple
管道 + grep：两个 apple
管道 + wc -l：2
```

**观察：**

- `>` 新建/覆盖文件；`>>` 追加，`date` 被加在最后。
- `grep` 返回所有匹配行，不是去重；文件里有两个 `apple`，所以输出两行。
- `grep -n` 显示匹配行号：1 和 3。
- `|` 把左边输出交给右边；`cat ... | grep ... | wc -l` 最后统计为 2。

![管道与重定向终端实操](images/38-linux-pipe-terminal.png)

## 八、补充：> 与 >> 的区别

🎯 **总体解释**：`>` 和 `>>` 都是把命令输出写进文件，区别是覆盖还是追加。

🔧 **硬核解析**：

```bash
echo "第一行" > note.txt    # 覆盖/新建
echo "第二行" >> note.txt   # 追加到末尾
cat note.txt
```

- `>`：文件不存在就新建；已存在就清空再写。
- `>>`：文件不存在就新建；已存在就追加，不清空。
- `2>`：把错误输出写进文件；`2>>` 追加错误输出。
- `&>`：标准输出和错误一起写；`> file 2>&1` 是常见写法。

💬 **大白话翻译**：`>` 是“重写”，`>>` 是“接着写”；不确定时用 `>>`，别把原文件冲掉。

⚠️ **注意**：`>` 会直接覆盖，重要文件先备份；`rm` 和 `>` 都能让文件内容瞬间消失。

## 九、纸质原稿

![which 命令纸质笔记](images/38-linux-which.JPG)

![find 按文件名/大小纸质笔记](images/38-linux-find.JPG)

![grep 与 wc 纸质笔记](images/38-linux-grep-wc.JPG)

![管道符纸质笔记](images/38-linux-pipe.JPG)

## 十、关联

- [34-Linux命令基础](34-Linux命令基础-ls-cd-pwd.md)
- [35-Linux基础命令实操](35-Linux命令实操-pwd-ls-cd.md)
- [37-Linux命令进阶与路径](37-Linux命令-文件操作-mkdir-touch-cp-mv-rm.md)
