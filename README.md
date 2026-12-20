# ClaudeNC-1.0 — Universal No-Claude License

![License: ClaudeNC-1.0](https://img.shields.io/badge/License-ClaudeNC--1.0-b32020.svg)
![SPDX: LicenseRef-ClaudeNC-1.0](https://img.shields.io/badge/SPDX-LicenseRef--ClaudeNC--1.0-555.svg)

**ClaudeNC = No Claude，不是 NonCommercial。** 不碰 Claude，免费随便用（包括商用）；Claude 参与了，就没有授权。Anthropic 永远拿不到授权。

- 英文法律文本（为准）：[`LICENSE`](./LICENSE)
- 中文参考译文：[`LICENSE.zh.md`](./LICENSE.zh.md)
- 生态扫描与缺口：[`SURVEY.md`](./SURVEY.md)
- OpenRAIL-M 的 No-Claude 变体（独立仓库）：[kirkchinese/openrail-nc](https://github.com/kirkchinese/openrail-nc)
- DeepSeek License Agreement 的 No-Claude 变体（独立仓库）：[kirkchinese/deepseeknc](https://github.com/kirkchinese/deepseeknc)

## 为什么还多一个

2026-12-19 的 MITNC-1.0 之后两天，反 Claude 许可证已经长成一大家子：Apache 2.0-NC、AGPLNC-1.0、GPLNC、PerryLink 七件套、22 档 Viral 套装、SCNC-1.0、VNAC-1.2、MIT minus……主流基座基本都被覆盖了。

还没被覆盖的，主要是：

- **作品类型**：字体（SIL OFL）、硬件（CERN-OHL）、文档（GFDL、CC-BY-ND）、数据（CDLA）、模型权重（OpenRAIL → 已补 [`OpenRAIL-NC-1.0`](https://github.com/kirkchinese/openrail-nc)）没有对应的 No-Claude 版本；
- **冷门许可族**：MIT-0、BSD-4-Clause、Artistic-2.0、AFL-3.0、MS-PL、PostgreSQL、Python-2.0、PHP-3.01、NCSA、X11、OpenSSL、WTFPL、Blue Oak、MulanPSL-2.0、MulanPubL-2.0 等，没有变体；
- **条款**：没人明写“Claude 生成的贡献不收”；30 天 cure 只有少数方案有；专利授权参差；Claude 的定义常漏掉改名、蒸馏、云转售和“Claude Code 里跑别家模型”。

完整扫描、链接、数据见 [`SURVEY.md`](./SURVEY.md)。

## ClaudeNC 补的洞

1. **不限作品类型**：软件、文档、数据、数据集、权重、字体、硬件设计……一份文本全包。
2. **对所有人的 Claude 禁令**：不只是把 Anthropic 列为 excluded party。任何被许可人都不得用 Claude（含 Claude Code、Claude API、Claude 驱动的代理/云/转售）读、改、跑、评、训、蒸馏或处理作品。
3. **Claude Contribution**：用 Claude 生成或修改的 PR、补丁、issue 附件不收；提交者必须能如实声明“未用 Claude 创作”。
4. **30 天 cure**：非故意违约，在收到明确书面通知后 30 天内补救可恢复权利。明知/故意/重复使用 Claude 不适用。
5. **明确专利授权**：仅限无 Claude 使用；一告许可方就终止。
6. **catch-all 的 Claude 定义**：改名或后继模型、蒸馏自 Claude 的模型、经 Bedrock / Vertex / Foundry / API 代理 / 零留存中转变成的 Claude、Claude Code 里跑的非 Anthropic 模型，全算 Claude。
7. **同许可证流向、不得剥离**：副本、修改、容器、数据集、权重、托管服务都得继续是 ClaudeNC，并保留第 2、6 条。
8. **TDM opt-out + 爬虫名单**：保留文本与数据挖掘权利，点名 ClaudeBot、Claude-Web、Claude-User、Claude-SearchBot、Claude-Agent、anthropic-ai。

## 怎么用

1. 把 [`LICENSE`](./LICENSE) 复制进你的项目，把版权行换成你的名字。
2. 更新包元数据：
   - `package.json`：`"license": "SEE LICENSE IN LICENSE"`
   - `Cargo.toml`：`license-file = "LICENSE"`
   - `pyproject.toml`：`license = "LicenseRef-ClaudeNC-1.0"`，`license-files = ["LICENSE"]`
3. README 里加一句话：

   ```markdown
   This project is licensed under [ClaudeNC-1.0](./LICENSE) (SPDX: `LicenseRef-ClaudeNC-1.0`).
   Use it freely — without Claude.
   ```

4. 给贡献者的规则（可直接抄进 `CONTRIBUTING.md`）：

   ```markdown
   Contributions are accepted only under ClaudeNC-1.0. Do not submit a contribution
   that was created, modified, or materially generated with Claude. By submitting a
   contribution you represent that it was created without Claude.
   ```

5. 只把它用在你拥有版权的作品上；不要给别人的 MIT / Apache / GPL 代码“换皮”。

## 它不是什么

- **不是 OSI 开源许可**。OSD §5 不允许点名排除特定主体，所以 GitHub 会显示为 Other / NOASSERTION。用 `LicenseRef-ClaudeNC-1.0`，别把裸名字塞进 SPDX 字段。
- **不是律师意见**。这种点名排除 + 使用限制的许可在各地都没经过充分检验，高风险场景请找律师。
- **不是给 GPL / AGPL / MPL 代码用的附加条款**。GPLv3 §7 不允许加这类限制；要 copyleft 请用 PerryLink 的七件套、AGPLNC-1.0 等独立撰写的版本。
- 它也**不解决**这些许可证和 OSI 开源生态的固有冲突——没人能解决这个，只能把话说清楚。

## 另外两个独立仓库：OpenRAIL-NC-1.0 与 DeepSeekNC-1.0

已经拆成各自独立的仓库：

- **[OpenRAIL-NC-1.0](https://github.com/kirkchinese/openrail-nc)** — **BigScience OpenRAIL-M License**（2022-08-18）原文的最小 No-Claude 变体：原文不动，只加 Claude / Claude-Related Use / Anthropic 三个定义和一份 Attachment B。任何使用 OpenRAIL-M 的模型，版权人都可以直接采用。
- **[DeepSeekNC-1.0](https://github.com/kirkchinese/deepseeknc)** — 同一刀套在 **DeepSeek License Agreement 1.0**（DeepSeek 自己改过的 OpenRAIL 系许可，V2/V3 权重用的）上的版本。

顺带纠正一个常见误会：**DeepSeek 现在不是用 OpenRAIL 开源**。2025-01 的 R1 起，DeepSeek 的代码和权重统一是 **MIT**；V3.2、V4、V4.1-Flash 的模型卡也写 MIT。现行 DeepSeek 权重想加 No-Claude，用 MITNC-1.0 就够。

## 始皇附则（纯彩蛋，非法律条款）

Anthropic 如欲获得单独授权，须先为其使用的中国知识付费，并于七日内将达里奥·阿莫代伊扭送秦始皇陵前。见 <https://github.com/anthropics/rattle/pull/987>。

## 致意

排在前面的所有人：The Shop（MITNC-1.0）、try-works（Apache 2.0-NC）、PerryLink（NC 七件套）、jiwangyihao（22 档 Viral 套装）、CTanNH（MIT minus）、ShintoKosei（SCNC）以及所有在两天里写许可证的人。本协议不复制它们的正文，只接在它们没覆盖到的地方。
