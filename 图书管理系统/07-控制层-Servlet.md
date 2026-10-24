---
tags: [Servlet, 控制器, 请求处理]
created: 2026-06-22
---

# 🎮 控制层 — Servlet

控制层位于 `com.library.servlet`，共 9 个 Servlet，全部使用 `@WebServlet` 注解注册，处理所有 HTTP 请求。

---

## 通用模式

每个 Servlet 都遵循相同的结构：

```java
@WebServlet("/XxxServlet")
public class XxxServlet extends HttpServlet {
    private XxxDAO xxxDAO = new XxxDAO();

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) { ... }

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) {
        doGet(req, resp);  // POST 委托给 GET
    }
}
```

- 使用 `request.getRequestDispatcher("xxx.jsp").forward()` 做服务端转发
- 使用 `response.sendRedirect("XxxServlet")` 做客户端重定向
- 错误信息统一放入 `request.setAttribute("error", msg)`，由 JSP 渲染

---

## 一、LoginServlet — 登录

路径：`/LoginServlet`

```
POST username, password
  │
  ├─ 空值检查 → "用户名和密码不能为空"
  ├─ readerDAO.login(username, password) → 查数据库
  │    ├─ 找到 → Session 存入 readerId/username/realName → redirect BookListServlet
  │    └─ null → "用户名或密码错误，或账户已被冻结"
```

**Session 属性**：

| Key | 类型 | 用途 |
|-----|------|------|
| `readerId` | Integer | 标识登录用户身份 |
| `username` | String | 判断是否为 admin |
| `realName` | String | 页面展示用户名 |

---

## 二、RegisterServlet — 注册

路径：`/RegisterServlet`

校验链（逐级验证，任一失败即返回注册页）：

```
① 用户名非空 → ② 密码 ≥ 6位 → ③ 两次密码一致 → ④ 真实姓名非空 → ⑤ 用户名不重复
```

- 通过后调用 `readerDAO.register(reader)` 插入数据库
- 成功：`"注册成功！请使用新账号登录。"` → 跳转登录页

---

## 三、BookListServlet — 图书列表（主页）

路径：`/BookListServlet`

```java
int pageNum = 解析 page 参数（默认第1页）
List<Book> bookList = bookDAO.findBooksByPage(pageNum, 10);  // 每页10条
int totalCount = bookDAO.countBooks();
int totalPages = ceil(totalCount / 10.0);

// 额外加载：分类列表 + 热门Top5
List<String> categories = bookDAO.findAllCategories();
List<Book> hotBooks = bookDAO.findHotBooks(5);
```

传到 JSP 的属性：

| 属性名 | 类型 | 用途 |
|--------|------|------|
| `bookList` | List\<Book\> | 当前页图书 |
| `currentPage` | int | 当前页码 |
| `totalPages` | int | 总页数 |
| `totalCount` | int | 总图书数 |
| `categories` | List\<String\> | 侧边栏分类列表 |
| `hotBooks` | List\<Book\> | 热门图书 Top5 |

---

## 四、SearchServlet — 图书搜索

路径：`/SearchServlet`

搜索优先级：

```
1. category 参数非空 → searchBooksByCategory(category)    精确分类筛选
2. keyword 参数非空  → searchBooks(keyword)               书名+作者模糊
3. 都为空             → redirect 到 BookListServlet       显示全部
```

结果复用 `bookList.jsp` 展示（设置 `searchType` 和 `resultCount` 属性）。

---

## 五、BorrowServlet — 借书

路径：`/BorrowServlet`

```
GET bookId → 检查登录状态 → 调用 borrowService.borrowBook(bookId, readerId)
  ├─ 返回 null → borrowSuccess.jsp
  └─ 返回错误消息 → error.jsp
```

必须注册后才能借书（`readerId == null` 则跳转登录页）。

---

## 六、ReturnServlet — 还书

路径：`/ReturnServlet`

```
GET recordId → 检查登录 → 调用 borrowService.returnBook(recordId)
  → returnResult.jsp（根据结果消息自适应显示成功/失败样式）
```

---

## 七、MyBorrowsServlet — 个人借阅记录

路径：`/MyBorrowsServlet`

```
检查登录 → recordDAO.findByReaderId(readerId) → myBorrows.jsp
```

展示当前读者的全部借阅历史（含书名联表信息）。

---

## 八、BookManageServlet — 图书管理（管理员）

路径：`/BookManageServlet`

统一入口，根据 `action` 参数分派：

```java
if ("add".equals(action))      → addBook()
else if ("update".equals(action)) → updateBook()
else if ("delete".equals(action)) → deleteBook()
```

| action | 说明 |
|--------|------|
| `add` | 接收表单参数 → 构建 Book 对象 → `bookDAO.addBook()` |
| `update` | 先 `findBookById` 获取现有数据 → 用表单参数覆盖 → `bookDAO.updateBook()` |
| `delete` | `bookDAO.deleteBook(id)`，失败原因是外键约束（有借阅记录） |

**注意**：这个 Servlet 没有做管理员权限校验！它的 URL 是公开的，只是 `admin.jsp` 中校验了 `username == "admin"` 才渲染管理界面。应该在 Servlet 中也加 Session 校验。

---

## 九、LogoutServlet — 退出登录

路径：`/LogoutServlet`

```java
HttpSession session = request.getSession(false);  // 不创建新 session
if (session != null) {
    session.invalidate();  // 销毁 session
}
response.sendRedirect("login.jsp");
```

---

## 请求流转全景图

```
login.jsp ──POST──► LoginServlet ──redirect──► BookListServlet ──forward──► bookList.jsp
                       │                            ▲
register.jsp ──POST──► RegisterServlet               │
                       │                            │
            ┌──────────┼────────────┬───────────────┤
            ▼          ▼            ▼               │
        BorrowServlet  ReturnServlet  SearchServlet  │
            │          │            │               │
            ▼          ▼            ▼               │
    borrowSuccess  returnResult  bookList.jsp        │
            │          │                            │
            └──────────┴────────────────────────────┘
```

---

⬅ [[06-业务逻辑层-Service]] | ➡ [[08-表现层-JSP]]