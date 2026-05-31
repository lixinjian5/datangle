# datangle

> 丢数据进来，干净图表出去。AI 驱动的数据整理技能。

**datangle** = data + untangle（解开数据乱麻）。一个 Claude Code 技能，帮你自动识别、清洗、可视化和分析任何数据。

## 能做什么

- **全格式吃入** — CSV、Excel、JSON、Markdown 表格、粘贴文本、截图、PDF
- **自动识别** — 数据类型、列名、编码，自动清洗
- **智能推荐** — 根据数据结构推荐最佳呈现方式（表格/柱状图/饼图/折线图/热力图）
- **深度分析** — 统计摘要、分组对比、相关性、排名
- **完全可复现** — 每个输出都对应一个 Python 脚本，可重新运行

## 安装

```bash
# 1. 克隆仓库
git clone https://github.com/YOUR_USERNAME/datangle.git

# 2. 安装到 Claude Code
cp datangle.md ~/.claude/skills/datangle.md
```

## 用法

在 Claude Code 中调用：

```
/datangle

然后拖入或粘贴你的数据文件。我给你一份分析报告。
```

### 快捷指令

| 你说 | 它做 |
|------|------|
| `quick` | 跳过推荐，自动选最佳格式 |
| `table only` | 只出表格 |
| `chart only` | 只出图表 |
| `analyze` | 直接进入分析阶段 |
| `all` | 全部生成 |

## 示例

```
用户: /datangle [sales_2024.csv]

datangle:
  Detected: CSV, 150行 × 6列
  Columns: [日期, 地区, 产品, 销量, 单价, 总额]

  推荐呈现:
  [1] 汇总表格 — 按地区汇总销量
  [2] 柱状图   — 各地区销量对比 ★推荐
  [3] 折线图   — 月度趋势

  需要我做统计分析吗？

用户: 2，然后分析一下

datangle:
  → 生成 process_data.py
  → 运行 → 输出 chart_bar.png + stats_summary.txt
  ✅ 完成
```

## 依赖

生成的脚本会自动安装所需 Python 包：
```
pandas openpyxl matplotlib pillow pytesseract pdfplumber plotly seaborn numpy
```

## 许可

MIT
