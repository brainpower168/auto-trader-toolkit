# AutoTrader Toolkit | AI驱动的A股自动化分析工具包

一套完整的A股技术分析自动化工具，基于Python+AKShare开发。

## 功能

### 1. 技术分析报告生成器
- K线图 + 均线系统（MA5/MA20/MA60/MA120）
- MACD / RSI / KDJ 技术指标
- 成交量分析
- 支撑位/阻力位计算
- HTML格式精美报告

### 2. 资金流向监控
- 北向资金实时追踪
- 个股主力净流入排名
- 板块热度分析

### 3. 选股筛选器
- 多维度评分系统
- 自定义筛选条件
- 每日自动扫描

### 4. 价格预警
- 止损/止盈提醒
- 均线突破通知
- 成交量异动预警

## 安装

```bash
pip install akshare pandas matplotlib
```

## 快速开始

```bash
# 生成平安银行的技术分析报告
python stock_report.py 000001

# 扫描全市场资金流向
python fund_flow_scan.py

# 自定义选股
python stock_screener.py --min-score 70
```

## 截图

报告示例（HTML格式，可直接打印/导出PDF）

## 技术栈

- Python 3.12+
- AKShare 金融数据
- pandas 数据处理
- matplotlib 图表
- HTML/CSS 报告渲染

## License

MIT
