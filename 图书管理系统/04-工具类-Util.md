---
tags: [Util, 数据库连接, 过滤器, 编码]
created: 2026-06-22
---

# 🔧 工具类 — Util

工具层位于 `com.library.util`，包含两个类：数据库连接池工具和编码过滤器。

---

## 一、DBUtil.java — 数据库工具类

路径：`src/main/java/com/library/util/DBUtil.java`

### 核心职责

1. 加载数据库配置
2. 获取数据库连接
3. 统一关闭资源（防止连接泄露）
4. H2 模式自动建表

### 静态初始化块

```java
static {
    InputStream is = DBUtil.class.getClassLoader()
            .getResourceAsStream("db.properties");
    Properties props = new Properties();
    props.load(is);

    driver = props.getProperty("db.driver");
    url = props.getProperty("db.url");
    username = props.getProperty("db.username");
    password = props.getProperty("db.password");

    Class.forName(driver);  // 加载 JDBC 驱动

    if (driver.contains("h2")) {
        initH2Database();   // H2 模式下自动建表
    }
}
```

**设计要点**：
- 四个连接参数（driver/url/username/password）存为静态变量，全局复用
- `Class.forName(driver)` 显式加载驱动——这是 JDBC 4.0 之前的标准做法
- **自动识别 H2**：如果驱动名包含 `h2`，自动执行建表 + 插入测试数据

### H2 自动初始化 (`initH2Database`)

流程：
1. **建表**：`CREATE TABLE IF NOT EXISTS`（幂等，重复执行安全）
2. **检查**：`SELECT COUNT(*) FROM book`，如果已有数据则跳过
3. **插数据**：插入 15 本图书 + 4 个读者 + 5 条借阅记录

> 这意味着使用 H2 时**完全不需要手动执行 SQL**——启动即用。

### getConnection — 获取连接

```java
public static Connection getConnection() throws SQLException {
    return DriverManager.getConnection(url, username, password);
}
```

每次调用创建一个新连接。**注意**：未使用连接池（如 HikariCP/Druid），高并发场景下建议改造。

### closeAll — 资源关闭（三个重载）

```java
// 三参数版本：关闭 Connection + PreparedStatement + ResultSet
public static void closeAll(Connection conn, PreparedStatement pstmt, ResultSet rs)

// 两参数版本：关闭 Connection + PreparedStatement
public static void closeAll(Connection conn, PreparedStatement pstmt)
```

每个参数都独立 try-catch，确保**一个关闭失败不影响其他资源的关闭**：

```java
if (rs != null) {
    try { rs.close(); } catch (SQLException e) { e.printStackTrace(); }
}
if (pstmt != null) {
    try { pstmt.close(); } catch (SQLException e) { e.printStackTrace(); }
}
if (conn != null) {
    try { conn.close(); } catch (SQLException e) { e.printStackTrace(); }
}
```

**调用惯例**：在所有 DAO 方法的 `finally` 块中调用 `DBUtil.closeAll(conn, pstmt, rs)`。

---

## 二、EncodingFilter.java — 全局编码过滤器

路径：`src/main/java/com/library/util/EncodingFilter.java`

### 注解配置

```java
@WebFilter("/*")               // 拦截所有请求
public class EncodingFilter implements Filter {
```

### doFilter 核心逻辑

```java
public void doFilter(ServletRequest request, ServletResponse response,
                     FilterChain chain) throws IOException, ServletException {
    request.setCharacterEncoding("UTF-8");      // 请求 → UTF-8
    response.setCharacterEncoding("UTF-8");     // 响应 → UTF-8
    response.setContentType("text/html;charset=UTF-8");
    chain.doFilter(request, response);          // 放行给下一个过滤器/Servlet
}
```

### 为什么需要这个过滤器

| 乱码场景 | 原因 | Filter 解决 |
|----------|------|------------|
| 表单提交中文变乱码 | `request.getParameter` 默认用 ISO-8859-1 解码 | `request.setCharacterEncoding("UTF-8")` |
| 页面显示中文乱码 | 响应未声明编码 | `response.setContentType("text/html;charset=UTF-8")` |

### 配置方式：双重保障

1. **注解** `@WebFilter("/*")` — Servlet 3.0+ 自动注册
2. **web.xml** 中也配置了 `<filter>` 和 `<filter-mapping>` — 兼容性保障

---

⬅ [[03-实体层-Entity]] | ➡ [[05-数据访问层-DAO]]
