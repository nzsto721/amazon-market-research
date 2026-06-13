# HTML报告输出规范

## 总体要求

- 格式：单个HTML文件，所有CSS/JS内嵌
- 主题：暗色科技风（#080a0f背景 + 径向渐变光晕）
- 布局：按序号顺序输出，**禁止使用Tab/选项卡导航**
- 图表：Chart.js 4.x（CDN引入），至少8个交互图表
- 响应式：适配桌面(≥1200px)和移动端(<768px)
- 字体：Google Fonts（Outfit + Inter） + 系统字体栈
- 文件命名：`[产品型号]_Market_Research_Report.html`
- 高级CSS：毛玻璃(backdrop-filter)、渐变文字、脉冲动画、径向渐变背景

## 配色方案

```css
:root {
    --bg-color: #080a0f;
    --card-bg: rgba(18, 22, 30, 0.85);
    --card-border: rgba(56, 139, 253, 0.12);
    --primary: #58a6ff;
    --primary-glow: rgba(88, 166, 255, 0.35);
    --primary-dark: #1f6feb;
    --success: #3fb950;
    --warning: #d29922;
    --danger: #f85149;
    --info: #a371f7;
    --text-main: #e6edf3;
    --text-muted: #8b949e;
    --text-dim: #6e7681;
    --transition-smooth: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);

    /* Chart.js 配色 */
    --chart-1: #58a6ff;
    --chart-2: #3fb950;
    --chart-3: #d29922;
    --chart-4: #f85149;
    --chart-5: #bc8cff;
    --chart-6: #79c0ff;
    --chart-7: #56d364;
    --chart-8: #e3b341;
}

/* 全局背景光晕 */
body::before {
    content: '';
    position: fixed;
    top: 0; left: 0; right: 0; bottom: 0;
    background:
        radial-gradient(ellipse at 15% 20%, rgba(88, 166, 255, 0.04) 0%, transparent 50%),
        radial-gradient(ellipse at 85% 75%, rgba(63, 185, 80, 0.03) 0%, transparent 50%),
        radial-gradient(ellipse at 50% 50%, rgba(163, 113, 247, 0.02) 0%, transparent 60%);
    pointer-events: none;
    z-index: 0;
}
```

## HTML结构骨架

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>[产品型号] 亚马逊市场调研与竞品分析报告</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
    <style>
        /* 内嵌所有CSS */
    </style>
</head>
<body>
    <div class="container">
        <!-- 报告标题区 -->
        <div class="report-header">
            <h1>[产品型号] 亚马逊市场调研与竞品分析报告</h1>
            <p class="subtitle">报告日期：YYYY-MM-DD | 目标市场：Amazon US</p>
        </div>

        <!-- 目录 -->
        <div class="toc">
            <h2>目录</h2>
            <div class="toc-grid">
                <a href="#sec01" class="toc-item"><span class="toc-num">01</span> 产品基础信息</a>
                <a href="#sec02" class="toc-item"><span class="toc-num">02</span> 市场总览</a>
                <!-- ... 按序号列出所有章节 ... -->
            </div>
        </div>

        <!-- 正文：每个章节一个section -->
        <section id="sec01" class="section">
            <h2><span class="sec-num">01</span> 产品基础信息</h2>
            <!-- 章节内容 -->
        </section>

        <section id="sec02" class="section">
            <h2><span class="sec-num">02</span> 市场总览</h2>
            <!-- 章节内容 -->
        </section>

        <!-- ... 更多章节 ... -->
    </div>

    <script>
        /* 内嵌所有Chart.js初始化代码 */
    </script>
</body>
</html>
```

## CSS核心样式

```css
* { margin: 0; padding: 0; box-sizing: border-box; }
body {
    background-color: var(--bg-color);
    color: var(--text-main);
    font-family: 'Outfit', 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif;
    line-height: 1.7;
    overflow-x: hidden;
}
.container { max-width: 1400px; margin: 0 auto; padding: 0 2rem; position: relative; z-index: 1; }

/* 报告标题区 */
.hero-header {
    text-align: center;
    padding: 4rem 0 3rem;
    margin-bottom: 2rem;
    border-bottom: 1px solid rgba(230, 237, 253, 0.08);
    position: relative;
}
.hero-header::after {
    content: '';
    position: absolute;
    bottom: -1px;
    left: 50%;
    transform: translateX(-50%);
    width: 200px;
    height: 2px;
    background: linear-gradient(90deg, transparent, var(--primary), transparent);
}
.badge-pill {
    display: inline-flex; align-items: center; gap: 8px;
    background: linear-gradient(135deg, rgba(88, 166, 255, 0.1), rgba(31, 111, 235, 0.05));
    padding: 10px 24px; border-radius: 50px;
    border: 1px solid rgba(88, 166, 255, 0.25);
    font-size: 0.85rem; font-weight: 600; color: var(--primary);
    letter-spacing: 2px; text-transform: uppercase;
    margin-bottom: 1.5rem;
    box-shadow: 0 0 20px rgba(88, 166, 255, 0.1);
}
.badge-pill .dot {
    width: 8px; height: 8px;
    background: var(--success);
    border-radius: 50%;
    animation: pulse-dot 2s infinite;
}
@keyframes pulse-dot {
    0%, 100% { opacity: 1; box-shadow: 0 0 0 0 rgba(63, 185, 80, 0.4); }
    50% { opacity: 0.7; box-shadow: 0 0 0 8px rgba(63, 185, 80, 0); }
}
h1 {
    font-size: 3rem; font-weight: 700; letter-spacing: -1.5px;
    margin-bottom: 0.75rem;
    background: linear-gradient(135deg, #ffffff 20%, #a5cfff 60%, #58a6ff 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
}
.subtitle { font-size: 1.15rem; color: var(--text-muted); max-width: 800px; margin: 0 auto; line-height: 1.8; }
.product-meta {
    display: flex; justify-content: center; gap: 2rem;
    margin-top: 2rem; flex-wrap: wrap;
}
.meta-item {
    text-align: center; padding: 1rem 1.5rem;
    background: var(--card-bg); border: 1px solid var(--card-border);
    border-radius: 12px; min-width: 140px;
}
.meta-item .label { font-size: 0.75rem; color: var(--text-muted); text-transform: uppercase; letter-spacing: 1px; }
.meta-item .value { font-size: 1.3rem; font-weight: 700; color: #fff; }

/* 章节 */
.section-block { margin-bottom: 3rem; }
.section-title-main {
    font-size: 1.6rem; font-weight: 600;
    margin: 2.5rem 0 1.5rem;
    padding-left: 16px;
    border-left: 4px solid var(--primary);
    display: flex; align-items: center; gap: 12px;
}
.section-title-main .num {
    background: linear-gradient(135deg, var(--primary), var(--primary-dark));
    color: #fff;
    width: 36px; height: 36px;
    border-radius: 10px;
    display: flex; align-items: center; justify-content: center;
    font-size: 0.9rem; font-weight: 700;
    flex-shrink: 0;
}

/* 卡片 */
.card-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(380px, 1fr)); gap: 1.5rem; margin-bottom: 2rem; }
.card-grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); gap: 1.5rem; margin-bottom: 2rem; }
.card {
    background: var(--card-bg);
    border: 1px solid var(--card-border);
    border-radius: 16px;
    padding: 1.75rem;
    backdrop-filter: blur(12px);
    position: relative;
    overflow: hidden;
    transition: var(--transition-smooth);
}
.card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 3px;
    background: linear-gradient(90deg, var(--primary), var(--info), var(--success));
}

/* 表格 */
table { width: 100%; border-collapse: collapse; margin: 16px 0; font-size: 0.9em; }
th { background: var(--card-bg); color: var(--primary); padding: 12px 14px; text-align: left; border-bottom: 2px solid var(--card-border); font-weight: 600; }
td { padding: 10px 14px; border-bottom: 1px solid rgba(48, 54, 61, 0.5); }
tr:hover td { background: rgba(88, 166, 255, 0.04); }

/* 指标卡片 */
.metric-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 16px; margin: 16px 0; }
.metric-card {
    background: var(--card-bg); border-radius: 10px; padding: 20px;
    text-align: center; border: 1px solid var(--card-border);
}
.metric-value { font-size: 2em; font-weight: 800; color: var(--primary); }
.metric-label { font-size: 0.85em; color: var(--text-muted); margin-top: 4px; }

/* 图表容器 */
.chart-container {
    position: relative; width: 100%; max-width: 800px;
    margin: 20px auto; background: var(--card-bg);
    border-radius: 10px; padding: 20px; border: 1px solid var(--card-border);
}

/* 标签 */
.tag {
    display: inline-block; padding: 3px 12px; border-radius: 12px;
    font-size: 0.8em; font-weight: 600;
}
.tag-green { background: rgba(63,185,80,0.15); color: var(--success); }
.tag-red { background: rgba(248,81,73,0.15); color: var(--danger); }
.tag-yellow { background: rgba(210,153,34,0.15); color: var(--warning); }
.tag-blue { background: rgba(88,166,255,0.15); color: var(--primary); }
.tag-orange { background: rgba(210,153,34,0.15); color: var(--warning); }

/* SWOT四象限 */
.swot-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin: 16px 0; }
.swot-box { border-radius: 10px; padding: 20px; }
.swot-s { background: rgba(63,185,80,0.08); border: 1px solid rgba(63,185,80,0.3); }
.swot-w { background: rgba(248,81,73,0.08); border: 1px solid rgba(248,81,73,0.3); }
.swot-o { background: rgba(88,166,255,0.08); border: 1px solid rgba(88,166,255,0.3); }
.swot-t { background: rgba(210,153,34,0.08); border: 1px solid rgba(210,153,34,0.3); }

/* 时间线 */
.timeline { position: relative; padding-left: 30px; margin: 16px 0; }
.timeline::before {
    content: ''; position: absolute; left: 12px; top: 0; bottom: 0;
    width: 2px; background: var(--primary);
}
.timeline-item { margin-bottom: 20px; position: relative; }
.timeline-item::before {
    content: ''; position: absolute; left: -22px; top: 6px;
    width: 10px; height: 10px; border-radius: 50%;
    background: var(--primary); border: 2px solid var(--bg-color);
}

/* 结论评分盒子（Verdict） - 领导版用 */
.verdict {
    text-align: center; padding: 32px; margin: 24px 0;
    background: linear-gradient(135deg, rgba(24, 28, 40, 0.9), rgba(30, 40, 60, 0.9));
    border-radius: 16px; border: 1px solid var(--card-border);
    color: #fff;
}
.verdict .big-score { font-size: 52px; font-weight: 800; color: var(--success); letter-spacing: -2px; }
.verdict .score-label { font-size: 14px; color: var(--text-muted); margin-top: 4px; }
.verdict .sub-scores { display: flex; justify-content: center; gap: 36px; margin-top: 18px; }
.verdict .sub-score { text-align: center; }
.verdict .sub-score .num { font-size: 24px; font-weight: 700; }
.verdict .sub-score .lbl { font-size: 12px; color: var(--text-muted); }

/* 响应式 */
@media (max-width: 768px) {
    .container { padding: 12px; }
    .section-block { margin-bottom: 2rem; }
    .swot-grid { grid-template-columns: 1fr; }
    .card-grid { grid-template-columns: 1fr; }
    .metric-grid { grid-template-columns: repeat(2, 1fr); }
    h1 { font-size: 2rem; }
    .hero-header { padding: 2rem 0 1.5rem; }
}
```

## Chart.js配置模板

```javascript
// 通用Chart.js全局配置
Chart.defaults.color = '#8b949e';
Chart.defaults.borderColor = '#30363d';
Chart.defaults.font.family = '-apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", sans-serif';

// 创建图表示例
function createChart(canvasId, type, data, options = {}) {
    const ctx = document.getElementById(canvasId).getContext('2d');
    return new Chart(ctx, {
        type: type,
        data: data,
        options: {
            responsive: true,
            maintainAspectRatio: true,
            plugins: {
                legend: {
                    labels: { color: '#e6edf3', padding: 12 }
                }
            },
            scales: type !== 'doughnut' && type !== 'pie' && type !== 'polarArea' && type !== 'radar' ? {
                x: { ticks: { color: '#8b949e' }, grid: { color: '#21262d' } },
                y: { ticks: { color: '#8b949e' }, grid: { color: '#21262d' } }
            } : undefined,
            ...options
        }
    });
}
```

## 章节序号与标题对应

标准23章节结构（v2.0）：

| 序号 | 章节标题 | 是否必含图表 |
|------|----------|-------------|
| 01 | 产品基础信息 | 否 |
| 02 | 市场总览与品类规模 | 季节性趋势图(Line) |
| 03 | 20款核心竞品ASIN数据总表 | 否 |
| 04 | 无线/细分赛道深度对比 | 否 |
| 05 | 同规格直接竞品对比 | 否 |
| 06 | 价格带与促销策略 | 价格分布图(Bar) |
| 07 | 评论与评级竞争分析 | 评论对比图(Bar) + 评分分布图(Horizontal Bar) |
| 08 | 品牌格局与竞争分析 | 品牌市占率图(Horizontal Bar) |
| 09 | 关键词与流量分析 | CPC vs CVR双轴图(Bar) |
| 10 | 功能规格矩阵对比 | 否 |
| 11 | 供应链与成本结构 | 否 |
| 12 | 利润与财务模型 | 利润瀑布图(Bar) |
| 13 | 用户与需求分析 | 否 |
| 14 | 历史趋势与宏观环境 | 历史趋势图(Line) |
| 15 | 合规与知识产权 | 否 |
| 16 | 风险与机会评估 | 否 |
| 17 | 头部竞品差评深度分析 | 否（含VOC原始评论引用） |
| 18 | Listing优化方案 | 否 |
| 19 | 主图设计方案（7张） | 否 |
| 20 | A+内容设计方案（7模块） | 否 |
| 21 | SWOT竞争分析 | 否 |
| 22 | 90天执行路线图 | 否 |
| 23 | 总结与核心结论 | Go/No-Go评分卡 + 做/不做条件 |
