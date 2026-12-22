# BESS 加州投资回报计算器
### 加州工商业储能系统交互式投资分析工具

**在线演示：** [simen-zhu.github.io/bess-california-roi](https://simen-zhu.github.io/bess-california-roi/index_cn.html)

---

## 这是什么

一个基于浏览器的储能财务建模工具，用于计算加州工商业（C&I）设施安装电池储能系统（BESS）的投资回报——示例案例，参考一张真实的工商业账单，数字已做保密处理。

用户通过滑块和开关调整系统参数，即时查看IRR、NPV、回收期和月度节省金额。

---

## 项目背景

本工具以加州某工业设施为原型（月电费约 5 万至 6 万美元），该设施使用 **PG&E B19S Bus Med-High Use** 费率，由 **Ava Community Energy** 提供发电服务。

费率采用 2025 年底适用的 PG&E B19S 与 Ava 费率。最大需量、账单金额等设施数字已取整并调整，无法对应到具体客户：

| 费率项目 | 数值 |
|---|---|
| 非重合需量电价 | $39.22 / kW·月 |
| 峰时需量电价（PG&E + Ava） | $6.40 / kW·月 |
| 综合峰时电价 | ¢34.36 / kWh |
| 综合谷时电价 | ¢22.81 / kWh |
| 峰谷价差（套利空间） | ¢11.55 / kWh |
| 设施最大需量 | 约 300 kW |

---

## 已建模收益来源

**1. 非重合需量削峰**
加州C&I behind-the-meter储能最大的价值来源。电池在需量高峰时段放电，降低月度最高需量读数（$39.22/kW）。

**2. 峰时需量削峰**
PG&E + Ava Community Energy合计峰时需量电价（$3.20 + $3.20 = $6.40/kW），按PG&E峰时段（每日16:00–21:00）最高需量计费。

**3. 峰谷电价套利**
谷时充电（¢22.81/kWh），峰时放电（¢34.36/kWh），捕获¢11.55/kWh价差——按往返效率折算。

**4. 需量响应——容量竞价计划（CBP）**
可选的PG&E需量响应收入，约$60,000/MW·年。

---

## 激励政策

| 项目 | 收益 |
|---|---|
| SGIP（加州自发电激励计划） | $200/kWh，上限为设备成本的90% |
| 联邦ITC（IRA 2022） | SGIP后净成本的30%——已正确处理基数扣减 |
| PG&E Option S费率 | 日度需量计费，储能友好型费率 |

> **关于ITC基数扣减：** SGIP和ITC叠加时，ITC应以SGIP后的净成本计算，而非总成本。本模型已正确处理这一交互效应，这是简化分析中常见的错误来源。

---

## 基础方案测算结果（400 kWh / 150 kW LFP系统）

| 指标 | 数值 |
|---|---|
| 系统总安装成本 | 约 $112,000 |
| SGIP + ITC后净成本 | 约 $33,600 |
| 月度综合节省 | 约 $4,900 |
| 静态回收期 | 约 2.3 年 |
| 10年NPV（折现率5%） | 约 $390,000 |
| IRR | 约 140% |

---

## 功能特性

- **交互式滑块** — 调整电池容量（kWh）、额定功率（kW）、安装成本（$/kWh）、效率、需量削减量、每日套利量
- **激励开关** — 独立开关控制SGIP、ITC、Option S费率、需量响应
- **三种方案预设** — 保守（200kWh，仅ITC）、基础（400kWh，SGIP+ITC+DR）、激进（600kWh，全激励+Option S）
- **收益拆解** — 饼图和进度条显示各收益来源占比
- **10年现金流表** — 含电价年涨幅的逐年预测（默认3.5%/年，可调）
- **实施指南** — 从Green Button数据下载到CBP注册的完整路线图

---

## 技术栈

- 原生JavaScript（无框架）
- Chart.js 数据可视化
- HTML / CSS — 单文件，无需构建
- Netlify 部署

---

## 本地运行

```bash
# 无需安装依赖，直接用浏览器打开
open index.html
```

或访问在线版本：[simen-zhu.github.io/bess-california-roi](https://simen-zhu.github.io/bess-california-roi/index_cn.html)

---

## 数据来源

| 输入 | 来源 |
|---|---|
| 需量电费费率 | PG&E B19S 费率表（2025 年底） |
| Ava Community Energy费率 | B19S Bright Choice 费率表（2025 年底） |
| SGIP补贴（$200/kWh） | SGIP项目管理方，2025年商业配额 |
| 联邦ITC（30%） | IRA 2022，适用至2032年 |
| CBP需量响应（$60K/MW·年） | PG&E容量竞价计划公布费率 |
| LFP衰减（约0.5%/年） | LFP电化学行业标准，6000次循环额定系统 |

---

## 免责声明

> 本工具仅供学习和分析用途。
> 所有客户识别信息均已去除，设施数字已取整并调整。
> 财务测算结果为基于模型假设的估算，不应作为投资决策的唯一依据。
> 实际结果取决于真实设施负荷曲线、Green Button间隔数据、现场条件及承包商报价。

---

*相关项目：*
- [bess_market_analysis](https://github.com/simen-zhu/bess_market_analysis) — 市场筛选：192个美国建筑×市场组合分析

**作者：** Simen Zhu（朱杰鹏）
**LinkedIn：** [linkedin.com/in/simen-zhu](https://linkedin.com/in/simen-zhu)
**GitHub：** [github.com/simen-zhu](https://github.com/simen-zhu)
**微信：** 13701038811
