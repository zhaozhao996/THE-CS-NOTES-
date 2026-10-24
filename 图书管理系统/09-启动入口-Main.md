---
tags: [Main, 启动入口, 内嵌Tomcat]
created: 2026-06-22
---

# 🚀 启动入口 — Main.java

路径：`src/main/java/com/library/Main.java`

## 核心理念

传统 Java Web 项目需要先打 war 包，再部署到外部 Tomcat。本项目使用 **内嵌 Tomcat**（Embedded Tomcat），直接运行 `main()` 方法即可启动应用——类似 Spring Boot 的方式，但纯手写。

## 完整代码流程（6步）

```java
public static void main(String[] args) throws Exception {
    // ① 创建内嵌 Tomcat 实例
    Tomcat tomcat = new Tomcat();
    tomcat.setPort(8080);
    tomcat.getConnector();  // 创建默认 HTTP 连接器

    // ② 设置 webapp 目录
    String webappPath = new File("src/main/webapp").getAbsolutePath();
    StandardContext ctx = (StandardContext) tomcat.addWebapp("/library", webappPath);

    // ③ 关联编译产物 → WEB-INF/classes
    File classesDir = new File("target/classes");
    if (!classesDir.exists()) classesDir.mkdirs();
    WebResourceRoot resources = new StandardRoot(ctx);
    resources.addPreResources(new DirResourceSet(
            resources, "/WEB-INF/classes",
            classesDir.getAbsolutePath(), "/"));
    ctx.setResources(resources);

    // ④ 共享 ClassLoader（让 webapp 能访问 Maven 依赖）
    ctx.setParentClassLoader(Main.class.getClassLoader());

    // ⑤ 启动
    tomcat.start();
    System.out.println("图书管理系统启动成功！");

    // ⑥ 保持运行
    tomcat.getServer().await();
}
```

## 逐步详解

### ① 创建 Tomcat 实例

```java
Tomcat tomcat = new Tomcat();
tomcat.setPort(8080);         // 监听 8080 端口
tomcat.getConnector();        // 创建 HTTP/1.1 NIO 连接器
```

`getConnector()` 触发连接器的创建（懒初始化），如果不调用这一步，后续 `start()` 也会自动创建，但显式调用更可控。

### ② 挂载 Web 应用目录

```java
String webappPath = new File("src/main/webapp").getAbsolutePath();
StandardContext ctx = (StandardContext) tomcat.addWebapp("/library", webappPath);
```

- 上下文路径：`/library`，对应 URL `http://localhost:8080/library/`
- webapp 目录：`src/main/webapp/`（JSP、WEB-INF 所在）

`addWebapp` 返回 `Context` 接口，强转为 `StandardContext`（Tomcat 内部实现类）以便后续配置。

### ③ 关联编译产物（关键步骤）

```java
File classesDir = new File("target/classes");
if (!classesDir.exists()) classesDir.mkdirs();   // 首次运行自动创建目录

WebResourceRoot resources = new StandardRoot(ctx);
resources.addPreResources(new DirResourceSet(
        resources, "/WEB-INF/classes",
        classesDir.getAbsolutePath(), "/"));
ctx.setResources(resources);
```

**问题**：内嵌模式下，Tomcat 默认只在 `WEB-INF/classes` 下找 class 文件，但 Maven 编译产物在 `target/classes`。

**解决**：通过 `DirResourceSet` 将 `target/classes` 目录"挂载"到 `WEB-INF/classes` 路径下，Tomcat 就能找到 Servlet、DAO 等编译后的 class 文件。

```
物理路径：target/classes/com/library/...
虚拟路径：WEB-INF/classes/com/library/...
```

> **`preResources` vs `postResources`**：`addPreResources` 优先于 Tomcat 自身的资源加载，确保我们的 class 覆盖默认行为。

### ④ 共享 ClassLoader

```java
ctx.setParentClassLoader(Main.class.getClassLoader());
```

内嵌 Tomcat 默认有自己独立的 ClassLoader，不共享宿主应用的 ClassLoader。这一行将宿主 ClassLoader 设为父加载器，Tomcat 就能找到 Maven 引入的依赖 jar（JSTL、MySQL驱动等）。

**双亲委派模型**：

```
Bootstrap ClassLoader
    └── Platform ClassLoader (JDK9+)
        └── App ClassLoader (Main.class.getClassLoader())  ← 知道 Maven 依赖
            └── Tomcat WebappClassLoader                     ← 知道 WEB-INF/classes
```

### ⑤ 启动 + ⑥ 驻留

```java
tomcat.start();               // 启动服务器（非阻塞）
tomcat.getServer().await();   // 阻塞主线程，等待关闭信号
```

`start()` 是异步的，启动后立即返回。`await()` 让主线程进入等待状态，直到 Tomcat 收到 `stop()` 信号（Ctrl+C 或 kill）。

## 运行方式

```bash
# 方式1：直接用 Maven 插件运行
mvn compile exec:java

# 方式2：在 IDE 中右键运行 Main.main()
```

## 启动日志

```
[DBUtil] H2 数据库初始化完成，测试数据已插入。

========================================
  图书管理系统启动成功！
  地址: http://localhost:8080/library/login.jsp

  测试账号:
    读者   - zhangsan / 123456
    管理员 - admin    / admin
========================================
```

## 依赖关系

Main 需要以下 Maven 依赖才能运行：

```
tomcat-embed-core       → Tomcat, StandardContext, WebResourceRoot...
tomcat-embed-jasper     → JSP 编译支持
tomcat-jasper-el       → EL 表达式支持
```

这三个依赖在 pom.xml 中声明，Maven 会自动下载到本地仓库。

## 与传统部署的对比

| 对比维度 | 传统 war 部署 | 内嵌 Tomcat（本项目） |
|----------|-------------|---------------------|
| 部署方式 | 打包 war → 复制到 webapps | 运行 main 方法 |
| 启动速度 | 需要启动外部 Tomcat | 秒级启动 |
| 调试体验 | 需要远程调试配置 | 直接在 IDE 打断点 |
| 生产适用 | ✅ 成熟稳定 | ⚠️ 一般用 Spring Boot |
| 学习价值 | 理解 Web 容器原理 | 理解内嵌容器原理 |

---

⬅ [[08-表现层-JSP]] | 🏠 [[00-项目总览]]
