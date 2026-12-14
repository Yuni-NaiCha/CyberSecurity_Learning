# 62-MySQL 基础：数据库、SQL 与服务操作

> 学习目标：先分清 DB / DBMS / SQL，再会启动、登录、建库建表、查看结构。
> 平台以 Ubuntu 22.04 为主；Windows 命令只作对照。

---

## 一、数据库是什么

**数据库（Database, DB）：**

```
按一定结构组织和存储数据的仓库。
```

**数据库管理系统（DBMS）：**

```
管理数据库的软件系统；
数据库通过 DBMS 创建、访问和操作。
```

**SQL：**

```
Structured Query Language，结构化查询语言；
用来和数据库通信的语言。
```

**关系：**

```
DBMS 管理 DB；
SQL 是操作 DB 的语言；
用户通过 SQL 让 DBMS 对 DB 增删改查。
```

**注意：**

- DB 是数据集合，不是“容器”本身。
- DBMS 才是管理软件；不要把“数据库”和“数据库管理系统”混成一个词。
- SQL 是语言，不是软件；MySQL 是 DBMS，不是 SQL。

---

## 二、数据库存储数据的特点

```
1. 数据放在表中，表放在库中。
2. 一个库可以有多个表；同一库内表名唯一。
3. 表有列；列也叫字段。
4. 一行是一条记录。
5. 表结构定义字段名、类型、约束。
```

**可以借助编程类比理解：**

```
库 ≈ 项目/命名空间
表 ≈ 类
列/字段 ≈ 属性
行 ≈ 对象/一条记录
```

**但类比只是帮助理解，数据库还有主键、约束、索引、事务等自己的概念。**

---

## 三、MySQL 服务

### Windows

```powershell
net start mysql
net stop mysql
```

**服务名可能是 `mysql`，也可能是 `MySQL80`；以实际安装为准。**

### Linux（Ubuntu）

```bash
sudo systemctl status mysql
sudo systemctl start mysql
sudo systemctl stop mysql
```

**Ubuntu 服务名是 `mysql`，不是 `mysqld`。**

**检查状态更推荐：**

```bash
systemctl status mysql --no-pager
```

![实操：MySQL 服务 active (running)](images/62-mysql-terminal1.png)

---

## 四、登录与退出

### Windows

```powershell
mysql -u root -p
```

**退出：**

```sql
exit;
```

**或：**

```sql
quit;
```

### Linux

```bash
sudo mysql
```

![实操：登录后查询版本与数据库列表](images/62-mysql-terminal2.png)

**或走密码方式：**

```bash
mysql -u root -p
```

**退出同样是：**

```sql
exit;
```

**判断自己在哪：**

```
mysql>              在数据库客户端里；exit; 退出 MySQL
user@host:~$        在 Linux shell 里；exit 退出终端
```

**注意：**

- `exit;` 不是两行命令；分号是 SQL 语句结束符。
- `exit` 在普通 shell 里会退出终端，不要在没有进 MySQL 时随手输入。
- Windows 的 `mysql -u root -p` 在 Ubuntu 上可能因认证方式不同不直接适用；Ubuntu 先试 `sudo mysql`。

---

## 五、最常见命令

```sql
SHOW DATABASES;
```

**查看当前所有数据库。**

![实操：创建 practice 库并进入](images/62-mysql-terminal3.png)

```sql
USE practice;
```

**打开指定数据库。**

```sql
SHOW TABLES;
```

**查看当前库的所有表。**

![实操：建表后 SHOW TABLES 与 DESC](images/62-mysql-terminal5.png)

```sql
SHOW TABLES FROM practice;
```

**查看另一个库的表。**

```sql
CREATE TABLE users (
  id INT,
  name VARCHAR(20)
);
```

**创建表：列名 + 列类型，多列用逗号分隔。**

```sql
DESC users;
```

**查看表结构。**

---

## 六、一个最小实操

```sql
CREATE DATABASE practice;
USE practice;
CREATE TABLE users(id INT, name VARCHAR(20));
INSERT INTO users VALUES (1, 'yuni');
SELECT * FROM users;
```

**顺序：建库 → 进库 → 建表 → 插一条 → 查出来。**

![实操：建 users 表成功](images/62-mysql-terminal4.png)

![实操：插入一条并 SELECT 出来](images/62-mysql-terminal6.png)

---

## 七、平台对照

| 动作 | Windows | Ubuntu |
|---|---|---|
| 启动服务 | `net start mysql` | `sudo systemctl start mysql` |
| 停止服务 | `net stop mysql` | `sudo systemctl stop mysql` |
| 状态 | 服务管理器 / `sc query mysql` | `systemctl status mysql` |
| 登录 | `mysql -u root -p` | `sudo mysql` 或 `mysql -u root -p` |
| 退出客户端 | `exit;` | `exit;` |
| SQL 语句 | 一样 | 一样 |

---

## 八、学习作用

- 能分清 DB、DBMS、SQL 三个概念，不再混用。
- 能启动/停止/查看 MySQL 服务。
- 能登录、退出 MySQL 客户端。
- 能建库、建表、插入、查询、查看表结构。
- 能把 Windows 网课里的 `net` 命令翻译成 Ubuntu 的 `systemctl`。

---

## 九、关联

- [46-Linux命令-apt-yum-systemctl](46-Linux命令-apt-yum-systemctl.md)
- [52-Linux服务-nginx基础](52-Linux服务-nginx基础.md)
- [61-第6周复盘与总结](61-第6周复盘与总结.md)

---

## 十、手写原稿

![原稿第 1 页：数据库、DBMS、SQL 与存储特点](images/62-mysql-note1.jpg)

![原稿第 2 页：MySQL 启停、登录退出、常见命令](images/62-mysql-note2.jpg)
