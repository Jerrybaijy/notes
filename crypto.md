---
title: crypto
author: Jerry.Baijy
tags:
  - dev
  - web3
  - trading
---

# 加密货币

## 学习资源

- [Coinbase 学院](https://www.coinbase.com/zh-cn/learn)

## 交易所

币安和欧易最安全

## 出入金

- [YouTube 博主有关出入金的介绍](https://www.youtube.com/watch?v=pEb2Uuh1Iyg)（已存入网盘：出入金 - YouTube 以太坊教授幣哥）

# 交易术语

## 币本位

币本位交易以**交易货币**为标的物，即涨跌都使用币作为结算标的；而 U 本位以 **USDT** 为标的物。

[本节内容是 Youtube 博主的分享，旨在讨论币本位做多和做空](https://www.youtube.com/watch?v=I0_JlGA2JBs)。

使用币本位合约做1个 BTC，给定条件如下：

- 杠杆：n
- 开仓价：x USDT
- 保证金：k BTC
- 仓位：nk BTC
- 价格波动率：a

### 做多

- **当前市价（USDT）**：$\large x(1 + a)\ \text{USDT}$

- **赚取的 USDT**：

    $\large (市价-开仓价)*仓位=[x(1+a)-x]*nk=xank\ \text{USDT}$

- **赚取的 BTC**：$\Large\frac{\text{赚取的 USDT}}{\text{当前市价}}=\LARGE \frac{xank}{x(1+a)}=\LARGE \frac{ank}{1+a}\ \text{BTC}$

- **收益率**：$\Large\frac{\text{赚取的 BTC}}{\text{保证金}}=\LARGE \frac{ank}{1+a}/k=\LARGE \frac{an}{1+a}$

    - 当 $\large\text{收益率}=-100\%$ 时，仓位（BTC 数量）爆仓

        $\Large \frac{an}{1+a}=-1$

        $\Large a=-\frac{1}{n+1}$

        当 $\large n=1$ 时，$\large a=-50\%$，即价格下降 50%时，便会爆仓；这与 U 本位（价格跌至0）不同。

    - 当 $\large\text{收益率}=100\%$ 时，仓位（BTC 数量）翻倍

        $\Large \frac{an}{1+a}=1$

        $\Large a=\frac{1}{n-1}$

        当 $\large n=1$ 时，$\large a=+∞$，即价格波动至无穷大时，BTC 数量才会翻倍；这与 U 本位（价格翻倍）不同。

### 做空

- **当前市价（USDT）**：$\large x(1 + a)\ \text{USDT}$

- **赚取的 USDT**：$\large (开仓价-市价)*仓位=[x-x(1+a)]*nk=-xank\ \text{USDT}$

- **赚取的 BTC**：$\Large\frac{\text{赚取的 USDT}}{\text{当前市价}}=\LARGE \frac{-xank}{x(1+a)}=\LARGE -\frac{ank}{1+a}\ \text{BTC}$

- **收益率**：$\Large\frac{\text{赚取的 BTC}}{\text{保证金}}=\LARGE -\frac{ank}{1+a}/k=\LARGE -\frac{an}{1+a}$

    - 当 $\large\text{收益率}=-100\%$ 时，仓位（BTC 数量）爆仓

        $\Large -\frac{an}{1+a}=-1$

        $\Large a=\frac{1}{n-1}$

        当 $\large n=1$ 时，$\large a=+∞$，即价格波动至无穷大时，才会爆仓；这与 U 本位（价格翻倍）不同。

    - 当 $\large\text{收益率}=100\%$ 时，仓位（BTC 数量）翻倍

        $\Large -\frac{an}{1+a}=1$

        $\Large a=-\frac{1}{n+1}$

        当 $\large n=1$ 时，$\large a=-50\%$，即价格下降 50%时，BTC 数量翻倍。

- **套息保值**：即使用币本位做空时，无论价格涨与跌，最终折算成 USDT 的价值都是不变的。

    <img src="assets/image-20250509001641899.png" alt="image-20250509001641899" style="zoom:50%;" />

## 资金费率

资金费率（Funding Rate）是加密货币**永续合约市场**中的平衡机制，用于调节合约价格与现货价格的偏差，通过多空双方定期支付费用实现价格平衡。

资金费率的正负以合约价格为核心：

- 当合约价 > 现货价：为正费率，多头向空头支付费率，抑制合约过热看涨情绪。
- 当合约价 < 现货价：为负费率，空头向多头支付费率，缓解合约过度看跌。

当资金费率为负时，可在合约市场做多单，套取资金费率。但需严格谨慎，因为此时合约市场空方强势，如果此时做多单，意味着做多者在与强势的空方做博弈。

# 涨跌对

| 易涨  | 易跌 |
| :---: | :--: |
|  BZ   | RPL  |
| LIGHT | ZRO  |
| INIT  | BILL |
| MAGMA |  W   |

# 选币

- Alpha 里最便宜的
- Benjieming 的撸毛之旅
- KAITO Yaps 里排名靠前的项目
