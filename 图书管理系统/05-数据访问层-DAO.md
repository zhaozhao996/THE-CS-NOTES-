---
tags: [DAO, 数据访问, JDBC, CRUD]
created: 2026-06-22
---

# 📦 数据访问层 — DAO

DAO 层位于 `com.library.dao`，封装所有数据库 CRUD 操作，使用原生 JDBC（无 ORM 框架）。每个 DAO 类遵循统一模式，内部包含 `mapRow()` 私有方法将 ResultSet 转为实体对象。

---

## 一、BookDAO.java — 图书数据访问

路径：`src/main/java/com/library/dao/BookDAO.java`

### 方法一览

| 方法 | 返回值 | SQL 操作 | 说明 |
|------|--------|----------|------|
| `addBook(Book)` | boolean | INSERT | 添加图书 |
| `updateBook(Book)` | boolean | UPDATE | 修改图书信息 |
| `deleteBook(int)` | boolean | DELETE | 按 ID 删除 |
| `findBookById(int)` | Book | SELECT…WHERE | 按 ID 查单本 |
| `findBooksByPage(int,int)` | List\<Book\> | SELECT…LIMIT | 分页查询 |
| `countBooks()` | int | COUNT | 统计总数 |
| `searchBooksByName(String)` | List\<Book\> | LIKE 书名 | 书名模糊搜索 |
| `searchBooksByAuthor(String)` | List\<Book\> | LIKE 作者 | 作者模糊搜索 |
| `searchBooksByCategory(String)` | List\<Book\> | = 分类 | 精确分类筛选 |
| `searchBooks(String)` | List\<Book\> | LIKE 书名 OR 作者 | 综合搜索 |
| `findHotBooks(int)` | List\<Book\> | ORDER BY total_borrows DESC | 热门排行 |
| `findAllCategories()` | List\<String\> | SELECT DISTINCT | 获取所有分类 |

### 统一编码模式

每个公开方法都遵循相同的 try-catch-finally 结构：

```java
public Xxx method(...) {
    String sql = "SELECT ... FROM book WHERE ...";
    Connection conn = null;
    PreparedStatement pstmt = null;
    ResultSet rs = null;

    try {
        conn = DBUtil.getConnection();
        pstmt = conn.prepareStatement(sql);
        pstmt.setXxx(1, param);           // 参数绑定（防 SQL 注入）
        rs = pstmt.executeQuery();

        while (rs.next()) {
            list.add(mapRow(rs));         // 结果映射
        }
        return list;
    } catch (SQLException e) {
        e.printStackTrace();              // 异常打印
    } finally {
        DBUtil.closeAll(conn, pstmt, rs); // 资源释放
    }
    return emptyResult;
}
```

### 分页查询原理

```java
// 第 pageNum 页，LIMIT offset, pageSize
pstmt.setInt(1, (pageNum - 1) * pageSize);  // offset = 跳过前面页
pstmt.setInt(2, pageSize);                  // 每页条数
```

### mapRow — ResultSet 映射

```java
private Book mapRow(ResultSet rs) throws SQLException {
    Book book = new Book();
    book.setBookId(rs.getInt("book_id"));
    book.setName(rs.getString("name"));
    // ... 逐字段 setter
    return book;
}
```

> **设计评价**：手动映射虽然繁琐但直观清晰。MyBatis/Hibernate 等 ORM 框架可以自动完成这一步。

---

## 二、ReaderDAO.java — 读者数据访问

路径：`src/main/java/com/library/dao/ReaderDAO.java`

### 方法一览

| 方法 | 返回值 | 说明 |
|------|--------|------|
| `register(Reader)` | boolean | 注册新读者 |
| `login(username, password)` | Reader/null | 登录验证（含 status=1 检查） |
| `findByUsername(String)` | Reader/null | 按用户名查（注册查重） |
| `findById(int)` | Reader/null | 按 ID 查 |
| `updateReader(Reader)` | boolean | 修改个人信息 |
| `updatePassword(int, String)` | boolean | 修改密码 |
| `findAll()` | List\<Reader\> | 查询全部读者 |

### 登录 SQL 的细节

```sql
SELECT * FROM reader
WHERE username = ? AND password = ? AND status = 1
```

- 同时校验用户名、密码、**账户状态**三个条件
- 冻结账户（status=0）无法登录，前端提示"账户已被冻结"

---

## 三、BorrowRecordDAO.java — 借阅记录数据访问

路径：`src/main/java/com/library/dao/BorrowRecordDAO.java`

### 方法一览

| 方法 | 返回值 | 说明 |
|------|--------|------|
| `findByReaderId(int)` | List\<BorrowRecord\> | 查某读者的全部借阅记录（LEFT JOIN book） |
| `findAll()` | List\<BorrowRecord\> | 查全部记录（LEFT JOIN book + reader） |
| `findById(int)` | BorrowRecord | 查单条记录（LEFT JOIN book） |
| `countActiveBorrows(int)` | int | 统计某读者的活跃借阅数（status=0,2） |
| `countOverdueBorrows(int)` | int | 统计某读者的逾期未还数 |
| `addRecord(conn, bookId, readerId) | boolean | **事务内**添加借阅记录 |
| `updateReturn(conn, recordId, status) | boolean | **事务内**更新归还状态 |
| `countAll()` | int | 统计记录总数 |

### 关键设计：事务方法接受 Connection 参数

```java
// 注意：conn 由外部传入，不由方法内部获取！
public boolean addRecord(Connection conn, int bookId, int readerId) throws SQLException
public boolean updateReturn(Connection conn, int recordId, int status) throws SQLException
```

这两个方法**不自己获取连接**，而是接受外部传入的 Connection。这是因为：

- 借书/还书是多步数据库操作，必须放在**同一个事务**中
- 事务由 `BorrowService` 统一管理（`setAutoCommit(false)` → 多步操作 → `commit()`/`rollback()`）
- DAO 方法只是事务中的一个"动作"，连接由外层 Service 控制
- 方法内只关闭自己的 PreparedStatement，**不关闭 Connection**

### 联表查询

```sql
-- 个人借阅：LEFT JOIN 图书表获取书名
SELECT r.*, b.name AS book_name
FROM borrow_record r
LEFT JOIN book b ON r.book_id = b.book_id
WHERE r.reader_id = ?

-- 全部记录：LEFT JOIN 两表获取书名+读者名
SELECT r.*, b.name AS book_name, rd.real_name AS reader_name
FROM borrow_record r
LEFT JOIN book b ON r.book_id = b.book_id
LEFT JOIN reader rd ON r.reader_id = rd.reader_id
```

### mapRow 中的安全填充

```java
try {
    record.setBookName(rs.getString("book_name"));
} catch (SQLException ignored) {}
try {
    record.setReaderName(rs.getString("reader_name"));
} catch (SQLException ignored) {}
```

如果 SQL 中没有 `book_name` / `reader_name` 列，`rs.getString()` 会抛异常，用 try-catch 静默跳过——这样同一个 `mapRow` 方法可以兼容单表查询和联表查询。

---

⬅ [[04-工具类-Util]] | ➡ [[06-业务逻辑层-Service]]