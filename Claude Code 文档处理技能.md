# Claude Code 文档处理技能

> 更新时间：2026-06-30

## 四大文档技能（document-skills 插件）

来自 `document-skills@anthropic-agent-skills` 插件。

### 📄 PDF — `document-skills:pdf`

处理 PDF 文件的所有操作：

| 功能 | 说明 |
|---|---|
| 读取/提取文本 | 从 PDF 中提取文字内容 |
| 提取表格 | 识别并提取 PDF 中的表格数据 |
| 合并 PDF | 多个 PDF 合并为一个 |
| 拆分 PDF | 一个 PDF 拆分为多个 |
| 旋转页面 | 调整页面方向 |
| 添加水印 | 给 PDF 添加文字/图片水印 |
| 创建 PDF | 从零生成 PDF 文件 |
| 填写表单 | 填写 PDF 表单字段 |
| 加密/解密 | PDF 密码保护或解除 |
| 提取图片 | 从 PDF 中导出图片 |
| OCR | 扫描件文字识别，使其可搜索 |

### 📊 PPT — `document-skills:pptx`

处理 PowerPoint 文件（`.pptx`）：

| 功能 | 说明 |
|---|---|
| 创建幻灯片 | 从零制作演示文稿 |
| 读取/解析 | 提取 PPT 中的文本内容 |
| 编辑修改 | 修改已有演示文稿 |
| 合并/拆分 | 合并多个 PPT 或拆分幻灯片 |
| 模板处理 | 使用和编辑幻灯片模板 |
| 备注/批注 | 处理演讲者备注和批注 |

### 📝 Word — `document-skills:docx`

处理 Word 文档（`.docx`）：

| 功能 | 说明 |
|---|---|
| 创建文档 | 从零生成 Word 文档 |
| 读取内容 | 提取文档中的文字 |
| 编辑修改 | 修改已有文档 |
| 格式化 | 目录、标题、页码、页眉页脚 |
| 图片处理 | 插入、替换文档中的图片 |
| 查找替换 | 批量查找和替换文本 |
| 修订/批注 | 处理修订记录和批注 |

### 📈 Excel — `document-skills:xlsx`

处理表格文件（`.xlsx`, `.xlsm`, `.csv`, `.tsv`）：

| 功能 | 说明 |
|---|---|
| 读取数据 | 打开和读取表格内容 |
| 创建表格 | 从零生成电子表格 |
| 公式计算 | 添加和计算公式 |
| 格式化 | 单元格样式、条件格式 |
| 图表 | 创建数据图表 |
| 数据清洗 | 清理混乱的表格数据 |
| 格式转换 | 在 CSV/TSV/XLSX 之间转换 |

---

## Firecrawl 本地文件解析

### 🔄 `firecrawl-parse`

不依赖浏览器的本地文件解析，支持格式：

- **PDF** — 便携式文档
- **DOCX / DOC** — Word 文档
- **ODT / RTF** — 开放文档格式
- **XLSX / XLS** — Excel 表格
- **HTML** — 网页文件

**特点**：将文件转为干净的 Markdown，支持 AI 摘要和基于内容的问答。

---

## 触发方式

在对话中直接提到文件名或路径即可自动触发对应技能，例如：

- 「帮我读一下这个 PDF」→ 触发 `document-skills:pdf`
- 「把这个做成 PPT」→ 触发 `document-skills:pptx`
- 「编辑这个 Word 文档」→ 触发 `document-skills:docx`
- 「分析这个 Excel 表格」→ 触发 `document-skills:xlsx`
- 「解析这个文件」→ 触发 `firecrawl-parse`

---

## 相关笔记

- [[CamScanner 链接处理]] — CamScanner 分享链接无法直接抓取的解决方案
