# 领导版选品评估报告输出规范

## 总体要求

- 格式：单个HTML文件，所有CSS内嵌，无外部依赖
- 主题：白色/浅色，A4打印友好
- 布局：单列纵向滚动，无图表JS库
- 响应式：适配桌面和移动端，@media print适配打印
- 字体：系统字体栈（Microsoft YaHei / PingFang SC）
- 文件命名：`[产品型号]_选品评估报告_领导版.html`

## 目标读者与使用场景

| 维度 | 说明 |
|------|------|
| 目标读者 | 领导层、投资人、决策者 |
| 阅读时长 | 3-5分钟扫读 |
| 核心问题 | 能不能做？能赚多少？怎么推？花多少钱？ |
| 交付方式 | 打印分发 / PDF / 网页浏览 |
| 数据来源 | 从深度版（20章）精炼提取 |

## 报告结构（10章标准）

### 一、产品概述
产品规格参数表 + 核心差异化亮点盒子（highlight-box green）

### 二、市场判断——能不能做？
- 4个KPI卡片（kpi-grid）
- 判断维度表（5维度 × 数据依据 × 结论标签）
- 核心结论盒子

### 三、利润测算——能赚多少？
- 4个KPI卡片（售价/总成本/单件净利润/净利率）
- 成本拆解明细表
- 与竞品利润对比表
- 三情景利润模拟表（悲观/预期/乐观）
- 利润结论盒子

### 四、人群定位——卖给谁？
- 两列布局（two-col）：核心用户画像 + 购买动机排序
- 差异化定位公式盒子

### 五、推广策略——怎么推？
- 关键词策略表（核心词+搜索量+竞争度+优先级）
- 两列：广告预算分配表 + 首发促销策略

### 六、投入预算——要花多少钱？
- 前3个月逐项投入明细表（含回款+净投入）
- 投资回收期预估盒子（highlight-box orange）

### 七、90天执行路线图
- 时间线（timeline）3阶段：冷启动期 → 成长期 → 冲刺期
- 每阶段含：核心任务 + KPI指标

### 八、核心风险与应对
- 6行风险矩阵表（风险项/概率/影响/应对方案）

### 九、SWOT核心要点
- 四象限网格（swot-grid），每象限5条要点

### 十、最终建议
- verdict深色评分盒子（综合评分 + 4子评分）
- 建议文本
- 两列：做的前提条件（绿色） + 不做/暂缓的信号（红色）

## 配色方案

```css
body {
    font-family: "Microsoft YaHei", "PingFang SC", -apple-system, sans-serif;
    color: #1a1a2e;
    background: #f5f6fa;
}
.page {
    max-width: 900px;
    margin: 0 auto;
    padding: 40px 50px;
    background: #fff;
    box-shadow: 0 2px 20px rgba(0,0,0,0.08);
}
```

### 语义颜色

| 颜色 | 色值 | 用途 |
|------|------|------|
| 主标题 | #1a1a2e | 一级标题 |
| 章节标题 | #2c3e7b | h2、表格头 |
| 正文 | #555 | 段落文字 |
| 绿色强调 | #27ae60 | 利好/达标/优势/做的前提 |
| 红色强调 | #e74c3c | 风险/不达标/不做信号 |
| 橙色强调 | #e67e22 | 中等/预警/投入 |
| 蓝色标签 | #2c3e7b | 中性信息标签 |

## KPI卡片

```html
<div class="kpi-grid">
    <div class="kpi-card">
        <div class="val">$37.87</div>
        <div class="lbl">建议零售价</div>
    </div>
    <!-- 4列 × 1行 = 4个KPI -->
</div>
```

```css
.kpi-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; }
.kpi-card {
    background: #f8f9fc; border-radius: 10px; padding: 16px;
    text-align: center; border: 1px solid #e8ecf4;
}
.kpi-card .val { font-size: 24px; font-weight: 800; color: #2c3e7b; }
.kpi-card .val.green { color: #27ae60; }
.kpi-card .val.red { color: #e74c3c; }
.kpi-card .val.orange { color: #e67e22; }
.kpi-card .lbl { font-size: 12px; color: #7f8c8d; margin-top: 4px; }
```

## 亮点盒子（Highlight Box）

四种语义变体：

```css
.highlight-box {
    background: linear-gradient(135deg, #f0f4ff 0%, #e8f0fe 100%);
    border-left: 4px solid #2c3e7b;
    border-radius: 0 8px 8px 0;
    padding: 18px 22px;
}
.highlight-box.green {
    background: linear-gradient(135deg, #f0fff4 0%, #e6f9ed 100%);
    border-left-color: #27ae60;
}
.highlight-box.red {
    background: linear-gradient(135deg, #fff5f5 0%, #ffeaea 100%);
    border-left-color: #e74c3c;
}
.highlight-box.orange {
    background: linear-gradient(135deg, #fffcf0 0%, #fff8e1 100%);
    border-left-color: #f39c12;
}
```

## 结论评分盒子（Verdict）

```css
.verdict {
    text-align: center; padding: 28px; margin: 24px 0;
    background: linear-gradient(135deg, #1a1a2e, #2c3e7b);
    border-radius: 14px; color: #fff;
}
.verdict h2 { color: #fff; border: none; font-size: 22px; }
.verdict .big-score {
    font-size: 52px; font-weight: 800; color: #4ade80; letter-spacing: -2px;
}
.verdict .score-label { font-size: 14px; color: #a5b4fc; margin-top: 4px; }
.verdict .sub-scores { display: flex; justify-content: center; gap: 36px; margin-top: 18px; }
.verdict .sub-score { text-align: center; }
.verdict .sub-score .num { font-size: 24px; font-weight: 700; }
.verdict .sub-score .lbl { font-size: 12px; color: #a5b4fc; }
```

## 综合评分框架

```yaml
综合机会评分 = (市场大小评分 × 0.25) + (竞争强度反向评分 × 0.20) + (产品差异化评分 × 0.20) + (利润率评分 × 0.15) + (增长趋势评分 × 0.10) + (执行难度反向评分 × 0.10)

子评分维度:
  产品竞争力: 1-10 (功能唯一性、专利、材质、认证)
  市场机会: 1-10 (品类增速、价格空档、需求趋势)
  可执行性: 1-10 (供应链、冷启动难度、团队能力)
  利润空间: 1-10 (单品利润、净利率、复购收入)

评分判定:
  ≥ 7.5: "强烈推荐" — 全力推进
  6.0-7.5: "谨慎推荐" — 小批量测试
  < 6.0: "不建议" — 暂缓或放弃
```

## 三情景利润模拟

| 情景 | 月销量 | 月净利润 | 年净利润 | 净利率 |
|------|--------|----------|----------|--------|
| 悲观 | 预期×0.5 | 相应计算 | 月×12 | 12-14% |
| 预期 | 基于竞品估算 | 相应计算 | 月×12 | 目标值 |
| 乐观 | 预期×2~3 | 相应计算 | 月×12 | 22%+ |

## 投入预算表

必须包含：
1. 首批备货（数量×单价）
2. 头程物流
3. Vine计划费用
4. 第1/2/3月广告费（逐月递减）
5. 促销Coupon让利
6. 前3月总投入 / 预期回款 / 净投入

## 做/不做条件清单

两列对比呈现：
- 左列（绿色）：做的前提条件（预算获批/供应链/品控达标/人员配置）
- 右列（红色）：不做或暂缓的信号（品控不达标/数据不达预期/竞品突变）

每列至少4条，每条需包含量化指标。

## 关键差异（与深度版对比）

| 维度 | 深度版 | 领导版 |
|------|--------|--------|
| 章节 | 20章 | 10章 |
| 主题 | 暗色 | 白色/打印 |
| 图表 | Chart.js 交互 | 纯表格 |
| 竞品ASIN | 完整15-20个 | 精简4-5个对比 |
| 合规 | 完整清单 | 省略 |
| 关键词 | 15+词详细分析 | 6个核心词 |
| 评分 | 无 | 综合+4子评分 |
| 做不做 | 无 | 有 |
| 投入预算 | 简略 | 逐项3月明细 |
| 文件命名 | `XXX_Market_Research_Report.html` | `XXX_选品评估报告_领导版.html` |
