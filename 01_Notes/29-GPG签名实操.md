# 29-GPG签名实操

## 一、签名在做什么

- **签名**：用私钥对“内容的哈希”签名，证明“这是我发的、内容没被改”。
- **验签**：别人用你的公钥验证签名。
- **签名不是加密**：不隐藏内容；要保密得用加密。

## 二、动手记录（Kleopatra + gpg 2.5.24）

### ① 已有密钥

| 项 | 值 |
|---|---|
| UID | Yuni-NaiCha（邮箱省略） |
| 算法 | EdDSA |
| 有效期 | 2026-11-15 — 2029-11-15 |
| 密钥 ID | 23FD 5B67 01D0 5E34 |

### ② 签名

```powershell
"hello yuni" | Set-Content -Encoding ascii test.txt
gpg --detach-sign test.txt
```

输出：

```
gpg: Signature made 11/29/26 20:46:32
gpg:                using EdDSA key
                     A609970CC15270EE3B2DA81223FD5B6701D05E34
（原输出是一行，这里为排版换行）
```

### ③ 验证成功

```powershell
gpg --verify test.txt.sig test.txt
```

```
gpg: Good signature from "Yuni-NaiCha ..." [ultimate]
```

### ④ 改一个字符再验

```powershell
"hello yuni!" | Set-Content -Encoding ascii test.txt
gpg --verify test.txt.sig test.txt
```

```
gpg: BAD signature from "Yuni-NaiCha ..." [ultimate]
```

**内容只多了一个感叹号，签名就从 Good 变成 BAD。**

![GPG 签名/验签终端演示（测试密钥，非个人密钥）](images/29-gpg-demo.png)

**截图说明：用临时测试密钥跑 `--detach-sign` / `--verify`；不是个人密钥，UID 与密钥都是测试值。**

## 三、这几种输出分别说明什么

| 输出 | 含义 |
|---|---|
| `Good signature from ...` | 签名有效，内容没改 |
| `BAD signature` | 内容被改过，或签名对不上 |
| `Can't check signature: No public key` | 没导入对方公钥 |

## 四、签名与哈希的关系

```
签名 = 先算内容的哈希，再用私钥对这个哈希做运算
验证 = 用公钥还原出哈希，再和“重新算的哈希”对比
```

**所以：哈希负责“内容有没有变”，签名负责“是谁签的”。**

## 五、EdDSA 与 RSA

- 两种都能签名；这次用的是 EdDSA（椭圆曲线，密钥短、签名快）。
- 算法不同不影响概念：都是私钥签、公钥验。

## 六、私钥安全

- 私钥只留在本机/离线 U 盘，**不发人、不传网盘、不进仓库**。
- 公钥可以公开。
- 签名不会暴露私钥；导出私钥才会。

## 七、总结

1. 签名用私钥，验签用公钥。
2. 签名不隐藏内容，只证明来源与完整性。
3. 内容改一个字符，验签就会失败（实测 Good → BAD）。
4. 哈希管完整性，签名管身份。

## 八、学习作用

- 能在命令行完成一次签名与验签。
- 能解释 `Good signature` 与 `BAD signature` 的含义。
- 能说清签名和哈希、加密的区别。

## 十、必须记住的（面试也会问）

1. **签名用私钥，验签用公钥**；签名不隐藏内容。
2. **签名签的是哈希**：先算哈希，再对哈希签名，所以改一位就失败。
3. **detached 签名** `.sig` 是独立文件；inline 签名把内容+签名放一个文件。
4. **Good / BAD / 无公钥** 三种结果的含义。
5. **密钥 ID 与指纹**：ID 是短标识，指纹才是完整身份；核对指纹防冒充。
6. **信任模型**：GPG 是“Web of Trust”，不是 CA；自己的钥匙 trust=ultimate。
7. **私钥保护**：口令 + 离线保存；导出私钥要谨慎。
8. **常见用途**：签 Git commit/tag、验软件发布包、加密邮件/文件、签名文档。

## 十一、背不背

**必背 5 条（练两三次就记住）：**

```bash
gpg --list-keys --fingerprint
gpg --detach-sign 文件
gpg --verify 文件.sig 文件
gpg --armor --export 名字 > pub.asc
gpg --import pub.asc
```

**会用就行：** `--quick-generate-key`、`--encrypt`、`--decrypt`
**不用背：** `--gen-revoke`、`--edit-key`、keyserver、智能卡

**之后在哪会再遇到：** Git 签名提交、软件发布包验签、面试问答。

## 十二、关联

- [27-哈希与密码存储](27-哈希与密码存储.md)
