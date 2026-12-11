# 57-Linux命令-压缩与解压-tar-zip

> 命令笔记：tar 先打包，gzip 再压缩；zip 是另一套常用格式。

## 一、tar 和 gzip 的区别

```
.tar       归档文件（tarball）：把多个文件装进一个包，体积不一定变小
.tar.gz    先 tar 打包，再用 gzip 压缩，体积明显变小
```

**大白话：** tar 是纸箱，gzip 是把纸箱抽真空。

## 二、tar 选项

```
-c  创建归档
-x  解压/提取
-v  显示过程
-f  指定文件名（必须放最后，后面紧跟包名）
-z  gzip 压缩/解压
-C  指定解压目标目录（单独使用）
```

**注意：**

```
-f 后面必须马上跟包名
-z 建议放前面；-C 与其它参数分开写更清楚
```

## 三、打包 / 压缩

**只打包，不压缩：**

```bash
tar -cvf test.tar 1.txt 2.txt 3.txt
```

**打包 + gzip 压缩：**

```bash
tar -zcvf test.tar.gz 1.txt 2.txt 3.txt
```

**打包目录：**

```bash
tar -zcvf test.tar.gz testdir/
```

## 四、解压

**解压 .tar：**

```bash
tar -xvf test.tar
```

**解压 .tar.gz 到当前目录：**

```bash
tar -xzvf test.tar.gz
```

**解压到指定目录：**

```bash
tar -xzvf test.tar.gz -C /home/itheima
```

**注意：**

```
解压前先看包里有什么：tar -tf test.tar.gz
不要直接解压到 / 或系统目录
```

## 五、zip / unzip

**压缩文件：**

```bash
zip test.zip a.txt b.txt c.txt
```

**压缩目录加 `-r`：**

```bash
zip -r test.zip testdir/
```

**解压：**

```bash
unzip test.zip
unzip test.zip -d /home/itheima
```

- `-r`：递归包含文件夹。
- `-d`：指定解压目标目录，类似 tar 的 `-C`。

## 六、必背

```
tar -cvf      只打包
tar -zcvf     打包 + gzip
tar -xvf      解压 tar
tar -xzvf     解压 tar.gz
tar -tf       看包内容
zip -r        压缩目录
unzip -d      解压到指定目录
```

## 七、安全注意

```
压缩前先 pwd/ls，确认没把 / 或家目录整个打进去
解压前先 tar -tf 看内容
不要用绝对路径乱解压
```

## 八、终端实操（2026-12-12）

**在 `~/practice/archive-demo` 里创建 3 个文件：**

```bash
mkdir -p ~/practice/archive-demo
cd ~/practice/archive-demo
echo "one" > 1.txt
echo "two" > 2.txt
echo "three" > 3.txt
```

**tar 打包：**

```bash
tar -cvf test.tar 1.txt 2.txt 3.txt
tar -tf test.tar
```

```
1.txt
2.txt
3.txt
```

**gzip 压缩：**

```bash
tar -zcvf test.tar.gz 1.txt 2.txt 3.txt
file test.tar.gz
```

```
test.tar.gz: gzip compressed data
```

**解压到指定目录：**

```bash
mkdir -p extract
tar -xzvf test.tar.gz -C extract
ls -lh extract
```

```
1.txt  2.txt  3.txt
```

**zip / unzip：**

```bash
zip test.zip 1.txt 2.txt 3.txt
unzip -l test.zip
mkdir -p unzip-dir
unzip test.zip -d unzip-dir
ls -lh unzip-dir
```

**本次操作中的一个错：**

```
第一次把 unzip 打成了 nzip
系统提示“找不到命令”
改回 unzip 后成功
```

**这不是“不会”，是命令打错；报错后看提示、改拼写，是正常排障。**

![tar 打包与第一次命名](images/57-tar-practice-1.png)

![file 确认 gzip 与解压](images/57-tar-practice-2.png)

![zip 与 unzip 实操（含 nzip 笔误）](images/57-zip-practice.png)

## 九、纸质原稿

![tar 压缩与解压纸质笔记](images/57-tar.JPG)

![zip/unzip 纸质笔记](images/57-zip.JPG)

## 十、关联

- [55-Linux命令-环境变量-env-export-source](55-Linux命令-环境变量-env-export-source.md)
- [56-Linux命令-文件上传下载-scp-sftp-rz-sz](56-Linux命令-文件上传下载-scp-sftp-rz-sz.md)
