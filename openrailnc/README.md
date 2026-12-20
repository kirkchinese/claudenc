# OpenRAIL-NC-1.0 — BigScience OpenRAIL-M 的 No-Claude 变体

> 在 **BigScience Open RAIL-M License**（2022-08-18）原文上做最小修改。
> **非 BigScience / RAIL Initiative 官方发布**，不改变任何现有模型的许可。只有版权人才能把它用于自己的模型。

**NC = No Claude，不是 NonCommercial。** 遵守本协议的商业使用仍然允许。

## 改了什么（最小 diff）

原协议的 **§1–§12 与 Attachment A 原样保留**，只加了 5 处：

1. 标题改为 `No-Claude variant (OpenRAIL-NC-1.0)`，加一段“社区变体、非官方”声明；
2. §1 增加三个定义：`(m) Claude`、`(n) Claude-Related Use`、`(o) Anthropic`；
3. Section III 开头加一句：Attachment B 是本协议的附加条件；
4. §5 的 “Attachment A are considered Use-based restrictions” 改为 “**Attachment A and Attachment B**”；
5. 文末新增 **Attachment B — No-Claude Restriction**：
   - Anthropic 及其关联方拿不到任何授权；
   - **任何被许可人**不得把 Model / Derivatives / Complementary Material 用于 Claude-Related Use（Claude、Claude Code、Claude API、蒸馏、云转售、代理、零留存中转、Claude Code 里跑别家模型……）；
   - 作为 use-based restriction，按原文 §4(a) 必须随 Distribution / 衍生模型流下去；
   - 违反时终止；非故意违约在书面通知后 30 天内可补正（明知/故意/重复不适用）。

完整 diff：[`CHANGES.diff`](./CHANGES.diff)

## 为什么会有一个 DeepSeekNC，又有一个 OpenRAIL-NC？

- **OpenRAIL-NC-1.0**（本目录）：底稿是真正的 **BigScience OpenRAIL-M License**，给任何使用 OpenRAIL-M 的模型用。
- **[DeepSeekNC-1.0](../deepseeknc/)**：底稿是 DeepSeek 自己改过的那份 **DeepSeek License Agreement 1.0**（官方 FAQ 说它是“在 OpenRAIL 基础上修改形成的”）。DeepSeek V2/V3 时期的权重用的就是它。
- **DeepSeek 现在不是 OpenRAIL 开源**：2025-01 的 R1 起，DeepSeek 的代码和权重统一改成 **MIT**；V3.2、V4、V4.1-Flash 的模型卡也写 MIT。现行 DeepSeek 权重想加 No-Claude，用 **MITNC-1.0** 就行。

两者是同一个 Attachment B，套在不同底稿上；没有重写原协议。

## 怎么用

- 用 [`LICENSE`](./LICENSE) 整份替换你的 OpenRAIL-M LICENSE（仅限你拥有权利的模型）。
- 保留 “Based on the BigScience Open RAIL-M License” 字样与来源；本变体不是 OSI 开源许可（点名排除 + 使用限制不符合 OSD §5），也不是法律意见。
- 不要拿它去改别人已发布的模型许可。
