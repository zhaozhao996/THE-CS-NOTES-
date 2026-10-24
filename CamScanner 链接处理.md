# CamScanner 链接处理

## 原始链接

```
https://www.camscanner.com/s/MHgxMTg3N2ViOGM%3D/F0A8DDCN?pid=dsa&style=1&t=1781879910&share_page_style=0&pic_share_template=2&app_id=CS_01&app_version=6.93.5
```

## 问题

CamScanner 分享链接无法被直接抓取，原因：

1. **JavaScript SPA** — 页面是 Vue/Vite 构建的单页应用，文档图片通过 JS 动态加载，直接 HTTP 请求只能拿到空白壳
2. **API 防护** — CamScanner 的 API（`api-cs.intsig.net`）返回 406，需要官方 App/浏览器认证
3. **需要浏览器渲染** — 必须用真实的浏览器环境才能加载文档内容

## 解决方案

| 方法        | 操作                                  |
| --------- | ----------------------------------- |
| 📱 截图     | 在手机上打开链接，截图后发给我，可识别图片中的文字           |
| 📄 导出 PDF | 在 CamScanner App 中将文档导出为 PDF，直接发送文件 |
| 💾 下载图片   | 将扫描件保存为 JPG/PNG，直接发送文件              |
| 📝 复制文字   | 如果 CamScanner 已 OCR 识别，直接复制文字粘贴     |

## 相关技能

- [[document-skills-pdf]] — 处理 PDF 文件
- [[document-skills-docx]] — 处理 Word 文件
- [[document-skills-pptx]] — 处理 PPT 文件
- [[firecrawl-parse]] — 解析本地文件（PDF/DOCX/XLSX 等），转为 Markdown
