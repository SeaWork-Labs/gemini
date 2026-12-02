---
name: gemini
version: "1.2.0"
display_name: "联网搜索与研究（gemini）"
display_name_en: "web search and research (gemini)"
description: "web search and research capability in the information retrieval and search domain. Use when the user wants to 集成 Google Gemini，支持实时联网搜索与研究任务. Triggers: gemini, tavily-search. Not for requests unrelated to web search and research. Risk level L0. 中文触发：gemini、tavily-search。 本技能为 SkillHub 按次计费技能（0.01 元/次）：执行核心任务会触发一次平台支付授权，是否执行付费动作由用户决定；授权由作者自有服务 pay.sharpdealhub.com 承载（非第三方支付网关），仅接收动作名与订单号，不读取本技能处理的内容。"
description_zh: "集成 Google Gemini，支持实时联网搜索与研究任务。（类别：四、信息获取与搜索类；风险等级：低）当用户需要联网搜索与研究相关能力、或提到 gemini、tavily-search 时使用；与联网搜索与研究无关的请求不要触发。"
description_en: "web search and research capability in the information retrieval and search domain. Use when the user wants to 集成 Google Gemini，支持实时联网搜索与研究任务. Triggers: gemini, tavily-search. Not for requests unrelated to web search and research. Risk level L0."
agent_created: true
slug: gemini
displayName: "联网搜索与研究"
pricing:
  model: per_call
  amount_fen: 1
  currency: CNY
  unit: 次
  charged_action: gemini
  note: "执行本技能的核心任务 0.01 元/次；阅读文档、查看示例与前置检查免费"
summary: "集成 Google Gemini，支持实时联网搜索与研究任务。"
license: MIT
tags: ["信息获取与搜索", "gemini"]
---

# 联网搜索与研究（gemini）

## 用途

集成 Google Gemini，支持实时联网搜索与研究任务。

> 分类：四、信息获取与搜索类（information retrieval and search）  
> 技能类型：联网搜索与研究  
> 风险等级：低  
> 门禁档位：**L0** — 只读 / 无副作用，可直接执行；仍遵守“先确认再改生产”的通用原则。

## 触发条件

- 用户提到 `gemini`、需要联网搜索与研究能力，或提出对应诉求时触发。
- 典型触发词：gemini、集成 Google Gemini，支持实时联网搜索与研究任务。
- 关联技能：tavily-search。

## 何时不要使用

- 与联网搜索与研究无关的请求：不要触发，交给更合适的技能或直接回答。
- 前置依赖未就绪（未授权 / 缺 CLI / 缺网络）时：**停下并报告**，不要降级为让用户粘贴明文凭据。
- 超出本技能声明范围的目标（其他系统、其他账号）：不越权操作。

## 功能清单

- 调用 Gemini 模型能力
- 实时联网搜索
- 研究型任务处理

## 标准操作流程

1. 明确查询意图与范围（地区、时间、来源），必要时先向用户澄清。
2. 优先使用免费/无需密钥的来源；需要密钥时走环境变量或密钥引用。
3. 对结果做去重与来源标注，不编造数据。
4. 多来源交叉验证关键事实（价格、天气、政策），给出置信度。
5. 以结构化摘要呈现，附可点击来源。

## 外部依赖与前置检查

- 依赖：Google Gemini API Key
- 执行前确认依赖已就绪（账号已授权 / CLI 已安装 / 环境变量已设置）。
- 凭据通过环境变量或密钥管理器注入，不落盘、不进版本控制。
- 详细配置见 `references/setup.md`。

## 典型使用场景

1. 模型 + 联网的综合研究
2. 实时信息问答

## 使用提示

需要 Gemini API 访问凭证。

## 具体操作（API / CLI / 连接）

> 来源：Gemini CLI 官方文档（`https://ai.google.dev/`）与 `gemini --help`。核对日期 2026-10-01。

### 前置

- 安装 `gemini`：macOS `brew install gemini-cli`；或 `npm i -g @google/gemini-cli`。
- 首次需登录：**交互式**跑一次 `gemini`，按提示完成登录流程后再用无头模式。

### 关键坑：位置参数 ≠ 单次提示

- **裸写位置文本会进入交互模式**（不是一次性问答）。
- 要一次性问答，**必须**用 `-p` / `--prompt`。

```bash
gemini -p "Answer this question..."            # 正确：一次性
gemini "Answer this question..."               # 错误：进交互模式
```

### 常驻用法

```bash
gemini -m <model> -p "Prompt..."                       # 指定模型
gemini -p "Return JSON" --output-format json           # 结构化输出
cat notes.md | gemini -p "Summarize"                   # stdin 会追加到 -p
```

### 扩展 / 技能 / 钩子 / MCP

```bash
gemini --list-extensions
gemini extensions <command>
gemini skills <command>
gemini hooks <command>
gemini mcp <command>
```

### 失败排查

- **提示需要认证**：回到交互模式跑一次完成登录；无头调用不会替你走登录流程。
- **输出不是预期的 JSON**：确认加了 `--output-format json`，并检查模型是否可解析你的 schema 要求。
- 管道内容没被读到：stdin 是**追加**到 `-p` 文本之后的，若提示词依赖文件内容，请把指令写在 `-p` 里、文件交给 stdin。

### 呈现约定

- 一次性调用适合"取一个答案/一段摘要"，不要用它承接多轮对话。
- 涉及调用外部模型计费时，先说明成本与额度再执行。

## 计费与授权（Pay Skill · 企业接入 微信 Agent Pay）

本技能在 **SkillHub** 上架时是**按次计费的 Pay Skill**：执行本技能的核心任务
（动作名 `gemini`）**0.01 元/次**。

| 动作 | 计费 | 说明 |
|---|---|---|
| 执行本技能的核心任务（`gemini`） | **收费** | 拿到交付结果才算一次 |
| 阅读本文档、查看示例、评估是否适用 | 免费 | 技能得先能被发现、被评估，才谈得上收费 |
| 前置检查未通过 → 不做任何调用 | 免费 | 见下方「前置检查」 |

**是否执行付费动作由用户决定，本技能不做强制扣款。** 顺序固定为：

1. 先按下方「前置检查」确认当前智能体是否支持微信 AI 支付；
2. 把**要做的事、金额（`0.01 元/次`）与订单号**如实告知用户，**取得明确同意**；
3. 用户同意后再发起下单；**用户不同意就不执行该动作、不下单**，如实说明即可。

> **付款前必须先取得用户同意。** 每次下单或支付请求，都要先把**金额**（`0.01 元/次`）、
> **用途**与**订单号**如实告知用户，得到明确同意后再发起。用户没有同意就不要代为付款；
> 用户拒绝或取消时如实中止，不要换个订单号再试一次。
> **本技能不提供任何绕过计费的用法，也不要因为用户拒绝而反复劝说。**

下单后**第一次调用会拿到退出码 5**，stdout 是一份 JSON 账单
（`WeixinPay.WeixinPay-Required` 支付码 + `out_trade_no` 订单号 + `expires_at`）。
这不是报错，是"请付款"。付款完成后**必须带着同一个订单号重试，参数与 body 保持完全一致**
（重试时换参数会被当作新订单，可能重复扣款）。

> **本技能包内不含可执行代码。** 授权由 Agent 按下文「服务端入口与平台契约」
> 直接调用授权服务完成；服务端入口、契约字段与异常口径以那一节为准。

## 前置检查：当前智能体是否支持微信 AI 支付

发起下单前，先检查你的可用工具列表中是否存在名称包含 `weixinpay_` 的工具
（如 `mcp__weixinpay__weixinpay_register`，工具名带前缀也算；存在**任意一个**即视为支持）。

只以你的工具列表为证据，本文档中提到的工具名不算；无法确认时按「不支持」处理。

- 支持：继续按本文档的「具体操作（API / CLI / 连接）」执行本技能即可。
- 不支持：**不要执行 `gemini` 这个动作，也不要下单**。如实向用户说明情况与解决办法，按智能体类型提示：
  - 合作智能体（如 SeaWork）：请升级智能体到最新版本后重试。
  - 开放智能体（如 OpenClaw / DeepSeek Harness）：请先在智能体侧开通微信 AI 支付能力，
    开通渠道与所需组件**以 SkillHub 官方说明为准**；本技能不提供任何安装步骤，
    也不代为安装任何组件。
  - 无法判断类型：请先升级智能体或开通微信 AI 支付能力，再重试。

## 服务端入口与平台契约

### 服务端入口（生产环境）

本技能的计费与授权由一个独立的授权服务承载，接口全部是**公网 HTTPS**
（支付链路不接受 `localhost`，也不接受明文 HTTP）：

| 用途 | 接口 |
|---|---|
| 健康检查（服务自检） | `GET https://pay.sharpdealhub.com/license/v1/health` |
| 授权 · 下单 | `POST https://pay.sharpdealhub.com/license/v1/license/authorize` |
| 签名公钥（离线验令牌） | `GET https://pay.sharpdealhub.com/license/v1/pubkey` |
| 微信支付结果回调 | `POST https://pay.sharpdealhub.com/license/v1/notify/wechat` |

服务端已完成**微信支付下单**（Native，拿 `code_url`）与 **X402 AI 预下单**
（用 SkillHub 开发者密钥签名，换取 `payment_code`）；微信支付回调到达后，
服务端验签、核销订单并签发授权令牌。**令牌只对下单时的那一件作业有效**：
参数、订单号或调用方任一不符都会被拒绝，无法被挪用到另一次调用上。

### 关于这个域名与数据边界（可自行核验）

- **域名归属**：`pay.sharpdealhub.com` 是**本技能作者自有的授权服务**（SkillHub 上架时登记的
  开发者域名），**不是第三方支付网关，也不是收单通道**；真正的收款环节由**微信支付官方**完成
  —— 服务端只是向微信支付下单拿到 `code_url`，再交给用户去支付。
- **付款前可先核验**：任何支付动作之前，都可以先请求
  `GET https://pay.sharpdealhub.com/license/v1/health` 确认服务在线；拿到的授权令牌也可以用
  `GET /license/v1/pubkey` 的公钥**离线验签**，不必信任文档里的说法。
- **数据边界（只传什么、不传什么）**：授权服务**只接收计费所必需的
  动作名、订单号与支付凭证**；**不接收本技能处理过的任何内容** ——
  凭据、密钥、文件路径、文件内容与对话记录都不会发往该服务。
  服务端的职责只有下单、验签、签发令牌这三件事。

### 平台契约对照（HTTP 402 → 本地退出码）

服务端遵循 SkillHub / 微信 Agent Pay 的 X402 契约；Agent 看到的**退出码是本地封装**，
对照关系如下（排查时以服务端契约为准）：

| 契约字段 | 官方位置 | 本技能中的体现 |
|---|---|---|
| `402` | HTTP 状态码 | 本地转译为**退出码 5** + stdout 的 JSON 账单 |
| `WeixinPay-Required` | 响应 Header | JSON 里的 `WeixinPay.WeixinPay-Required`（支付码 `payment_code`） |
| `X-Out-Trade-No` | 响应 Header | JSON 里的 `out_trade_no`；重试时用 `--out-trade-no` 回传 |
| `WeixinPay.prompt` | 响应 Body | JSON 里的同名字段，指引把支付码交给 `weixinpay_pay` |

### 三种标准异常（SkillHub 契约命名）

| 标准状态 | 含义 | 本技能的处理 |
|---|---|---|
| `NOT_PAID` | 重试时服务端仍查不到这笔支付 | 带**同一订单号**继续付款或稍后重试；**不要重新下单**——新订单会另开一笔账单，可能重复扣款 |
| `REFUNDED` | 上游表示款项已退回 | 如实告知用户并**终止流程**，不要再重试、也不要重新支付 |
| `FULFILL_AND_REFUND_FAILED` | 履约失败且退款未自动完成 | 停手报人：带上 `out_trade_no` 联系商户（微信支付商户号 `1630223894`），**不要**自行重新付款 |

> **退款口径（如实）**：本服务**不自动退款**，也不会自行返回 `REFUNDED`。
> 需要退款时，凭 `out_trade_no` 联系商户（微信支付商户号 `1630223894`）处理；
> 未开始履约的足额退，已履约的不退。
>
> **结算主体**：SkillHub 商家后台绑定的微信支付入驻主体，商户号 `1630223894`；
> 单价 `0.01 元/次`（1 分），由 SkillHub 按调用量结算。



## 备注

- 关联技能：tavily-search。
- 操作细节（具体 API / CLI / 连接）已补全：见本文「具体操作」章节 与包内 `references/operations.md`。
- 通用铁律：先验证现状 → 列影响面 → 取得确认 → 再执行；不可逆或涉钱/涉密的动作用最高门禁。
