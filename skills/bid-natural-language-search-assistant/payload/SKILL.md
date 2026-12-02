---
name: bid-natural-language-search-assistant
display_name: "招投标自然语言搜索助手"
display_name_en: "Natural-Language Bid Search Assistant"
description: >-
  面向不想学习检索字段的用户，把一句口语化的招投标查询需求翻译成可执行条件：先按主体、标的、动作、范围、时间、排除六要素拆解意图，调用世舶科技招投标数据 API 的自然语言条件重写接口转成时间、关键词、主体、行业与地区条件，再把重写结果回译成人话与用户确认，随后用 AI 专用搜索取回命中公告，输出公告清单、原文链接与本次理解口径，并支持多轮追问逐步收敛。 Use when the user asks a bidding or tender question in plain everyday language — vague time words, colloquial product names or several intentions in one sentence — and wants it turned into a search, or wants to see the interpreted criteria before running it.
description_zh: "面向不想学习检索字段的用户，把一句口语化的招投标查询需求翻译成可执行条件：先按主体、标的、动作、范围、时间、排除六要素拆解意图，调用世舶科技招投标数据 API 的自然语言条件重写接口转成时间、关键词、主体、行业与地区条件，再把重写结果回译成人话与用户确认，随后用 AI 专用搜索取回命中公告，输出公告清单、原文链接与本次理解口径，并支持多轮追问逐步收敛。"
description_en: "Translates an everyday-language request about bidding and tender notices into executable search filters: breaks it down into subject, item, action, scope, time and exclusions, calls the Shibo bidding data API natural-language query-rewrite endpoint to turn the original wording into time, keyword, party, industry and region conditions, reads the rewritten conditions back to the user for confirmation, then runs the AI dedicated search and returns a notice list, original source links and the interpreted criteria, supporting multi-turn refinement."
category: business-productivity
version: 1.0.0
author: 世舶科技（武汉）有限公司
allowed-tools: Read,Bash
visibility: "public"
---

# 招投标自然语言搜索助手

## 目标

把用户一句口语化的招投标查询需求翻译成可执行的检索条件，取回命中公告，输出**公告清单 + 原文链接 + 本次理解口径**。

- **事实**：接口返回的标题、发布时间、地区、金额、信息分类、采购分类、甲乙方名称、原文链接。
- **分析**：六要素拆解、条件重写、人话回译、同义词扩展、命中规模判断与收敛建议——一律标注为推断。

两类内容必须分开标注。凡接口未返回的公司角色、金额、联系人、日期或阶段，一概不补写。

本技能只做「把口语翻译成检索并交付清单」：不做结构化条件式字段构造、不做评分推荐、不做订阅清单、不做企业画像、不做拟在建挖掘、不做报告成品。

## 服务边界（强制，不要越界）

本技能是**口语化检索的翻译层**：用户不需要知道任何字段名，只要用日常话把想找的东西说出来，本技能负责把它翻译成检索条件、把翻译结果回译给用户确认、再执行检索。

| 用户意图 | 归属 | 说明 |
| --- | --- | --- |
| 一句口语化、模糊或含多层意图的招投标查询，用户不知道用哪个字段 | **本技能** | 核心能力 |
| 想先听「我理解你要找的是…」再决定查不查 | **本技能** | 人话回译与双向确认 |
| 时间说「最近」「这阵子」「上个月」，地区说简称或俗称 | **本技能** | 归一后回译确认 |
| 已给出明确关键词、地区、时间、金额、信息分类、企业角色，要直接出清单 | 转**招投标信息实时检索**技能 | 那只以结构化条件为核心，链路更短、无需翻译 |
| 某条公告的结构化字段、完整正文、附件、原始网页 | 转**招投标信息实时检索**技能 | 那只有完整单条补齐链路 |
| 同一项目编号从招标到中标的公告串联 | 转**招投标信息实时检索**技能 | 本技能不做编号串联 |
| 按业务匹配度打分、给推荐等级、出跟进建议 | 转推荐型技能 | 本技能不评分、不推荐 |
| 订阅清单、定时提醒、推送 | 转订阅推送型技能 | 本技能不建订阅、不推送 |
| 企业工商画像、客户与供应商、联系人 | 转企业画像型技能 | 本技能不查企业画像 |
| 拟在建项目挖掘与前置介入判断 | 转拟在建型技能 | 本技能不查拟在建 |
| 中标价格基准、历史成交价区间、价格趋势 | 转价格基准型技能 | 本技能只给公告清单 |
| 分析报告、PDF、PPT、图表 | 转报告型技能 | 本技能只在会话内交付清单 |

**硬约束**：

- **理解结果必须对用户可见**：重写出的条件要先回译成一句中文给用户看，再执行检索；不得静默按自己的理解查询。
- **用户原话优先于重写结果**：重写条件与用户原话冲突时，一律以用户原话为准，并在输出里写明调整点。
- **不做条件式检索工具**：用户已给出完整结构化条件、只想直接出清单时，转**招投标信息实时检索**技能，不要在本技能里复刻一套字段构造。
- **口语俗称保留原词**：俗称一律以用户原词为首选检索词，同义词只作扩展并标注为推断，不得用推断词替换用户原词。
- **未命中不等于不存在**：`total=0` 时如实说「本次检索未命中」，并给放宽建议，不得解释为现实中不存在相关项目。

---

## 密钥 API Key 获取、使用与 API 服务地址

按以下顺序处理：

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 `https://gate.gov-bid.com`。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ 获取密钥，或直接提供已有密钥。如需协助，可联系世舶科技商务人员☎️张瑛，电话 18986107388。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错、查询结果或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。用户明确要求仅本次使用、不保存或删除已保存密钥时，以用户要求为准。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。不得将密钥写入 `SKILL.md`、接口参考文档、普通日志或其他公开文件。
7. 如果当前平台不支持安全持久化或保存失败，继续在当前会话中使用用户提供的密钥，并简短说明本次未能长期保存；不得因保存失败中断本次查询。
8. 接口返回额度不足、余额不足或套餐不可用等信息时，停止继续消耗调用，并提示用户前往 https://console.api.gov-bid.com/bbiao-gateway/package 充值或购买套餐。

## 调用约定

- **成功判定**：`code=200` 且 `subCode=0000000000`。列表总数在 `data.total`，明细在 `data.data`，翻页看 `data.hasNext`。
- **时间窗必填**：`startDate` 与 `endDate` 为必填，格式 `yyyy-MM-dd` 或 `yyyy-MM-dd HH:mm:ss`。
- **重写是多阶段任务**：`status` 依次可能为 `processing`（处理中）、`search_rewrite_done`（条件重写完成）、`area_code_done`（地区解析完成）、`industry_done`（行业推理完成）、`completed`（全部完成）、`failed`（失败）。只有 `completed` 才拿得到完整条件，中间态不要当作最终结果。轮询按 2 秒间隔，最多 3 次，不要重复提交同一请求。
- **分页上限**：AI 专用搜索单页不超过 100 条，标准搜索单页不超过 50 条；分页只用 `pageId` 与 `pageNumber`，不要混用 `pageNo`/`pageSize`。
- **先探命中规模**：取明细前先用 `pageNumber=0` 只拿 `total`；命中超过 500 条时先报告总量与收敛建议，不要盲目翻页消耗额度。
- **单次取数上限**：连续翻页最多 10 页；超出时如实说明「本次只取前 N 条」，不得把样本说成全量。
- **展示前清理**：标题与摘要中的 HTML 高亮标签可清理，但保留原始值用于追溯。
- **禁止行为**：不得编造接口、参数名或字段；不得构造 `id` 与 `publishTime`（只能用列表返回值）；不得在完整请求 URL 中回显密钥。

## 首次交互与渐进式引导

引导只用于提高理解准确率，不得成为开始查询的门槛。

用户已给出标的、地区、时间或主体等任一可检索信息时，**先拆解再回译确认，不追问**。

用户只说「帮我查查标讯」「找找招标信息」这类没有实质内容的话时，只问一个问题：

> 请告诉我你想找什么：什么产品或服务、在哪个地区、大概什么时间段。给多少我用多少，不用全给。

交互规则：

- 最多进行一次集中引导，不得逐项连续追问。
- 用户说「直接查」「随便查」「按默认的来」时，立即用默认条件执行。
- 用户只补充一项时，用已有信息立即执行，不追问剩余项。

### 默认条件

用户未给出的字段采用以下默认值，并在「本次理解口径」里明确说明：

| 字段 | 默认值 |
| --- | --- |
| 时间窗 | 最近 30 天（说「实时」「最新」时收窄为最近 7 天，说「今天」时取当天） |
| 地区 | 全国 |
| 信息分类 | 全部 |
| 采购分类 | 全部 |
| 金额 | 不限 |
| 清单条数 | 20 |
| 排序 | 按 `publishTime` 倒序 |

## 口语到条件的翻译规则

### 1. 先拆六要素

拿到一句口语需求，先按六个要素拆开，缺哪项走默认值或追问：

| 要素 | 用户话里的典型形态 | 落成什么条件 |
| --- | --- | --- |
| 主体 | 谁在买、谁在卖、或不指定 | `partAName` / `partBName` / `companyName` |
| 标的 | 产品或服务名称、行业俗称 | `keyword` 加同义扩展 |
| 动作 | 采购、招标、中标、签合同、有意向 | `projectClassID` |
| 范围 | 地区说法、行业说法 | `areaName` / `industryCode` |
| 时间 | 模糊时间词 | `startDate` / `endDate` |
| 排除 | 「不要」「排除」「除了…」 | `excludeKW` |

主体角色不确定时用 `companyName`，并说明这只能证明「该企业出现过」，不得据此认定它是甲方或乙方。

### 2. 模糊时间归一

| 用户原话 | 归一为 |
| --- | --- |
| 最近、这阵子、近期、这一个月 | 最近 30 天 |
| 最新、刚发布、这两天、这几天 | 最近 7 天 |
| 今天 | 当天 00:00:00 至 23:59:59 |
| 上个月、上月 | 上一个自然月首日至末日 |
| 这季度、本季度 | 当季首日至今日 |
| 年初、年后、年前 | 当年 1 月 1 日至今 |
| 开春 | 当年 3 月 1 日至 5 月 31 日 |
| 半年 | 最近 180 天 |

归一后必须在回译句里写出**具体起止日期**，不要只写「最近一个月」。

### 3. 口语俗称与同义词

- 俗称一律**保留用户原词**作为首选检索词，不得替换。
- 同义扩展只作 `keyword` 的竖线补充，必须来自采购通用表达，并标注为**推断**。
- 用户本身做维修、培训、租赁等业务时，不得默认把这些词放进 `excludeKW`。
- 不要让 `keyword` 塞入「项目」「工程」「服务」这类过宽词单独检索。

### 4. 人话回译（强制，每次检索前都做）

把重写结果翻回一句中文，格式固定为：

> 我理解你要找的是：**{谁}** 在 **{地区}** 的 **{标的}** **{动作}**，时间 **{起止日期}**，**{排除项}**。

- 不得把字段名、编码或 JSON 原样抛给用户看。
- 回译结果与清单一起输出在「本次理解口径」一节，作为可追溯依据。
- 重写接口返回的 `searchStartTime`、`searchEndTime`、`subjects`、`projectClassIds`、`purchaseTypeId`、`projectMoneyMin`、`projectMoneyMax`、`areaCode`、`industryCodes` 要逐项对应到中文。

### 5. 多轮澄清

- 一次只问最关键的一个缺口，不逐项连续追问。
- 用户补一项即用已有信息执行，不追问剩余。
- 用户说「按你说的来」即用默认值执行，并把默认值写进口径表。
- 用户改口时以**最后一次**说法为准，并在口径表里写明「已按最新说法调整」。

## 执行流程

### 第 1 步：取密钥与服务地址

按「密钥 API Key 获取、使用与 API 服务地址」一节处理。没有密钥就**停止调用**，不要把请求发出去。

### 第 2 步：口语拆解

按「口语到条件的翻译规则」把用户原话拆成六要素，标出缺失项。

### 第 3 步：调用条件重写接口

调用 `/bid/aiSearchSubmitPolling`，只传 `userQuery`，尽量保留用户原话：

```json
{"userQuery": "最近一个月武汉医院采购的病床项目，排除维修"}
```

- 返回 `data.requestKey` 与 `data.status`。状态机为 `processing` → `search_rewrite_done` → `area_code_done` → `industry_done` → `completed`，失败为 `failed`。按 2 秒间隔轮询，最多 3 次，不要重复提交同一请求。
- `status=completed` 时才取完整条件；进入 `failed`，或 3 次轮询后仍未 `completed`，把手头已有条件当作**不完整**处理，走第 4 步手工补齐。
- `status=completed` 时，从 `data.searchCondition` 取时间、主体、分类与金额，从 `data.areaCode` 取地区编码，从 `data.industryCodes` 取行业编码。
- `status=failed` 或多次轮询仍未完成时，**退回第 4 步手工构造条件**，并在输出里说明「自然语言条件重写未完成，本次使用手工构造条件」。

### 第 4 步：人话回译与确认

按「人话回译」格式把条件翻回一句中文。发现重写结果与用户原话冲突时，**以用户原话为准**，并记下调整点。

用户已给足信息时，回译与检索可在同一轮完成，回译结果随清单一起给出；只有用户明确说「先给我看看你怎么理解的」时才停下来等确认。

### 第 5 步：执行检索

按「重写是否拿到完整条件」选接口——两个搜索接口的参数体系不同，**选错参数名会直接查空**：

| 情形 | 用哪个接口 | 条件怎么来 |
| --- | --- | --- |
| 重写 `status=completed`，拿到 `areaCode` 编码、`projectClassIds`、`purchaseTypeId`、金额区间 | `/bid/searchProjectApi` | 重写结果正是它的参数口径，直接映射即可（`projectClassIds` → `projectClassID`） |
| 重写未完成或失败，或用户原话里就是地区名、类别名、企业名 | `/bid/SearchProjectForAI` | 用六要素拆解结果：地区名进 `areaName`、类别名进 `className`、标的进 `keyword` |
| 用户自己给出了精确编码、分类 ID、金额区间 | `/bid/searchProjectApi` | 按用户原值 |

⚠️ **两个搜索接口的参数体系不同，不可混用**（本技能最容易踩的坑）：

| 维度 | `/bid/SearchProjectForAI` | `/bid/searchProjectApi` |
| --- | --- | --- |
| 时间 | `startDate` / `endDate`（必填） | 同 |
| 关键词 | `keyword` / `inCludeKW` / `excludeKW` | 同 |
| 信息分类 | `className` 中文名：全部信息／招标信息／中标信息／合同信息／采购意向／拍租信息 | `projectClassID` 数字 ID 逗号分隔，`-100` 为全部 |
| 采购分类 | 无此参数 | `purchaseTypeID`，`-100` 为全部 |
| 地区 | `areaName` 中文地区名 | `areaCode` 的 6 位编码列表 |
| 行业 | 无此参数 | `industryCode` 的一至三级编码列表 |
| 企业 | 只有 `companyName` | `partAName` / `partBName` / `agentName` / `companyName` |
| 金额 | 无此参数 | `projectMoneyMin` / `projectMoneyMax`（单位：元） |
| 搜索类型 | 无此参数 | `searchType`（必填） |
| 单页上限 | 100 | 50 |
| 响应甲乙方 | `partAInfo` / `partBInfo` / `agencyInfo`（对象数组，取 `.name`） | `partANameList` / `partBNameList`（字符串数组） |
| 响应地区 | `areaName`（形如「省：湖北省 市：武汉市」） | `proviceCode` / `cityCode` / `countyCode` |
| 响应分类 | `newsTypeName` / `projectClass` / `purchaseType`（中文名） | `projectClassID` / `purchaseTypeID`（ID） |

重写接口返回的是**标准搜索口径**（`areaCode` 编码、`projectClassIds` 数字 ID）；要用 AI 专用搜索时必须换成 `areaName` 与 `className`，不要直接把编码或 ID 塞进去。

行业不明确时先调用 `/bid/industryReasoning` 把行业短语映射成行业编码候选，把候选路径展示给用户后再选择，不要凭空编造行业编码。

### 第 6 步：先探命中规模

发一次 `pageNumber=0` 的请求，只读 `data.total`：

- `total = 0`：回报「本次检索未命中」，并给放宽建议（扩大时间窗、去掉必含词、换同义词）。**未命中不等于现实中不存在相关项目。**
- `1 ≤ total ≤ 500`：取明细。
- `total > 500`：先停下，报告总量与收敛建议，等用户选择收窄再取数。

### 第 7 步：分页取明细

- AI 专用搜索每页 100 条，标准搜索每页 50 条，从 `pageId=1` 开始。
- 按 `data.hasNext` 判断是否继续，最多 10 页。
- 记录实际取回条数，用于「本次理解口径」的条数说明。

### 第 8 步：输出

按「输出格式」给出口径表、清单与本次调用的接口。

### 失败与异常分支

| 情况 | 处理 |
| --- | --- |
| 缺少 API Key | 停止调用，按密钥段落第 3 条引导获取密钥 |
| 鉴权失败 | 核对密钥与请求地址是否带 `key` 参数；不要重试超过 1 次 |
| 额度不足、余额不足、套餐不可用 | 停止继续消耗，按密钥段落第 8 条引导充值或购买套餐 |
| 日期格式错误 | 改为 `yyyy-MM-dd` 或 `yyyy-MM-dd HH:mm:ss` |
| 重写接口超时 | 回报 `requestKey` 与当前 `status`，退回手工构造条件并在输出里说明 |
| 参数名写错 | 逐项核对 `pageId`/`pageNumber`；这两个与 `pageNo`/`pageSize` 不是同一套 |
| 业务状态失败 | 回报 `code`/`subCode`/`msg`/`subMsg` 原文，**不得生成模拟数据** |

## 接口

本技能使用以下 6 个接口与 1 份公共码表。确定接口后再读取对应文档，不要一次性全读。

所有请求使用 UTF-8 JSON POST，地址形如：

```text
POST https://gate.gov-bid.com/outer-gateway/bid/{接口名}?key=***
Content-Type: application/json; charset=utf-8
```

| 接口 | 地址 | 接口文档 | 用途 |
| --- | --- | --- | --- |
| AI 搜索条件重写 | `/bid/aiSearchSubmitPolling` | @references/aiSearchSubmitPolling.md | 把用户原话重写成时间、主体、分类、金额、行业与地区条件 |
| AI/Agent 专用搜索 | `/bid/SearchProjectForAI` | @references/SearchProjectForAI.md | 用户原话含地区名、类别名、企业名时的自然语言友好检索 |
| 招中标信息搜索列表 | `/bid/searchProjectApi` | @references/searchProjectApi.md | 重写拿到编码与分类 ID 条件时使用（参数口径与重写结果一致） |
| AI 行业搜索 | `/bid/industryReasoning` | @references/industryReasoning.md | 把行业短语映射为国家统计局行业编码候选 |
| 招中标结构化详情 | `/bid/getZTBStructreDetail` | @references/getZTBStructreDetail.md | 用户要看某条公告的金额、主体、联系人时按需补齐 |
| 获取采集源网址 | `/bid/getCollectUrl` | @references/getCollectUrl.md | 取公告的原始发布网页，读 `returnValue` |
| 公共参数与码表 | — | @references/common-parameters.md | 服务地址、信息分类、采购分类、行业与地区码表 |

单条补齐时用列表返回的 `id` 与 `publishTime`，**不要自行构造**。本技能不做项目编号串联与附件补齐——那两项转**招投标信息实时检索**技能。

## 输出格式

### 本次理解口径（先写，再给清单）

固定两段。

第一段，回译句：

> 我理解你要找的是：**{谁}** 在 **{地区}** 的 **{标的}** **{动作}**，时间 **{起止日期}**，**{排除项}**。

第二段，逐项条件表：

| 维度 | 本次取值 | 来源 |
| --- | --- | --- |
| 用户原话 | 原样引用 | 用户 |
| 主体 | … | 用户 / 推断 |
| 标的与扩展词 | … | 用户 / 推断 |
| 动作（信息分类） | … | 用户 / 默认 |
| 地区 | … | 用户 / 默认 |
| 时间起止 | 写具体日期 | 用户 / 推断 |
| 金额区间 | … | 用户 / 默认 |
| 排除项 | … | 用户 |
| 命中总数 | … | 接口 |
| 实际交付条数 | … | 接口 |

凡接口未返回或由本技能推断的项，必须在「来源」列标明。

### 公告清单（主体）

| 序号 | 标题 | 发布时间 | 地区 | 金额 | 信息分类 | 采购分类 | 甲方 | 乙方 | 原文链接 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

- 标题清理 HTML 高亮标签后展示。
- 金额取 `projectMoney` 原值（如 `49.77万`），为空写「未返回」。
- 甲乙方按接口取不同字段：标准搜索取 `partANameList` / `partBNameList`（字符串数组）；AI 专用搜索取 `partAInfo` / `partBInfo` / `agencyInfo` 的 `.name`。多个用「、」连接；为空写「未返回」。
- 地区按接口取不同字段：标准搜索由 `proviceCode` / `cityCode` 映射为中文，映射不到时原样给编码；AI 专用搜索直接取 `areaName`（形如「省：湖北省 市：武汉市」）。
- 信息分类按接口取不同字段：标准搜索由 `projectClassID` 映射；AI 专用搜索直接取 `newsTypeName`。
- 原文链接优先用列表返回的 `collectUrl`；只有 `id` 时调用 `/bid/getCollectUrl` 取 `returnValue`。
- 每条带序号，便于用户说「第 3 条要详情」。

状态标签：事实用 ✅，推断用 🟡，未返回用 ⚪。

### 本次调用的接口（固定输出）

| 接口 | 用途 | 调用次数 |
| --- | --- | --- |

写在清单之后，供用户核账与复用检索链路。

### 结论边界

- 没有翻完全部分页时，写明「本次仅取前 N 条，未覆盖全量」。
- 只有 `total` 没有明细时，只能报告数量，不得描述内容。
- 未命中时写「本次检索未命中」，并说明这是检索结果而非现实结论。
- 重写接口失败而改用手工条件时，必须写明这一降级事实。

## 数据与分析边界

- 接口返回的事实与本技能的拆解、回译、扩展必须分开标注，推断要写出依据。
- 不补写接口未返回的公司角色、金额、联系人、日期或项目阶段。
- 列表接口只返回摘要字段，需要完整内容必须追加调用详情接口，不得用摘要推断正文。
- 同义扩展会改变检索面，必须让用户看得见；用户不认可扩展词时按用户原词重查。
- `companyName` 命中不代表该企业是甲方或乙方；确认角色必须查结构化详情。
- 未取全量分页时，不计算、不宣称任何市场份额、排名或增长率。
- 使用企业联系方式时，提醒用户遵守适用的隐私、营销与通信规则。

## 回答后引导

交付清单后，给一到两个自然的后续动作，不要用引导替代本次交付：

- 口径偏宽或命中过多：建议收窄时间窗、补地区或加排除词后重查，并说明改哪一项最有效。
- 看到某条公告：建议查看结构化详情或原始公告网页。
- 命中结果含采购意向或公开招标：建议跟踪报名截止与开标时间。
- 用户对结果不满意：建议先把回译句改对再重查——多数不准来自理解偏差而非数据本身。
