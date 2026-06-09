# doc-to-agent-md

> **Document to Agent-Readable Markdown** — 多格式资料统一转换，一条命令即可将任意格式资料转为 AI Agent 可消费的 Markdown。
>
> One command to convert any format into Markdown that AI agents can read.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform: Cross-platform](https://img.shields.io/badge/Platform-Win%20%7C%20Mac%20%7C%20Linux-brightgreen.svg)]()

---

## 中文

### 这是什么？

`doc-to-agent-md` 是一个 WorkBuddy / Claude Code Skill，将 **任意格式的文档资料** 统一转换为 AI Agent 可直接消费的 Markdown 文本。集成了两条互补管道：

| 管道 | 引擎 | 特点 |
|------|------|------|
| 🚀 **快速管道** | [MarkItDown](https://github.com/microsoft/markitdown) (微软, 108K+ ⭐) | 极速（<1秒/页），轻量（~80MB），零安装（`uvx`） |
| 🎯 **精度管道** | [Docling](https://github.com/docling-project/docling) (IBM, 61K+ ⭐) | 深度学习布局分析，完美处理复杂表格/多栏/扫描件 |

### 覆盖的格式

| 格式 | 快速管道 | 精度管道 | 说明 |
|------|:--------:|:--------:|------|
| 📄 PDF（纯文本） | ✅ | ✅ | 快速管道首选 |
| 📊 PDF（有表格） | ⚠️ | ✅ | 精度管道推荐 |
| 📑 PDF（扫描件） | ❌ | ✅ | 精度管道内置 OCR |
| 📐 PDF（多栏） | ❌ | ✅ | 精度管道精确还原 |
| 📚 EPUB | ✅ | ❌ | 仅快速管道支持 |
| 📝 TXT | ✅ | ✅ | 自动处理 GB2312/UTF-8 编码 |
| 📃 DOCX / PPTX / XLSX | ✅ | ✅ | Office 三件套 |
| 🌐 HTML | ✅ | ✅ | 网页内容提取 |
| 📋 CSV / JSON / XML | ✅ | ❌ | 结构化数据 |
| 🎵 音频（转录） | ✅ | ✅ | 语音转文字 |
| 🖼️ 图片（OCR） | ⚠️ | ✅ | 精度管道 VLM 增强 |
| 📦 ZIP 压缩包 | ✅ | ❌ | 自动遍历内部文件 |
| ▶️ YouTube URL | ✅ | ❌ | 字幕提取 |

### 安装

将此 skill 放入 WorkBuddy 的 skills 目录即可：

```
~/.workbuddy/skills/doc-to-agent-md/
  ├── SKILL.md    ← Skill 定义文件
  └── README.md   ← 本文件
```

无需额外安装依赖。MarkItDown 通过 `uvx` 零安装运行，Docling 在首次使用时自动提示安装。

### 使用示例

```bash
# 快速转换（PDF/EPUB/TXT/DOCX/... 全格式通用）
uvx markitdown 文件.pdf -o 输出.md

# 批量转换目录
for f in *.pdf *.docx *.epub *.txt; do
  uvx markitdown "$f" -o "${f%.*}.md"
done

# EPUB 提取
uvx markitdown 书籍.epub -o 书籍.md

# 中文 TXT 编码处理
uvx markitdown -c gb2312 中文文件.txt -o 中文文件.md

# 复杂 PDF（表格/多栏/扫描件）→ 精度管道
uvx docling 财务报告.pdf

# VLM 增强扫描件
uvx docling --pipeline vlm --vlm-model granite_docling 扫描件.pdf
```

### 智能路由逻辑

skill 会根据文件特征自动选择最优管道：

```
EPUB/TXT? → MarkItDown（Docling 不支持 EPUB）
DOCX/PPTX/XLSX? → MarkItDown（最快最好）
简单纯文本 PDF? → MarkItDown（秒级）
复杂表格/多栏/扫描件 PDF? → Docling（高精度）
不确定? → MarkItDown 先试, 质量不达标回退 Docling
```

### 常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| 中文乱码 | TXT 编码不匹配 | `-c gb2312` 或 `-c gbk` |
| 表格丢失 | PDF 复杂表格 | 回退到 `uvx docling` |
| 扫描件空白 | MarkItDown 无 OCR | `uvx docling --pipeline vlm` |
| `uvx` 不存在 | 未安装 uv | `pip install uv` |

---

## English

### What is this?

`doc-to-agent-md` is a WorkBuddy / Claude Code Skill that converts **any document format** into Markdown consumable by AI agents. It integrates two complementary pipelines:

| Pipeline | Engine | Highlights |
|----------|--------|------------|
| 🚀 **Fast Pipeline** | [MarkItDown](https://github.com/microsoft/markitdown) (Microsoft, 108K+ ⭐) | Blazing fast (<1s/page), lightweight (~80MB), zero-install via `uvx` |
| 🎯 **Precision Pipeline** | [Docling](https://github.com/docling-project/docling) (IBM, 61K+ ⭐) | Deep-learning layout analysis, perfect for complex tables/multi-column/scanned docs |

### Supported Formats

| Format | Fast | Precision | Notes |
|--------|:----:|:---------:|-------|
| 📄 PDF (text) | ✅ | ✅ | Fast pipeline preferred |
| 📊 PDF (tables) | ⚠️ | ✅ | Precision pipeline recommended |
| 📑 PDF (scanned) | ❌ | ✅ | Built-in OCR via Docling |
| 📐 PDF (multi-column) | ❌ | ✅ | Layout-aware extraction |
| 📚 EPUB | ✅ | ❌ | Fast pipeline only |
| 📝 TXT | ✅ | ✅ | Auto-detects GB2312/UTF-8 |
| 📃 DOCX / PPTX / XLSX | ✅ | ✅ | Office documents |
| 🌐 HTML | ✅ | ✅ | Web content extraction |
| 📋 CSV / JSON / XML | ✅ | ❌ | Structured data |
| 🎵 Audio (transcription) | ✅ | ✅ | Speech-to-text |
| 🖼️ Images (OCR) | ⚠️ | ✅ | VLM-enhanced via Docling |
| 📦 ZIP archives | ✅ | ❌ | Recursively processes contents |
| ▶️ YouTube URL | ✅ | ❌ | Subtitle extraction |

### Installation

Place this skill in your WorkBuddy skills directory:

```
~/.workbuddy/skills/doc-to-agent-md/
  ├── SKILL.md    ← Skill definition
  └── README.md   ← This file
```

No additional dependency installation needed. MarkItDown runs via `uvx` with zero setup. Docling will prompt for installation on first use.

### Usage Examples

```bash
# Quick convert (all formats: PDF/EPUB/TXT/DOCX/...)
uvx markitdown file.pdf -o output.md

# Batch convert a directory
for f in *.pdf *.docx *.epub *.txt; do
  uvx markitdown "$f" -o "${f%.*}.md"
done

# EPUB extraction
uvx markitdown book.epub -o book.md

# Chinese TXT encoding
uvx markitdown -c gb2312 chinese.txt -o chinese.md

# Complex PDF (tables/multi-column/scanned) → Precision pipeline
uvx docling financial_report.pdf

# VLM-enhanced scanned documents
uvx docling --pipeline vlm --vlm-model granite_docling scanned.pdf
```

### Smart Routing

The skill auto-selects the optimal pipeline:

```
EPUB/TXT? → MarkItDown (Docling doesn't support EPUB)
DOCX/PPTX/XLSX? → MarkItDown (fastest, best for Office)
Simple text PDF? → MarkItDown (sub-second)
Complex tables/multi-column/scanned PDF? → Docling (high precision)
Unknown? → Try MarkItDown first, fall back to Docling if quality is poor
```

### FAQ

| Problem | Cause | Solution |
|---------|-------|----------|
| Chinese garbled text | TXT encoding mismatch | `-c gb2312` or `-c gbk` |
| Missing tables | Complex PDF tables | Fall back to `uvx docling` |
| Scanned PDF blank | No OCR in MarkItDown | `uvx docling --pipeline vlm` |
| `uvx` not found | uv not installed | `pip install uv` |

---

## License

MIT

## Acknowledgments

- [Microsoft MarkItDown](https://github.com/microsoft/markitdown) — Fast multi-format conversion engine
- [IBM Docling](https://github.com/docling-project/docling) — Deep learning document understanding
