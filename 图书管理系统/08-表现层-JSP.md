---
tags: [JSP, 前端, 页面, 表现层]
created: 2026-06-22
---

# 🎨 表现层 — JSP

表现层位于 `src/main/webapp/`，共 8 个 JSP 页面。使用 JSTL + EL 表达式 + Scriptlet 混合方式。

---

## 技术组成

| 技术 | 用途 |
|------|------|
| JSTL Core `<c:>` | 条件判断、循环遍历 |
| JSTL Fmt `<fmt:>` | 日期格式化 |
| EL `${}` | 读取 request/session 属性 |
| Scriptlet `<% %>` | Java 代码片段（admin.jsp 较重） |
| CSS3 | 渐变背景、阴影、hover 动效 |
| JavaScript | 表单前端校验 |

---

## 一、login.jsp — 登录页

路径：`/login.jsp`

### 视觉设计
- 紫色渐变背景 `linear-gradient(135deg, #667eea, #764ba2)`
- 白色圆角卡片居中
- 焦点输入框有发光边框效果

### 前端校验（JS）
```javascript
if (u === "") { alert("请输入用户名！"); return false; }
if (p === "") { alert("请输入密码！"); return false; }
```

### 错误/消息展示
```jsp
<% if (request.getAttribute("error") != null) { %>
    <div class="error-msg">⚠ <%= request.getAttribute("error") %></div>
<% } %>
```
- `error` — 红色背景，来自 LoginServlet 的登录失败提示
- `message` — 绿色背景，来自 RegisterServlet 的"注册成功"提示

---

## 二、register.jsp — 注册页

路径：`/register.jsp`

### 视觉设计
- 绿色系渐变背景
- 必填字段标注红色 `*`
- 表单字段：用户名、密码、确认密码、真实姓名、手机号、邮箱

### 前端校验（JS）
```javascript
if (u.length < 4) { alert("用户名至少4位！"); return false; }
if (p.length < 6) { alert("密码至少6位！"); return false; }
if (p !== cp) { alert("两次输入的密码不一致！"); return false; }
if (rn === "") { alert("请输入真实姓名！"); return false; }
```

> **双重校验**：前端 JS 校验用户体验好（即时反馈），后端 RegisterServlet 再校验一次（安全性）。

---

## 三、bookList.jsp — 图书列表页（系统主页）

路径：`/bookList.jsp`

最复杂的 JSP，是系统的主操作界面。

### 页面布局

```
┌──────────────────────────────────────────────────────────────────┐
│       导航栏： Logo │ 用户名 │ 我的借阅 │ 退出登录              │
├────────────────────┬─────────────────────────────────────────────┤
│  侧边栏            │  主内容区                                    │
│                    │                                              │
│  📂 图书分类       │  ┌──────────┬──────────┬──────────┐        │
│    · 全部          │  │ 总数 12  │ 可借 8   │ 共 2 页  │        │
│    · 计算机        │  └──────────┴──────────┴──────────┘        │
│    · 文学          │                                              │
│    · ...           │  🔍 搜索框：输入书名或作者搜索...           │
│                    │                                              │
│  🔥 热门推荐       │  图书列表                                    │
│    · 三体          │  ┌──┬────────┬────────┬──────┬──┬──┬────┐  │
│    · ...           │  │ID│ 书名   │ 作者   │ 分类 │库│位│操作│  │
│                    │  ├──┼────────┼────────┼──────┼──┼──┼────┤  │
│                    │  │ 1│ 三体   │ 刘慈欣 │ 文学 │5 │A1│借阅│  │
│                    │  │ 2│ ...    │ ...    │ ...  │有│B2│借阅│  │
│                    │  └──┴────────┴────────┴──────┴──┴──┴────┘  │
│                    │                                              │
│                    │             ◀  第 1 / 2 页  ▶               │
└────────────────────┴─────────────────────────────────────────────┘
```

### 关键 JSTL 逻辑

**库存颜色**：
```jsp
<c:when test="${book.stock > 0}">
    <span class="stock-high">${book.stock}</span>    <!-- 绿色 -->
</c:when>
<c:otherwise>
    <span class="stock-zero">${book.stock}</span>    <!-- 红色 -->
</c:otherwise>
```

**借阅按钮状态机**：
```jsp
<c:choose>
    <c:when test="${not empty sessionScope.readerId}">    <!-- 已登录 -->
        <c:choose>
            <c:when test="${book.stock > 0}">              <!-- 有库存 -->
                <a href="BorrowServlet?bookId=...">借阅</a>
            </c:when>
            <c:otherwise>                                   <!-- 无库存 -->
                <span>已无库存</span>
            </c:otherwise>
        </c:choose>
    </c:when>
    <c:otherwise>                                           <!-- 未登录 -->
        <a href="login.jsp">登录后借阅</a>
    </c:otherwise>
</c:choose>
```

**管理员入口**：
```jsp
<c:if test="${sessionScope.username == 'admin'}">
    <a href="admin.jsp">⚙ 管理后台</a>
</c:if>
```

---

## 四、myBorrows.jsp — 个人借阅页

路径：`/myBorrows.jsp`

### 状态标签

| status | 标签 | 颜色 |
|--------|------|------|
| 0 | 借出中 | 蓝色 |
| 1 | 已归还 | 绿色 |
| 2 | 逾期归还 | 橙色 |

### 日期格式化
```jsp
<fmt:formatDate value="${r.borrowDate}" pattern="yyyy-MM-dd HH:mm"/>
```

### 还书按钮逻辑
- status=0（借出中）→ 绿色"还书"按钮（确认弹窗）
- status=2（逾期）→ 橙色"归还（逾期）"按钮（确认弹窗）
- status=1（已还）→ 灰色禁用"已还"

---

## 五、borrowSuccess.jsp — 借书成功页

路径：`/borrowSuccess.jsp`

- ✅ 图标 + 绿色渐变背景
- 显示成功消息："借书成功！请在30天内归还。"
- 两个按钮：「继续借书」→ BookListServlet、「查看我的借阅」→ MyBorrowsServlet

---

## 六、returnResult.jsp — 还书结果页

路径：`/returnResult.jsp`

**自适应逻辑**（用 JSP Scriptlet 判断）：

```jsp
<%
    String message = (String) request.getAttribute("message");
    boolean isSuccess = message != null && message.contains("成功");
%>
```

| 条件 | 图标 | 标题 | 背景色 |
|------|------|------|--------|
| 包含"成功" | ✅ | 还书完成 | 蓝色渐变 |
| 否则 | ❌ | 操作失败 | 红色渐变 |

---

## 七、error.jsp — 错误提示页

路径：`/error.jsp`

- ⚠️ 图标 + 红色渐变背景
- 显示 `request.getAttribute("error")` 的内容
- 两个按钮：「返回上一页」`javascript:history.back()`、「返回首页」→ BookListServlet

**触发场景**：
1. Servlet 主动 `forward` 到 `error.jsp`（借书失败、还书失败、参数错误）
2. web.xml 配置的 404/500 错误自动跳转

---

## 八、admin.jsp — 管理后台

路径：`/admin.jsp`

### 权限校验（JSP 端）

```jsp
<%
    String username = (String) session.getAttribute("username");
    if (username == null || !"admin".equals(username)) {
        response.sendRedirect("login.jsp");
        return;
    }
%>
```

**问题**：权限校验只在 JSP 中做，`BookManageServlet` 中没有校验——知道 URL 的人可以直接调用接口。应该改为在 Servlet 中校验。

### 三个 Tab 页

```
┌──────────┬──────────┬──────────┐
│ ➕ 添加  │ ✏ 管理  │ 📋 记录 │
├──────────┴──────────┴──────────┤
│  当前 Tab 内容                  │
└────────────────────────────────┘
```

用纯 JavaScript 实现 Tab 切换：
```javascript
function switchTab(name) {
    document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
    document.getElementById('tab-' + name).classList.add('active');
}
```

### Tab 1 — 添加图书

表单提交到 `BookManageServlet?action=add`，包含书名、作者、分类、库存、位置、出版日期。

### Tab 2 — 图书管理

- 展示所有图书列表（每行有编辑/删除按钮）
- 点击"编辑" → JavaScript `fillEdit()` 填充编辑表单 → 滚动到编辑区域
- 点击"删除" → JavaScript `confirm()` 确认 → GET 请求 `BookManageServlet?action=delete&bookId=X`

### Tab 3 — 借阅记录

展示全部借阅记录表格，联表显示书名和读者名。

### 数据加载方式（特殊）

与 bookList.jsp 不同，admin.jsp 在**页面顶部用 Scriptlet 直接调用 DAO**：

```jsp
<%
    BookDAO bookDAO = new BookDAO();
    BorrowRecordDAO recordDAO = new BorrowRecordDAO();
    List<Book> allBooks = bookDAO.findBooksByPage(1, 100);
    List<BorrowRecord> allRecords = recordDAO.findAll();
    // ...
%>
```

> **设计问题**：JSP 中直接调用 DAO 违反了 MVC 分层原则。更好的做法是管理员也有专门的 AdminServlet，由 Servlet 查数据后 forward 到 admin.jsp。但作为学习项目，这种写法能减少一个 Servlet 类。

---

## 前端设计亮点

1. **全响应式**：使用 `flexbox` + `max-width` 做适配
2. **色彩分区**：登录紫色 / 注册绿色 / 错误红色 / 成功蓝色 / 管理后台黑色——用户通过颜色就能感知当前所在的功能区
3. **库存状态可视化**：有库存绿色加粗、无库存红色加粗、灰色禁用按钮
4. **操作确认**：还书、删除都加了 JavaScript `confirm()` 弹窗

---

⬅ [[07-控制层-Servlet]] | ➡ [[09-启动入口-Main]]