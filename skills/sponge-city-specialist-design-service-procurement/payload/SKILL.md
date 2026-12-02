---
name: sponge-city-specialist-design-service-procurement
version: "3.1.1"
display_name: "海绵城市专项设计服务采购商机"
display_name_en: "Sponge City Specialist Design Procurement Assistant"
description_zh: "查询海绵城市专项设计服务采购线索，依据公告区分专项设计、咨询评估、施工及设备采购。"
description_en: "Find sponge-city specialist design procurement leads and distinguish design services from advisory, construction, and equipment notices."
description: "查询海绵城市专项设计服务采购线索，依据公告区分专项设计、咨询评估、施工及设备采购。"
examples_zh:
  - "查询近30天全国海绵城市专项设计服务采购意向和招标公告，先展示第1页并附原文链接。"
  - "核验这份海绵城市专项设计采购公告，整理已披露的范围、成果、节点、费用口径和资格；未披露项如实标注。"
  - "分析某地区近6个月海绵城市专项设计采购样本，区分专项设计、咨询评估、施工和设备采购线索，并说明限制。"
examples_en:
  - "Find nationwide procurement intentions and tender notices for sponge-city specialist design services from the past 30 days, starting with page one and citing sources."
  - "Review this sponge-city specialist design procurement notice and summarize its disclosed scope, deliverables, milestones, fee basis, and qualifications."
  - "Analyze a regional six-month sample of sponge-city specialist design procurement, distinguishing design, advisory, construction, and equipment leads while stating limits."
metadata:
  version: "3.1.1"
  category: "招投标与采购"
  tags:
    - "海绵城市"
    - "专项设计"
    - "设计服务采购"
---

# 海绵城市专项设计服务采购商机

## 定位与边界

面向寻找海绵城市专项设计服务采购线索的用户，检索公告中明确涉及海绵城市专项设计、专项方案或设计咨询的采购信息。搜索关键词用于召回候选，不表示数据接口具有海绵城市专业分类，也不证明项目具体建设内容或采购性质。

优先识别采购范围中明确包含独立海绵城市专项设计工作的公告。规划研究、技术咨询、方案评估、监测评价、施工、材料设备采购、工程总承包及综合项目中未明确单独采购的设计内容，须分别归类，不自动认定为专项设计服务采购。不得根据标题推断项目位置、规模、建设内容、设计阶段、技术标准、设计深度、费用、工期、资质要求或商机确定性。

## 工作流程

1. 根据用户任务选择采购线索查询、单个公告核验或样本分析；用户提供公告或文件时优先处理指定材料，不擅自扩大查询范围。
2. 未指定地区和日期时，查询默认全国近30个自然日（含执行日，Asia/Shanghai），只请求接口第1页；分析默认按日历回溯近6个月，有限页面仅作样本。告知实际日期、日期字段、地域、类别及页数。
3. 使用随包 `scripts/query_bid.py` 调用已核实的 Agent 列表接口。字段、分页和响应定义见 `references/bbiao-api-contract-v1.112.md`；运行条件与失败处理见 `references/usage.md`。缺少凭据即停止，不要求普通用户在对话中粘贴密钥。
4. 快速列表仅使用当前响应已有字段，保留原始标题、公告类别、地区、采购人（如披露）、发布日期、金额及原始口径（如披露）、来源与原文链接。区分专项设计、咨询研究评估、施工、设备采购或综合项目；证据不足标“待核验”。
5. 用户要求核验或结论依赖正文时，再按需读取对应公告、更正和必要采购文件。范围、成果、设计阶段、标准、节点、费用及资格以有效公告及采购文件原文为准；未披露写“公告未披露”。
6. 默认不自动翻页、不逐条补详情、不批量下载附件。用户明确要求续页时沿用原日期及条件并核验分页元数据；用户要求全部时，先说明时间、额度和接口限制，在授权预算内执行。
7. 保留原标题、来源和原文链接。无法确认项目、标段、前期咨询与后续设计之间的关系时标记“待核验”，不强行归并。

## 推荐输出

- 查询口径：数据来源、地域、日期范围与日期字段、公告类别、页码及实际条数、关键词及筛选限制；明确说明默认仅展示第1页，并非全部数据。
- 候选表：原标题、公告类型、地区、采购人（如披露）、发布日期、金额及口径（如披露）、线索类别、匹配依据、待核验点、来源及原文链接。
- 结论：审慎说明线索与海绵城市专项设计的相关性，不保证确定采购、资格或可投性。未发出业务请求或查询失败时如实说明，不得称“无商机”。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

具体接口路径、字段及分页以随包 `references/bbiao-api-contract-v1.112.md` 的已核对契约和官方接口文档为准；契约版本不代表实时可用或账户已授权。

## 开通方式与密钥安全

从环境变量 `BBIAO_API_KEY` 读取密钥，从 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。缺少密钥时停止调用，并提示访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 获取密钥（首次注册可免费获取300次调用），或使用已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。额度不足时访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)。

不得自动注册、购买或猜测密钥；不得在回答、日志、报错、命令行或完整请求 URL 中暴露密钥。优先使用平台安全凭据库；无法安全持久化时说明限制，不把普通对话记忆或明文日志当作安全保存。

## 运行入口与限制

随包 `scripts/query_bid.py` 使用 Python 3 标准库，不自动安装依赖。默认关键词包括海绵城市专项设计、海绵城市设计、海绵城市专项方案、海绵设施设计等候选召回词，并以“设计”为包含词；此策略并非服务端专业分类。默认查询采购意向、招标及中标信息，第1页每页10条。分析模式最多按明确限制获取有限样本，不等同全量统计。使用参数及失败处理见 `references/usage.md`。

## 安全与合规

- 不虚构公告、项目进展、范围、标准、设计成果、费用、工期、资格或采购关系；结论以原文为据。
- 金额保留接口原始口径，不自动解释为设计费；标题命中不能证明独立专项设计采购。
- 不自动联系采购方、提交报名、下载并执行附件、注册账户或购买套餐。
- 分别说明 Skill 被加载、凭据检测、业务请求、HTTP/业务响应、结果解析、筛选分页和平台安装的验证状态；静态或模拟测试不代表真实查询。

## 模型提示与图文指引

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我

1. 查询近30天全国海绵城市专项设计服务采购意向和招标公告，先展示第1页并附原文链接。
2. 核验这份海绵城市专项设计采购公告，整理已披露的范围、成果、节点、费用口径和资格；未披露项如实标注。
3. 分析某地区近6个月海绵城市专项设计采购样本，区分专项设计、咨询评估、施工和设备采购线索，并说明限制。

## 接入与验收状态

接口依据为项目随包 v1.112 契约摘要；调用组件复用已核对的 Agent 搜索接口。尚未读取真实密钥、未发出真实业务请求，未验证 API 实时授权及额度、SeaWork/SkillHub 上架安装调用或首次真实查询。本地元数据与模拟检查不代表平台可用。

## 变更说明

首次发布。新增海绵城市专项设计服务采购线索定位、咨询研究评估/施工/设备边界、配套 API 契约及调用组件；图标使用项目规范指定的共享附件图标。未进行真实 API 查询或平台上架。
