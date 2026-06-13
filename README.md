# Amazon Market Research Skill v3.0

亚马逊跨境选品市场调研与竞品分析 **AI Agent 通用模板**，适用于任何品类，兼容 WorkBuddy / Codex / Gemini / Claude / Cursor 等主流 AI 平台。

## 特性

- 🎯 **一站式调研** — 输入产品信息，输出 23 章完整市场调研报告
- 🌐 **跨平台兼容** — 不依赖特定 AI 平台的工具/API
- 📊 **OALUR 数据校准** — 支持导入鸥鹭等付费工具导出数据，准确率可达 90%+
- 🎨 **双格式输出** — 暗色交互式 HTML（深度版）+ 白色 A4 打印报告（领导版）
- 📈 **Chart.js 交互图表** — 8+ 个动态图表（趋势、分布、对比、瀑布）
- 🔍 **专利/商标排查** — USPTO + Google Patents 免费侵权检索
- 🔄 **VOC 痛点映射** — 4 种分析模式 + 差评 → 品牌机会完整映射
- 💰 **FBA 利润精算** — 三情景模型 + 6 个月现金流预测 + PPC 广告策略

## 目录结构

```
amazon-market-research/
├── SKILL.md                        # 核心技能文件（AI 加载入口）
├── README.md                       # 本文件
├── references/                     # 参考规范
│   ├── report-specification.md     # 深度版 HTML 输出规范
│   ├── executive-report-specification.md  # 领导版 HTML 输出规范
│   ├── analysis-patterns.md        # 四种分析模式模板
│   └── universal-prompt-template.md # 通用提示词模板
└── assets/
    └── dark_report_template.html   # 暗色主题 HTML 模板（122KB）
```

## 快速使用

### WorkBuddy / CodeBuddy
> 直接加载 SKILL.md，说 `帮我做 {产品名} 的亚马逊市场调研`

### Claude / Gemini / Codex
> 将 SKILL.md + references/ 上传为知识库或 Custom Instructions

### Cursor / Windsurf
> 将整个目录放入 `.cursor/rules/` 或项目根目录

### 所有 AI 平台
> 把 SKILL.md 内容复制到 System Prompt 或作为附件上传，说 `做调研`

## 数据精度

| 用户提供 | 精度 | 来源 |
|----------|------|------|
| 仅产品名称 | 30% | Google 公开数据 + BSR 估算 |
| + 产品规格/出厂价 | 50% | 免费关键词工具交叉验证 |
| + 鸥鹭/OALUR 导出 CSV | **90%** | 亚马逊真实搜索量 + 销量 + CPC |
| + Brand Registry ABA 数据 | **95%** | Amazon 官方数据 |

## 更新日志

- **v3.0** (2026-06-13): 新增价格推导方法论、专利/商标排查、用户数据输入智能检测、HTML 生成检查清单、dark_report_template 资产
- **v2.0** (2026-06-13): 双输出系统、23 章结构、硬性规则、Go/No-Go 评分卡
- **v1.0** (2026-06-12): 初始版本，暗色 Chart.js 报告

## 许可证

MIT
