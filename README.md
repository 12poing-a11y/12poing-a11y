# Hi, I'm **yizhi!** 👋

系统化做中国商品期货研究与纸面验证。

## 档案可视化

**[打开个人研究台 →](https://12poing-a11y.github.io/)**

信号板 · 验证参数 · 流水线一览（GitHub Pages）

## 第二大脑

- Notion 主控：**第二大脑 · 余**
- Vault 镜像：https://github.com/12poing-a11y/second-brain

## Now

- **CTA Path-A** 纸面流水线（信号 → 风险预算 → 模拟账本 → 周回测）；**不下实盘**
- 2026-12：研究台升级为纯只读看板并加入研究审计框架（L0–L3）；跟踪池合并进研究台；期权执行成本校准
- 2026-12：建立郑棉 30 天平值隐含波动率历史归档（郑商所公布 IV，2019 年起，口径 v0）
- 2026-12：新建期权卖方（卖出信用价差）纸面研究线，先做回测设计与纸面记录，尚无有效性结论
- 前向纸面跟踪按周记录并由核对角色放行，只记录、不转正式成绩
- 第二大脑：`raw/` 每日归档投研简报；团队规则与方法页按周同步

## Featured

### [cta-path-a](https://github.com/12poing-a11y/cta-path-a)

中国期货 CTA 路径A（纸面记账，不下单）

| | |
|---|---|
| 池 | 主力连续约 20 + 观察袖套（AU/CU/AL/NI/I/JM/SS） |
| 信号 | 20日与60日收益**同向**才开仓；席位过滤 |
| 仓位 | `floor(风险预算 / (ATR14 × 乘数))`；总名义 ≤ 权益 50% |
| 节奏 | 工作日 15:30 日报 · 周日周回测 · CI pytest |
| 对照 | MDS+EHI 情绪袖套（纸面，不改手数） |
| 可视化 | [12poing-a11y.github.io](https://12poing-a11y.github.io/) |

```text
同向动量过滤  +  ATR 风险平价  →  L1 模拟仓（paper only）
```

## Other repos

- [second-brain](https://github.com/12poing-a11y/second-brain)
- [daily_stock_analysis](https://github.com/12poing-a11y/daily_stock_analysis)
- [a-stock-data](https://github.com/12poing-a11y/a-stock-data)

## Note

公开内容仅为研究框架与自动化脚手架，**不含** API Key / 实盘账户。不构成投资建议。

---

<p align="left">
  <a href="https://12poing-a11y.github.io/">研究台</a> ·
  <a href="https://github.com/12poing-a11y?tab=repositories">Repositories</a> ·
  <a href="https://github.com/12poing-a11y/cta-path-a">CTA Path A</a>
</p>
