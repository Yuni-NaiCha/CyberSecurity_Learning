# 45-Linux危险操作沙盒实操

> 只在 `~/practice/danger-test` 里做；不碰系统目录，不加不必要的 sudo。
> 这页记录 chmod 锁文件、rm、find -delete、mv 覆盖的真实输出。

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

![危险操作沙盒初始结构](images/45-chmod-danger-1.png)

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

![chmod 000 锁文件与 644 恢复](images/45-chmod-danger-2.png)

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

![锁定目录与恢复](images/45-chmod-danger-3.png)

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

![删除、find 与 mv 覆盖测试](images/45-chmod-danger-4.png)

---

## 关联

- [41-Linux用户权限与chmod](41-Linux命令-chmod-用户权限.md)
- [37-Linux命令进阶-mkdir-touch-cp-mv-rm](37-Linux命令-文件操作-mkdir-touch-cp-mv-rm.md)
- [38-Linux命令-find-grep-wc-管道](38-Linux命令-find-grep-wc-管道.md)
