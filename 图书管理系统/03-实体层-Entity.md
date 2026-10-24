---
tags: [Entity, 实体类, POJO, JavaBean]
created: 2026-06-22
---

# 🏷️ 实体层 — Entity

实体层位于 `com.library.entity` 包，包含三个 POJO 类，与数据库三张表一一对应。每个类都是纯数据载体，仅包含字段 + 构造器 + Getter/Setter，无业务逻辑。

---

## 一、Book.java — 图书实体

路径：`src/main/java/com/library/entity/Book.java`

### 字段映射

| Java 字段 | 类型 | 对应数据库列 | 说明 |
|-----------|------|-------------|------|
| `bookId` | int | book_id | 图书编号 |
| `name` | String | name | 书名 |
| `author` | String | author | 作者 |
| `category` | String | category | 分类 |
| `stock` | int | stock | 库存数量 |
| `location` | String | location | 存放位置 |
| `publishDate` | java.sql.Date | publish_date | 出版日期 |
| `totalBorrows` | int | total_borrows | 累计借阅次数 |

### 两个构造器

```java
public Book() {}  // 无参构造（DAO 的 mapRow 使用）

public Book(String name, String author, String category, int stock,
            String location, Date publishDate)  // 添加图书时使用
```

### 设计要点

- 日期类型使用 `java.sql.Date`（与 JDBC 一致），而非 `java.util.Date`
- `bookId` 和 `totalBorrows` 由数据库管理，不在构造器中设置
- 纯 POJO，不含任何注解或业务逻辑

---

## 二、Reader.java — 读者实体

路径：`src/main/java/com/library/entity/Reader.java`

### 字段映射

| Java 字段 | 类型 | 对应数据库列 | 说明 |
|-----------|------|-------------|------|
| `readerId` | int | reader_id | 读者编号 |
| `username` | String | username | 登录用户名 |
| `password` | String | password | 密码（明文） |
| `realName` | String | real_name | 真实姓名 |
| `phone` | String | phone | 联系电话 |
| `email` | String | email | 电子邮箱 |
| `registerDate` | java.sql.Timestamp | register_date | 注册时间 |
| `status` | int | status | 1=正常, 0=冻结 |

### 两个构造器

```java
public Reader() {}  // 无参（DAO 用）

public Reader(String username, String password, String realName,
              String phone, String email)  // 注册用（不含自动生成字段）
```

### 设计要点

- `registerDate` 用 `Timestamp` 类型（包含日期+时间）
- `status` 用 int 而非 boolean，方便后续扩展更多状态
- 密码明文存储——**生产环境必须改为加密存储**

---

## 三、BorrowRecord.java — 借阅记录实体

路径：`src/main/java/com/library/entity/BorrowRecord.java`

### 字段映射

| Java 字段 | 类型 | 对应数据库列 | 说明 |
|-----------|------|-------------|------|
| `recordId` | int | record_id | 记录编号 |
| `bookId` | int | book_id | 图书编号 |
| `readerId` | int | reader_id | 读者编号 |
| `borrowDate` | java.sql.Timestamp | borrow_date | 借书日期 |
| `dueDate` | java.sql.Timestamp | due_date | 应还日期 |
| `returnDate` | java.sql.Timestamp | return_date | 实际归还日期 |
| `status` | int | status | 0=借出中, 1=已归还, 2=逾期 |
| `remark` | String | remark | 备注 |

### 联表辅助字段

```java
private String bookName;     // 不属于 borrow_record 表，联表查询时填充
private String readerName;   // 不属于 borrow_record 表，联表查询时填充
```

这是 DAO 层做 LEFT JOIN 查询时用来携带冗余信息的"扩展字段"，**不属于 borrow_record 表**。在 `BorrowRecordDAO.mapRow()` 中用 try-catch 做安全填充：

```java
try {
    record.setBookName(rs.getString("book_name"));
} catch (SQLException ignored) {}
```

这样单表查询时列不存在也不会报错。

---

## 实体层设计总结

| 特点 | 说明 |
|------|------|
| **贫血模型** | 只有数据 + getter/setter，无行为方法 |
| **POJO** | 无框架依赖，无注解 |
| **类型对应** | Date → java.sql.Date, Datetime → Timestamp |
| **扩展字段** | BorrowRecord 有联表冗余字段，通过 try-catch 安全填充 |

---

⬅ [[02-数据库设计]] | ➡ [[04-工具类-Util]]