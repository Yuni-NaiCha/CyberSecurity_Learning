# 28-TLS握手与证书链

## 一、TLS 在做什么

- 跑在 TCP 之上，给 HTTP 套一层加密。
- 三件事：**保密**（别人看不懂）、**完整**（改过能发现）、**认证**（确认对面是谁）。
- SSL 是旧名字，TLS 是它的后继；现在说“SSL 证书”其实就是 TLS 证书。

## 二、对称加密与非对称加密

| | 密钥 | 速度 | 用在哪 |
|---|---|---|---|
| 对称加密 | 发送方和接收方用**同一把**密钥 | 快 | 握手完成后传数据 |
| 非对称加密 | **公钥**加密、**私钥**解密（或反过来） | 慢 | 握手阶段换密钥、验签名 |

**一句话：用非对称把“会话密钥”安全地送过去，之后用对称加密传数据。**

## 三、证书里有什么（容易记错）

- 域名、有效期、签发者（CA）、**公钥**、CA 的签名。
- **证书里没有私钥。** 私钥只在服务器自己手里，从不外发。
- 服务器发的是**证书链**：站点证书 + 中间 CA；根 CA 在系统/浏览器信任库里，不用发。

**验证顺序：** 用中间 CA 的公钥验站点证书 → 用根 CA 的公钥验中间 CA → 根 CA 在信任库 → 可信。

## 四、TLS 1.2 握手七步（英文 → 中文 → 作用）

| 步 | 英文 | 中文 | 作用 |
|---|---|---|---|
| 1 | Client Hello | 客户端问候 | 报版本、加密套件、**第 1 随机数**、SNI（明文域名） |
| 2 | Server Hello | 服务端问候 | 选定版本与套件、**第 2 随机数** |
| 3 | Certificate | 证书 | 服务器把证书链发过来 |
| 4 | Server Key Exchange | 服务端密钥交换 | 用 ECDHE 时发参数 + 签名（RSA 密钥交换时没有这步） |
| 5 | Server Hello Done | 服务端问候结束 | 表示“我这边 hello 阶段说完了” |
| 6 | Client Key Exchange | 客户端密钥交换 | 客户端算出 **pre-master secret**，用服务器公钥加密后发过去 |
| 6 | Change Cipher Spec | 切换加密规格 | 通知“下一条开始用协商好的密钥” |
| 6 | Encrypted Handshake Message | 加密握手消息 | 客户端发 Finished，验证握手没被篡改 |
| 7 | Encrypted Handshake Message | 加密握手消息 | 服务器也发 Finished，之后进入 **Application Data** |

💬 **记法**：Hello 交换随机数 → 证书验身份 → 换密钥 → 两边各发一次 Finished → 开始传数据。

## 五、三个随机数与会话密钥（纠正一个常见说法）

- 第 1 随机数（client random）、第 2 随机数（server random）明文传输。
- 第 3 个不是“随机数”，是 **pre-master secret**：客户端生成，用服务器公钥加密后发过去。
- 两边用 `pre-master + client random + server random` 算出 **master secret**，再派生出会话密钥。
- 所以：**随机数防重放，pre-master 负责密钥材料，会话密钥只用于当前会话。**

## 六、TLS 1.3 的不同（知道即可）

- 1-RTT 握手：Client Hello 里直接带 `key_share`，少一个来回。
- 服务器证书在 TLS 1.3 里是加密的（1.2 是明文）。
- 不再需要 Change Cipher Spec（为兼容保留）。

## 七、抓包看什么

- 过滤器 `tls`，找 `Client Hello`。
- 展开 `Extension: server_name`：**明文域名**，这就是 SNI 泄露。
- 握手之后协议列变成 `Application Data`，内容看不见。
- 证书在 `Certificate` 包里，能看到域名、有效期、签发者。

## 八、四个容易错的点

1. **证书不含私钥**，只含公钥。
2. `Change Cipher Spec` 不是加密本身，是“切密钥”的通知。
3. `Finished`（Encrypted Handshake Message）是校验握手完整性，不是传数据。
4. `Server Key Exchange` 不是每轮都有，取决于密钥交换算法。

## 九、总结

1. TLS 用非对称换密钥、用对称传数据，保证保密、完整、认证。
2. 证书只含公钥，私钥留在服务器；证书链一级级验到根 CA。
3. TLS 1.2 握手：Hello → 证书 → 换密钥 → Finished → 应用数据。
4. 会话密钥 = pre-master + 两个随机数派生，只用于当前会话。
5. 抓包能看到 server_name 明文，之后全是 Application Data。

## 十、学习作用

- 能看懂 Wireshark 里 TLS 握手的每一步在做什么。
- 能说清证书链怎么验、为什么中间人没有私钥就签不出来。
- 能解释“为什么 HTTPS 抓包看不到密码”。

## 十一、关联

- [27-哈希与密码存储](27-哈希与密码存储.md)
- [26-第三周复盘与总结](26-第三周复盘与总结.md)
- [24-一次网页访问的抓包分析报告](24-一次网页访问的抓包分析报告.md)

![TLS 手写笔记](images/28-tls-hand.jpg)
