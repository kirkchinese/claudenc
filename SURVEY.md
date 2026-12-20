# 反 Claude 许可证生态扫描

**扫描时间：** 2026-12-21 01:50 JST  
**方法：** GitHub 仓库搜索 13 组关键词，去重 95 个仓库 → 滤出 49 个候选 → 人工读了 25 个 README；另读了 NoAnts 对比库里的 9 份结构化数据。

## 1. 两天里长出来的许可证家族

| 名称 / 项目 | 基座 | 主要特征 |
|---|---|---|
| [MITNC-1.0](https://github.com/the-shop/mitnc) | MIT | 12-19 的起点，约 1 万★。排除 Anthropic 及其关联方、代理人、爬虫、训练/评估管线；带 TDM opt-out、流向约束（flow-down）。但 **独立第三方仍可用 Claude 处理作品**。 |
| [Apache 2.0-NC](https://github.com/try-works/apachenc) | Apache-2.0 | 带专利授权；还有 [PolyWorldModel/apache-no-claude](https://github.com/PolyWorldModel/apache-no-claude)、[tacticodotai/apache2.0nc](https://github.com/tacticodotai/apache2.0nc) 等多个复刻。 |
| [AGPLNC-1.0](https://github.com/l1n80x/agplnc-license) | AGPL-3.0 | 网络 copyleft；独立重写正文，防 AGPL §7 被下游剥离。 |
| [GPLNC](https://github.com/JimmyWang0417/gplnc) / [GPL3NC](https://github.com/LLL0u1s/gpl3nc) | GPL-3.0 | 强 copyleft。 |
| [PerryLink NC 七件套](https://github.com/PerryLink/nc-licenses) | GPLv3 / AGPLv3 / GPLv2 / MPL-2.0 / LGPL 风格 / EUPL 风格 / CC-BY | 补上 GPL2、MPL、LGPL、EUPL、署名型。 |
| [No-Anthropic Viral 1.0](https://github.com/jiwangyihao/no-anthropic-licenses) | **22 个主流基座** | MIT、Apache-2.0、BSD-2/3、ISC、0BSD、Unlicense、BSL-1.0、Zlib、MPL-2.0、LGPL-2.1/3.0、EPL-2.0、CDDL-1.0、GPL-2/3、AGPL-3.0、EUPL-1.2、CC-BY-4.0、CC-BY-SA-4.0、CC0、ODbL。无限跳传染、容器/SaaS、权重/合成数据血缘、严格 Claude 工具禁令（连 Claude Code 里跑非 Claude 模型也禁）。 |
| [SCNC-1.0](https://github.com/ShintoKosei/scnc) | 强 copyleft | 附 `CLAUDE.md` / `.claude/settings.json` / `AGENTS.md` / robots / tdmrep 守卫包。 |
| [VNAC-1.2](https://github.com/d2e2f2/vnac-license) | 自定义 viral | 无 Anthropic、无 Claude，并禁止 Anthropic coding agents。 |
| [MIT minus](https://github.com/CTanNH/mit-minus) | 8 个基座 × 40 家公司 | 公司“元素周期表”、逐公司规则（禁/禁 AI/非商用/自定义）、feed 自动同步。 |
| 其它 | — | `NCL-1.0`、`MITNA-1.0`、`MITNCOAI`（连 OpenAI 一起禁）、`MIT-No-Claude 2.0`（用 Claude 需事先书面许可）、`MN-AL`、`AEL 1.0`、`PNAL 1.0` 等。 |
| 周边工具 | — | [declauded](https://github.com/delip/declauded) 徽章（21★）、[NoAnts](https://github.com/sakura-madoromi/noants) 对比站、[awesome-mitnc](https://github.com/manuelpaulo/awesome-mitnc) 采用清单、NoAnts 的 9 份结构化对比数据。 |

## 2. 已经覆盖得很满的部分

- **主流基座**：MIT / Apache-2.0 / GPL-2.0 / GPL-3.0 / AGPL-3.0 / LGPL-2.1 / LGPL-3.0 / MPL-2.0 / EPL-2.0 / CDDL-1.0 / EUPL-1.2 / BSD-2/3 / ISC / 0BSD / Unlicense / BSL-1.0 / Zlib / CC-BY-4.0 / CC-BY-SA-4.0 / CC0 / ODbL —— 22 档套装已经全覆盖。
- **绕过手法**：多跳再分发、闭源二进制、容器镜像、SaaS/API、模型权重、检查点、合成数据蒸馏链、数据经纪/转售/赞助实验室 —— 22 档套装和 VNAC 已有成文规则。
- **Claude 工具准入**：22 档套装、VNAC 已做到“任何人（不只是 Anthropic）不得经 Claude/Claude Code/第三方 API/零留存中转处理作品”。
- **文本与数据挖掘**：MITNC、ApacheNC、AGPLNC、22 档、MIT minus 等均含 TDM 保留 / robots 建议。
- **自动护栏**：SCNC、22 档、MIT minus、NoAnt 等附 `CLAUDE.md`、`AGENTS.md`、robots 等 guard 模板。

## 3. 还没覆盖到的

> “没搜到”只表示截至 2026-12-21 01:50 JST 在 GitHub 仓库名、描述和已读 README 中没发现，不是不存在证明。

### 3.1 许可族空白

| 领域 | 尚未见到 No-Claude 版本的许可证 |
|---|---|
| 字体 | **SIL OFL 1.1**、Ubuntu Font License |
| 硬件 | **CERN-OHL-P / -W / -S**、Solderpad、TAPR OHL |
| 文档 | **GFDL-1.3**、**CC-BY-ND-4.0**（CC-BY-NC 系本身已非开源） |
| 数据 | **CDLA-Permissive-2.0 / CDLA-Sharing-1.0** |
| 模型权重 | **OpenRAIL 系** → 已补上 [`OpenRAIL-NC-1.0`](https://github.com/kirkchinese/openrail-nc)（BigScience OpenRAIL-M 原文的最小变体）与 [`DeepSeekNC-1.0`](https://github.com/kirkchinese/deepseeknc)（DeepSeek License Agreement 1.0 的最小变体）；其它自定义权重许可仍空 |
| 冷门宽松族 | **MIT-0、BSD-1-Clause、BSD-4-Clause、Artistic-2.0、AFL-3.0、MS-PL、PostgreSQL、Python-2.0、PHP-3.01、NCSA、X11、OpenSSL、WTFPL、Blue Oak Model License、MulanPSL-2.0、MulanPubL-2.0** |
| 源码可得 | SSPL-1.0、Elastic License 2.0、BUSL-1.1、Fair Source |

### 3.2 条款层的空白

1. **Claude 贡献没有明确入口规则。** “用 Claude 写的 PR 能不能收”在多数文本里只能靠解释；没有明确的贡献者保证、撤回权、以及 Claude Contribution 不产生授权的条款。
2. **Cure 不一致。** NoAnts 的 9 个对比项里，30 天补救期只有 3 个（MIT minus、NoAnt 0.5、VNAC-1.2）；最强的 22 档套装反而没有。
3. **Verifier 稀缺。** 9 个对比里只有 NoAnt 0.5 带可运行验证器；22 档只有 guard，没有验证器。没有统一的“Claude-free 声明 + 可审计”格式。
4. **专利授权参差。** 22 档因基座不同只算 partial；MITNC 完全没有专利授权；ApacheNC 类才有完整专利条款。
5. **“Claude”定义仍依赖列举。** 很多变体只写 “Anthropic PBC 及关联方 >50% 控制”，没写改名/换壳、未来模型、Claude 品牌下的非 Claude 模型（Claude Code 跑别家模型）、蒸馏自 Claude 的模型、经 Bedrock / Vertex / Foundry / API 代理 / 零留存中转的 Claude。
6. **解不开的固有矛盾。** 点名排除某个主体必然违反 OSD §5，所有这类许可证都不是 OSI 开源，也与 GPLv3 §7 “不得附加额外限制”冲突。这个没法靠文本解决：GPL 系只能使用独立撰写的 copyleft 版（PerryLink、AGPLNC 等），不要往原 GPL 上粘 rider。

## 4. ClaudeNC 的选择

所以 ClaudeNC-1.0 **不做第 23 个“某基座 + 排除 Anthropic”的变体**，而是补另一种空白：

- **不限作品类型**：软件、文档、数据、权重、字体、硬件设计放在同一份文本里；
- **对所有人的 Claude 禁令**，不只是把 Anthropic 列为 excluded party；
- **Claude Contribution 条款**：用 Claude 生成/修改的 PR、补丁、附件不收；
- **30 天 cure** + **明确的专利授权**（仅限无 Claude 使用）；
- **catch-all 的 Claude / Anthropic 定义**：改名、蒸馏、转售、云托管、代理、非 Claude 模型在 Claude Code 里跑，全都算 Claude；
- **同许可证流向（viral）** + TDM opt-out + 禁止剥离；
- 不绑定 MIT/Apache 等任何基础许可文本：版权人可直接用它发布作品。

它不是 OSI 开源许可，也不是律师意见。已有 copyleft 需求，请继续用 PerryLink / AGPLNC 等对应方案；ClaudeNC 与它们互补。

## 5. 主要来源

- <https://github.com/the-shop/mitnc>
- <https://github.com/try-works/apachenc>
- <https://github.com/l1n80x/agplnc-license>
- <https://github.com/PerryLink/nc-licenses>
- <https://github.com/jiwangyihao/no-anthropic-licenses>
- <https://github.com/ShintoKosei/scnc>
- <https://github.com/d2e2f2/vnac-license>
- <https://github.com/CTanNH/mit-minus>
- <https://github.com/sakura-madoromi/noants>
- <https://github.com/delip/declauded>
