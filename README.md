# AI 智能书源自动生成器

**Multi-Agent · 长链推理 · Legado 兼容**

输入任意小说网站 URL，AI 自动分析网页结构，30 秒内生成可直接导入 [Legado](https://github.com/gedoor/legado) 的书源 JSON。

## 核心架构

采用 **4 Agent 协作 + Orchestrator 编排** 架构：

```
URL 输入
  → Agent 1: WebScout      (网页侦察 · Playwright 驱动)
  → Agent 2: DOMAnalyzer   (结构分析 · 长链推理核心)
  → Agent 3: RuleGen       (规则生成 · CSS/XPath/正则映射)
  → Agent 4: Validator     (自动验证 · 端到端实测评分)
  → 输出书源 JSON
```

### 长链推理（Agent 2）

DOMAnalyzer 对网页 DOM 树执行多步骤推理：
- **搜索页**：输入框 → form 结构 → 结果列表容器 → 单条结果元素 → 子字段
- **详情页**：书名 → 作者 → 封面 → 目录列表 → 章节链接
- **正文页**：正文容器 → 标题 → 翻页逻辑 → 广告清洗
- **干扰排除**：自动过滤导航栏、侧边栏、广告区、评论区、推荐列表

### Agent 协作机制

- Agent 间通过结构化 JSON Schema 传递数据，避免 token 浪费
- Validator 失败时自动回退至 DOMAnalyzer 触发修正推理（最多 3 轮）
- Orchestrator 管理状态机，支持单步重试和全链重跑

## 快速开始

```bash
# 运行
node main.js "https://目标小说网站.com"

# 或使用 Python 版
python main.py "https://目标小说网站.com"
```

## 输出示例

```json
{
  "sourceName": "AI生成-5747",
  "sourceGroup": "AI 自动生成",
  "ruleSearch": { ... },
  "ruleBookInfo": { ... },
  "ruleToc": { ... },
  "ruleContent": { ... }
}
```

完整兼容 Legado 书源规范，可直接导入使用。

## 项目结构

```
book_source_generator/
├── main.js          # Node.js 主程序（推荐）
├── main.py          # Python 版
└── README.md
```

## License

MIT
