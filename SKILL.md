---
name: doc-to-agent-md
description: |
  多格式资料统一转换工具 — 将 PDF、TXT、EPUB、Word (.docx)、PowerPoint (.pptx)、
  Excel (.xlsx)、HTML、CSV、JSON、XML、图片（OCR）、音频（转录）、ZIP 压缩包、
  扫描件 PDF 等任意格式资料，转换为 AI Agent 可直接读取的 Markdown 文本。
  两条管道：MarkItDown（快速管道，秒级）和 Docling（精度管道，深度学习布局分析）。
  触发词：转换资料、资料转markdown、文档转换、PDF转文本、EPUB提取、
  TXT编码处理、扫描件OCR、文档预处理、AI可读格式、markdown转换。
  替代旧 markdown-converter skill，统一所有文档→Markdown 转换需求。
---

# 多格式资料统一转换工具

将任意格式资料转换为 AI Agent 可直接消费的 Markdown 文本。**两条管道，智能选择。**

---

## 管道对比

| 维度 | MarkItDown（快速管道） | Docling（精度管道） |
|------|----------------------|-------------------|
| **速度** | 极快（<1秒/页） | 较慢（~3秒/页 CPU） |
| **简单PDF** | ✅ 很好 | ✅ 很好 |
| **复杂表格** | ❌ 不可靠 | ✅ 优秀（嵌套表头） |
| **多栏布局** | ❌ 混乱 | ✅ 准确 |
| **扫描件OCR** | ❌ 几乎空白 | ✅ 可读 |
| **数学公式** | ❌ 丢失 | ⚠️ OCR识别 |
| **EPUB** | ✅ 支持 | ❌ 不支持 |
| **TXT** | ✅ 支持 | ✅ 支持 |
| **Word/PPT/Excel** | ✅ 很好 | ✅ 支持 |
| **安装大小** | ~80 MB | ~2.4 GB |
| **GPU需求** | 无 | 无（CPU可用） |

---

## 快速使用

### MarkItDown 快速管道（推荐首选）

```bash
# 单文件转换
uvx markitdown 文件.pdf -o 输出.md

# 批量转换整个目录
for f in *.pdf *.docx *.epub *.txt; do
  uvx markitdown "$f" -o "${f%.*}.md"
done

# 从标准输入（用于管道）
cat 文件.txt | uvx markitdown -x .txt -o 输出.md

# EPUB 提取
uvx markitdown 书籍.epub -o 书籍.md

# YouTube 字幕提取
uvx markitdown "https://www.youtube.com/watch?v=xxxxx" -o 字幕.md
```

**MarkItDown 完整选项参考：**

| 选项 | 说明 |
|------|------|
| `-o OUTPUT` | 输出文件路径 |
| `-x EXTENSION` | 提示文件扩展名（stdin 必用） |
| `-m MIME_TYPE` | 提示 MIME 类型 |
| `-c CHARSET` | 提示编码（如 `-c gb2312`） |
| `-d` | 启用 Azure Document Intelligence（高质量OCR） |
| `-e ENDPOINT` | Azure Document Intelligence 端点 |
| `--use-plugins` | 启用第三方插件 |
| `--list-plugins` | 列出已安装插件 |

### Docling 精度管道（复杂PDF专用）

```bash
# 基础转换
uvx docling 复杂表格文档.pdf

# 使用 VLM 增强（扫描件/复杂图表）
uvx docling --pipeline vlm --vlm-model granite_docling 扫描件.pdf

# 批量转换
uvx docling *.pdf
```

---

## 智能路由决策树

当用户要求转换文件时，按以下逻辑选择管道：

```
文件格式是 EPUB/TXT?
  ├── 是 → MarkItDown（Docling 不支持 EPUB）
  └── 否 →

文件格式是 DOCX/PPTX/XLSX?
  ├── 是 → MarkItDown（Office 格式 MarkItDown 最快最好）
  └── 否 →

文件格式是 PDF?
  ├── 纯文本/简单数字PDF → MarkItDown（秒级完成）
  ├── 有明显表格结构 → Docling
  ├── 扫描件（不可选文本）→ Docling（自动OCR）
  ├── 多栏学术/公文布局 → Docling
  └── 不确定 → MarkItDown 先试，质量差则回退 Docling

文件是 ZIP 压缩包?
  └── MarkItDown（自动遍历内部文件）
```

---

## TXT 文件特殊处理

TXT 文件直接用 MarkItDown 即可，但需注意编码问题：

```bash
# 自动检测编码并转换（MarkItDown 内置处理）
uvx markitdown 文件.txt -o 文件.md

# 如果遇到乱码，指定编码
uvx markitdown -c gb2312 中文文件.txt -o 中文文件.md
uvx markitdown -c utf-8 文件.txt -o 文件.md
```

常见编码问题：
- 中文 TXT 常为 **GB2312/GBK** 编码 → 使用 `-c gb2312`
- 英文 TXT 常为 **UTF-8** → 无需指定
- 日文 TXT 常为 **Shift-JIS** → 使用 `-c shift_jis`

---

## 完整格式支持矩阵

| 格式 | MarkItDown | Docling | 最佳选择 |
|------|-----------|---------|---------|
| PDF（纯文本） | ✅ 极快 | ✅ 可用 | **MarkItDown** |
| PDF（有表格） | ⚠️ 不准 | ✅ 精准 | **Docling** |
| PDF（扫描件） | ❌ 空白 | ✅ OCR | **Docling** |
| PDF（多栏） | ❌ 混乱 | ✅ 准确 | **Docling** |
| EPUB | ✅ | ❌ | **MarkItDown** |
| TXT | ✅ | ✅ | **MarkItDown** |
| DOCX | ✅ | ✅ | **MarkItDown** |
| PPTX | ✅ | ✅ | **MarkItDown** |
| XLSX | ✅ | ✅ | **MarkItDown** |
| HTML | ✅ | ✅ | **MarkItDown** |
| CSV/JSON/XML | ✅ | ❌ | **MarkItDown** |
| 图片 (OCR) | ⚠️ 需LLM | ✅ VLM | **Docling** |
| 音频 (转录) | ✅ | ✅ | 看需求 |
| ZIP | ✅ | ❌ | **MarkItDown** |
| YouTube URL | ✅ | ❌ | **MarkItDown** |

---

## 进阶用法

### 1. 批量处理管道线

```bash
# 两层管道：MarkItDown 先跑，失败的用 Docling 回退
# 第一步：MarkItDown 全量处理
mkdir -p output_md
for f in *.pdf; do
  uvx markitdown "$f" -o "output_md/${f%.pdf}.md" 2>/dev/null
done

# 第二步：检查质量，对表格缺失的用 Docling 重跑
# 检查标准：输出中是否有 |---|---| 的 Markdown 表格语法
for f in output_md/*.md; do
  if ! grep -q '|---' "$f"; then
    original_pdf="${f#output_md/}"
    original_pdf="${original_pdf%.md}.pdf"
    echo "表格缺失，回退 Docling: $original_pdf"
    uvx docling "$original_pdf" --output output_md/
  fi
done
```

### 2. EPUB 完整提取（含图片）

```bash
# MarkItDown 支持 EPUB，自动处理嵌入图片
uvx markitdown 书籍.epub -o 书籍.md

# 如果需要提取图片到独立目录
uvx markitdown 书籍.epub --use-plugins -o 书籍.md
```

### 3. 扫描件高质量 OCR

```bash
# Docling VLM 管道（需要更多时间，但质量最高）
uvx docling --pipeline vlm --vlm-model granite_docling 扫描书籍.pdf

# 或使用 MarkItDown + Azure Document Intelligence（需要Azure账号）
uvx markitdown -d -e "https://your-resource.cognitiveservices.azure.com/" 扫描件.pdf -o 扫描件.md
```

---

## 输出质量检查清单

转换后应检查以下方面（Agent 消费体验的关键）：

- [ ] **标题层级** — 有 `# ## ###` 结构
- [ ] **表格** — 有 `|---|---|` Markdown 表格
- [ ] **列表** — 有序/无序列表保留
- [ ] **链接** — URL 保留为 `[text](url)`
- [ ] **代码块** — 有 ` ``` ` 包裹
- [ ] **段落** — 无混乱拼接（多栏PDF常见问题）
- [ ] **编码** — 中文无乱码

---

## 故障排查

| 问题 | 原因 | 解决 |
|------|------|------|
| `uvx: command not found` | 未安装 uv | `pip install uv` 或 `pip install markitdown` |
| MarkItDown 转换结果无表格 | PDF复杂表格 | 回退到 Docling |
| MarkItDown 转换结果空白 | 扫描件PDF | 回退到 Docling |
| 中文乱码 | 编码不匹配 | 用 `-c gb2312` 或 `-c gbk` |
| Docling 安装失败 | PyTorch依赖大 | `pip install docling`（需要2.4GB空间） |
| `docling: command not found` | PATH问题 | 用 `python -m docling` 或完整路径 |

---

## 注意事项

- MarkItDown 通过 `uvx` 零安装运行，首次使用会自动缓存依赖
- Docling 需要 `pip install docling`（约2.4GB），安装后可全局使用
- Windows 下路径使用正斜杠 `/` 或双反斜杠 `\\`
- 大文件（>100MB PDF）建议用 MarkItDown 先试，Docling 处理大文件较慢
- EPUB 只能用 MarkItDown，Docling 不支持 EPUB 格式
