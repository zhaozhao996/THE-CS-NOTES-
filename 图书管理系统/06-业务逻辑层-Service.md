---
tags: [Service, 业务逻辑, 事务, 借阅]
created: 2026-06-22
---

# ⚙️ 业务逻辑层 — Service

Service 层位于 `com.library.service`，目前只有一个 `BorrowService`，负责借书/还书的**核心业务逻辑**和**事务控制**。它是全项目最复杂的类。

---

## BorrowService.java — 借阅业务服务

路径：`src/main/java/com/library/service/BorrowService.java`

### 依赖

```java
private BookDAO bookDAO = new BookDAO();
private BorrowRecordDAO recordDAO = new BorrowRecordDAO();
```

不依赖 DBUtil（连接由自己管理），直接注入 DAO 实例（未使用依赖注入框架）。

---

## 方法一：borrowBook — 借书（核心方法）

签名：`public String borrowBook(int bookId, int readerId)`

返回值：`null` = 成功，非 null = 失败原因

### 完整流程图

```
借书请求
  │
  ├─ ① 检查库存 ──→ 库存不足 ──→ "库存不足，无法借阅"
  ├─ ② 检查借阅数量 ──→ ≥5本 ──→ "已达到借阅上限"
  ├─ ③ 检查逾期未还 ──→ 有逾期 ──→ "存在逾期未还图书"
  │
  ▼ 全部通过
  conn.setAutoCommit(false)  ← 关闭自动提交，开始事务
  │
  ├─ ④ UPDATE book SET stock = stock - 1  ──→ 失败 → rollback
  ├─ ⑤ INSERT INTO borrow_record            ──→ 失败 → rollback
  ├─ ⑥ UPDATE book SET total_borrows + 1
  │
  ▼ 全部成功
  conn.commit()
  return null  // 借书成功
```

### 三步事务操作

```sql
-- 操作1：扣库存（带乐观锁条件 stock > 0）
UPDATE book SET stock = stock - 1 WHERE book_id = ? AND stock > 0

-- 操作2：插入借阅记录（应还日期 = 当前日期 + 30天）
INSERT INTO borrow_record(...) VALUES(?, ?, NOW(), DATE_ADD(NOW(), INTERVAL 30 DAY), 0)

-- 操作3：更新累计借阅次数
UPDATE book SET total_borrows = total_borrows + 1 WHERE book_id = ?
```

### 事务控制代码

```java
conn.setAutoCommit(false);  // 开启事务

// 操作1...
if (rows1 == 0) {
    conn.rollback();        // 回滚
    return "扣减库存失败";
}

// 操作2...
if (rows2 == 0) {
    conn.rollback();        // 回滚
    return "生成借阅记录失败";
}

// 操作3...
conn.commit();              // 全部成功，提交
```

### 三条业务规则

| 规则 | 检查 SQL | 限制 |
|------|----------|------|
| 库存充足 | `SELECT stock FROM book WHERE book_id = ?` | stock > 0 |
| 借阅上限 | `SELECT COUNT(*) FROM borrow_record WHERE reader_id=? AND status IN (0,2)` | < 5本 |
| 无逾期 | `SELECT COUNT(*) FROM borrow_record WHERE reader_id=? AND due_date < NOW() AND status=0` | = 0 |

> **设计意图**：先做轻量查询校验，全部通过后再操作数据——减少不必要的数据库写入和回滚。但校验和事务操作之间有时间窗口，高并发下存在竞态条件。生产环境应加行级锁（`SELECT ... FOR UPDATE`）或使用数据库唯一约束。

---

## 方法二：returnBook — 还书

签名：`public String returnBook(int recordId)`

### 流程

```
还书请求
  │
  ├─ 查询借阅记录（获取 book_id, due_date, 当前 status）
  ├─ status == 1? ──→ "该书已归还，无需重复操作"
  │
  ▼
  判断是否逾期：
    now > due_date  →  newStatus = 2（逾期归还），计算逾期天数
    now ≤ due_date  →  newStatus = 1（正常归还）
  │
  ▼
  conn.setAutoCommit(false)
  ├─ 更新 borrow_record：return_date = NOW(), status = newStatus
  ├─ 恢复库存：UPDATE book SET stock = stock + 1
  ▼
  conn.commit()
```

### 逾期判定

```java
java.sql.Timestamp now = new java.sql.Timestamp(System.currentTimeMillis());
int newStatus = now.after(dueDate) ? 2 : 1;  // 2=逾期, 1=正常
if (newStatus == 2) {
    diffDays = (now.getTime() - dueDate.getTime()) / (1000 * 60 * 60 * 24);
}
```

### 返回值示例

| 情况 | 返回值 |
|------|--------|
| 正常归还 | `"还书成功！"` |
| 逾期归还 | `"还书成功！已逾期 5 天"` |
| 重复归还 | `"该书已归还，无需重复操作"` |
| 记录不存在 | `"借阅记录不存在"` |
| 异常 | `"还书失败：..."` |

---

## 异常处理的完整性

```java
catch (SQLException e) {
    e.printStackTrace();
    try {
        if (conn != null) conn.rollback();   // 确保异常时回滚
    } catch (SQLException ex) {
        ex.printStackTrace();
    }
    return "系统异常，...";
} finally {
    DBUtil.closeAll(conn, pstmt, rs);  // 确保连接释放
}
```

三层保障：正常路径 commit → 异常路径 rollback → finally 关闭连接。无论代码走哪条路径，连接都不会泄露。

---

⬅ [[05-数据访问层-DAO]] | ➡ [[07-控制层-Servlet]]