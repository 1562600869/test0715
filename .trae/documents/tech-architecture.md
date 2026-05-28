## 1. 架构设计

```mermaid
flowchart TD
    A["index.html 单文件应用"] --> B["HTML 结构层"]
    A --> C["CSS 样式层"]
    A --> D["JavaScript 逻辑层"]
    D --> E["计算引擎模块"]
    D --> F["Canvas 绘图模块"]
    D --> G["UI 交互模块"]
    E --> H["复利公式计算"]
    E --> I["关键节点计算"]
    F --> J["曲线绘制"]
    F --> K["坐标轴与网格"]
    F --> L["图例与标注"]
    G --> M["参数输入管理"]
    G --> N["多组对比管理"]
    G --> O["动画控制"]
```

## 2. 技术说明

- 前端：纯原生 HTML + CSS + JavaScript，无任何框架和库依赖
- 部署方式：单文件 index.html，浏览器直接打开即可使用
- Canvas 2D API 绘制图表
- CSS 变量管理主题色彩
- 无后端、无数据库、无外部服务

## 3. 计算模型

### 3.1 复利计算公式

**无定投：**
```
最终金额 = 本金 × (1 + 年化收益率) ^ 投资年限
总收益 = 最终金额 - 本金
```

**有定投：**
```
月利率 = 年化收益率 / 12
总月数 = 投资年限 × 12
最终金额 = 本金 × (1 + 月利率) ^ 总月数 + 月定投 × ((1 + 月利率) ^ 总月数 - 1) / 月利率
```

**仅本金定投对比线：**
```
累计本金 = 本金 + 月定投 × 投资年限 × 12
```

### 3.2 关键节点计算

- 资产翻倍年限：求最小 n 使得 本金 × (1 + r) ^ n ≥ 2 × 本金，即 n ≥ ln(2) / ln(1 + r)
- 10年/20年/30年预期金额：代入公式计算

## 4. 数据结构

### 4.1 参数组数据结构

```javascript
{
  id: number,
  label: string,
  principal: number,
  annualRate: number,
  years: number,
  monthlyInvest: number
}
```

### 4.2 计算结果数据结构

```javascript
{
  paramId: number,
  finalAmount: number,
  totalProfit: number,
  doublingYears: number,
  yearlyData: [
    { year: number, amount: number, principalOnly: number }
  ]
}
```

## 5. Canvas 绘图规格

- 图表区域：留出左边距（Y轴标签）、底部边距（X轴标签）、顶部边距（标题）、右边距（图例）
- Y轴：自动缩放，以最大金额为上限，标注金额刻度
- X轴：0到最大年限，标注年份刻度
- 曲线：平滑贝塞尔曲线连接各年数据点
- 每组参数用不同颜色区分，最多3组
- 有定投时，同色虚线绘制「仅本金定投」对比线
- 关键节点（10年/20年/30年）用竖虚线 + 数值标注
