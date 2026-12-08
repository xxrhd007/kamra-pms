<p align="center">
  <a href="README.md">English</a> · <b>简体中文</b>
</p>

<p align="center">
  <img src="branding/png/kamra-mark-512.png" width="96" alt="Kamra，免费开源的酒店 PMS" />
</p>

<h1 align="center">Kamra PMS：免费开源的酒店 PMS</h1>

<p align="center">
  <b>别再为酒店软件付租金了。</b><br/>
  一套完整的物业管理系统，面向酒店、度假村、别墅和短租业务。<br/>
  没有授权费，不按房间计价，续费也不涨价。软件和数据永久归你所有。<br/>
  而且它天生为 AI 准备：Claude 或 ChatGPT 可以在和员工相同的规则下上前台值班。
</p>

<p align="center">
  <a href="https://demo.kamrapms.com"><img src="https://img.shields.io/badge/demo-live-1E7B4F?style=flat-square" alt="在线演示" /></a>
  <a href="https://github.com/Kamra-PMS/kamra-pms/releases/latest"><img src="https://img.shields.io/github/v/release/Kamra-PMS/kamra-pms?style=flat-square&label=release" alt="最新版本" /></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square" alt="Apache-2.0" /></a>
  <img src="https://img.shields.io/badge/licence%20fee-%240%20forever-1E7B4F?style=flat-square" alt="授权费：永久 $0" />
  <a href="https://cloud.frappe.io/marketplace/apps/kamra"><img src="https://img.shields.io/badge/Frappe%20Cloud-Marketplace-ed8936?style=flat-square" alt="Frappe Cloud 应用市场" /></a>
  <a href="https://github.com/Kamra-PMS/kamra-pms/stargazers"><img src="https://img.shields.io/github/stars/Kamra-PMS/kamra-pms?style=flat-square" alt="GitHub 星标数" /></a>
  <a href="https://www.youtube.com/@KamraPMS?sub_confirmation=1"><img src="https://img.shields.io/badge/YouTube-subscribe-FF0000?style=flat-square&logo=youtube&logoColor=white" alt="订阅 YouTube 频道" /></a>
</p>

<p align="center">
  <a href="https://demo.kamrapms.com"><b>试用在线演示</b></a> ·
  <a href="#install"><b>免费安装</b></a> ·
  <a href="https://kamrapms.com/compare/"><b>对比其他 PMS</b></a> ·
  <a href="https://kamrapms.com/docs/"><b>文档</b></a> ·
  <a href="https://www.youtube.com/@KamraPMS?sub_confirmation=1"><b>视频</b></a>
</p>

![Kamra 的"今日"页面：到店、离店、关键指标、房态板和在住客人](docs-site/public/img/front-desk/today.png)

---

## 你还要为 PMS 授权费再付多少年？

大多数酒店每年都要为同一套软件，再向 PMS 厂商付一次钱。账单随着每一间新增的房间、每一个开启的模块一起增长，续约时还往往要涨价，到最后你却什么都留不下。想把数据导到自己手上、要为某个新工具开一个 API、或者想在每周的某个时段让 AI 上前台？这些通常又是另一笔费用、另一份报价，或者一句"在路线图上了"。

PMS 是整个酒店赖以运转的系统，它本该属于酒店自己。

Kamra 就是这样一套 PMS。它以 Apache-2.0 开源，所以每一项功能都在免费版里：没有版本分级，没有锁死的模块，不按房间数或用户数收费。你可以自托管、部署在 Frappe Cloud，或者让我们帮你托管。哪天你不想用了，代码和数据都跟着你走。

| | 典型的授权式 PMS | Kamra |
|---|---|---|
| **授权费** | 每年都要付，年复一年 | **0**，永久 |
| **价格上涨取决于** | 房间数、用户数、物业数、模块数 | 什么都不会让它涨。10 间房或 500 间房，同样的授权：免费 |
| **续费** | 新价格由厂商说了算 | 无需续费 |
| **你的数据** | 在厂商的服务器上；导出可能受限 | 你自己的数据库、你自己的服务器，任意数据表都能导出 |
| **集成与 API** | 常常要额外收费，或只对合作伙伴开放 | 560+ 个 REST 接口，全部包含 |
| **AI** | 一个聊天机器人插件，或者一页路线图 PPT | 内置助手，以及今天就能给 Claude 和 ChatGPT 用的受治理 MCP 层 |
| **厂商改主意时** | 你只能按他们的时间表迁移 | 你继续运行手上已有的代码，任何人也都能为它提供支持 |

**到底什么要花钱？** 说实话：一台用来运行的服务器（你自己的机器、一台小 VPS，或者 Frappe Cloud），以及——如果你需要的话——由我们或[合作伙伴](https://kamrapms.com/partners/)提供的部署、迁移、培训和支持。AI 调用由你自己选择的服务商计费，我们不加成。这些都不是授权费，需不需要由你决定。我们如何维持这个项目：[kamrapms.com/how-kamra-makes-money](https://kamrapms.com/how-kamra-makes-money/)。

**开源对酒店来说安全吗？** 你的客人数据放在你自己掌控的服务器上，而不是厂商共享的云里。代码是公开的，所以任何人都能审阅——而且确实有人在审：每个 PR 都会跑 Semgrep 安全规则和一大套酒店业务流程检查（重复预订、账单金额计算、税费、物业隔离），外部研究者也私下报告过问题，问题修复后我们还公开致谢（见[安全](#security)）。访问权限按物业做角色隔离，员工和 AI 的每一次变更都会记录是谁、做了什么、为什么。

[![在 GitHub 上给 Kamra 点星](https://img.shields.io/badge/%E2%AD%90%20Star%20Kamra-help%20other%20hotels%20find%20it-1C3F38?style=for-the-badge)](https://github.com/Kamra-PMS/kamra-pms/stargazers)
[![订阅 Kamra PMS 的 YouTube 频道](https://img.shields.io/badge/Subscribe%20on%20YouTube-setup%20walkthroughs%20and%20feature%20videos-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@KamraPMS?sub_confirmation=1)

---

## 从 eZee、Cloudbeds、IDS、Opera 或其他 PMS 迁移过来

- **把预订一起带走。** CSV 导入，内置 eZee 和 Cloudbeds 导出的预设格式，其他系统有自动模式。先预览，再导入。
- **继续用你的渠道管理器。** Kamra 对接 Channex.io、STAAH 和 AioSell，所以 Booking.com、Expedia、Airbnb 等 OTA 的订单照常进来。
- **按清单上线。** 期初余额、员工与角色、税费设置，以及一份[上线清单](https://kamrapms.com/docs/go-live)。
- **需要帮忙也有。** 我们的[实施服务](https://kamrapms.com/implementation/)或本地[合作伙伴](https://kamrapms.com/partners/)可以按固定报价完成迁移、部署和培训。

与其他系统逐项对比：[Kamra vs Mews、Cloudbeds、Apaleo、OPERA、eZee](https://kamrapms.com/compare/)。

---

## Kamra 能做什么

下面所有功能都在免费开源版中提供。

**前台**
- "今日"页面：到店、离店、在住客人、待结余额和实时房态板。
- 单屏散客入住、带每位客人证件的引导式入住、团队入住，以及通过链接完成的线上自助入住。
- 时间轴图（tape chart）和日历：从空白格直接预订、换房、延长或缩短住宿。
- 团队管理：分房单、团队价、押金和报价单；跨多家物业的中央预订。

**客房部**
- 面向主管的房态板（Room Board），以及面向楼层员工的手机端应用（`/hk`）：认领房间、开始打扫、拍照完成。
- 带截止时间和逐级升级的任务，以及带 SLA 报表的客人需求工单。
- 客人洗衣从收取到入账、迷你吧入账、失物招领、交接班。

**账务与财务**
- 账单（folio）支持逐行税率、拆分与分账（公司付房费、客人付酒吧消费）、支付链接和安全押金。
- 收银台、班次报表、备用金和货币兑换台；账单可以用另一种货币支付并显示金额。
- 日结（夜审）集中在一页：只看需要你处理的事项，一个"关闭"按钮，以及可把每张表导出为 CSV 的审计包；它也会在 03:00 自动运行。
- 应收账款做成一个工作队列：逾期与超额筛选、账龄、对账单，以及一次性给多家公司开月结账单。
- 账目核对：告诉你账单与总账是否一致；此外还有应付账款、损益表和资产负债表。

**餐厅 POS、餐饮与宴会**
- 餐厅 POS，带桌位图、挂账到房间账单、厨房显示系统（KDS）和网络厨房打印机。
- 厨房库存和配方，下单时自动扣减。
- 宴会从询价到报价、宴会执行单（BEO）、收款与结算，并配有场地日程表。

**收益与报表**
- 房型、价格计划、季节、餐标、代金券、协议公司价和价格护栏。
- 经理速报、单店与组合看板（入住率、ADR、RevPAR）、预算对比实际。
- 自定义报表构建器，可保存并邮件发送，以及按部门打包的报表集。

**预订引擎与短租**
- 你自己的零佣金预订页 `/book`，实时房价、附加项目、即时确认或"提交预订申请"。
- 别墅和度假屋：以房间或整栋为单位销售的房源目录，清洁费和可退押金。
- 渠道管理器适配器：Channex.io、STAAH 和 AioSell。Channex 只推送发生变化的日期。

**AI 与 MCP**
- Kamra Agent 内置助手，提供办理入住、收款、开账单等操作卡片。
- 178 个 MCP 工具，适用于 Claude、ChatGPT 或任何 MCP 客户端。见[用 AI 运营酒店](#run-your-hotel-with-ai)。

员工界面提供英语、德语、西班牙语、阿拉伯语（从右到左）、葡萄牙语（巴西）、印尼语、菲律宾语、越南语、斯瓦希里语、印地语、泰米尔语、卡纳达语和简体中文。逐模块介绍及截图：[功能](https://kamrapms.com/docs/features)。

---

## 用 AI 运营你的酒店

**为什么说"首个"：** [Kamra 1.0](https://github.com/Kamra-PMS/kamra-pms/releases/tag/v1.0.0) 于 2026 年 7 月 5 日发布，同时做到开源、免费、由 MCP 驱动。我们不知道有哪个开源 PMS 更早地把这三件事同时做到。MCP（Model Context Protocol）是一套开放标准，让 AI 助手能够调用系统的工具——在这里，它拥有的权限和一名员工相同。

![Kamra Agent：带有入住卡片以及退房、收款、开账单、免押金操作按钮的回复](docs-site/public/img/ai/agent-cards.png)

- **Kamra Agent** 内置且默认开启。可使用来自 OpenAI、Gemini、Groq、OpenRouter、Ollama、Azure 或任何兼容 OpenAI 的服务商的密钥。没有加价：请求直接由你的服务器发往你的服务商。
- **支持 Claude 和 ChatGPT 的 MCP。** 打开 **Kamra Agent → 连接你的 AI**，点击 **Connect Claude**，或在 ChatGPT 中把你站点的 `/mcp` URL 添加为连接器。Claude Code 同样可用：

  ```bash
  claude mcp add --transport http kamra https://pms.yourhotel.com/mcp
  ```

- **唯一写入通道。** 前台界面、REST API、Kamra Agent 和 MCP 客户端调用的都是同一批受治理的函数。每次调用都会校验操作人的角色和所属物业，每次变更都会写入活动日志，记录是谁、做了什么、为什么。
- **价格永远来自 Kamra。** 报价、税费、押金和可售房量都由 Kamra 的定价代码计算。AI 可以请求报价或入账，但它从不自己编造数字，价格护栏会拒绝超出上下限的任何数值。
- **由你决定谁能用。** 酒店管理员可以给每个人授予 MCP Read 或 MCP Manage 权限，可以把某家物业设为对 AI 只读，也可以屏蔽单个工具。

指南：[接入你的 AI（MCP）](https://kamrapms.com/docs/ai-and-mcp) · [MCP 工具参考](https://kamrapms.com/docs/mcp-tools) · [REST API 参考](https://kamrapms.com/docs/api-reference)

Kamra 由 [HeyKoala](https://heykoala.ai)（Koala AI Solutions Pvt Ltd）开发和维护。HeyKoala 也为酒店提供托管的 AI 服务，例如客人电话和 WhatsApp；这些是独立且可选的，Kamra 完全不依赖它们也能完整运行。

---

## 国家包：内置税务与合规

物业所在的国家决定启用哪个国家包。国家包负责税费、发票措辞、证件类型、支付方式、隐私声明，以及任何仅限该国的集成，因此一个国家的集成永远不会出现在另一个国家的界面上。

| 国家/地区 | 要点 |
|---|---|
| 印度 | 按房价档位征收 GST，CGST + SGST 或 IGST，GSTR-1 导出，Razorpay 和 Cashfree 支付链接，Form C |
| 沙特阿拉伯 | VAT 15%，市政费，ZATCA 第一阶段带二维码的电子发票，Shomoos 登记 |
| 阿联酋 | VAT 5%，市政费，税务发票上显示 TRN |
| 德国 | 住宿增值税 7%，发票上显示 USt-IdNr. |
| 马来西亚 | 客房与餐饮 SST，旅游税提示 |
| 泰国 | VAT 7%，服务费单独列示 |
| 印度尼西亚 | 地方酒店税（PB1 / PBJT） |
| 菲律宾 | VAT 12%，TIN，比索。老年人和残障人士折扣由国家包计算，由人工入账 |
| 巴西 | ISS，BRL，CNPJ / CPF，NFS-e 参考号 |
| 尼加拉瓜 | IVA 15%，NIO |
| 中国 | 支付宝和微信支付，CNY。从物业设置取统一税率 |
| 其他国家/地区 | 从物业设置取统一税率 |

税率都是默认值，可以按物业或房型调整。新增一个国家只需要一个 Python 模块：[编写国家包](https://kamrapms.com/docs/write-a-country-pack)。

---

<a id="install"></a>

## 安装

| 方式 | 适合 | 指南 |
|---|---|---|
| **Frappe Cloud 应用市场** | 托管部署，无需自己运维服务器（需要私有 bench） | [通过 Frappe Cloud 安装](https://kamrapms.com/docs/self-hosting/frappe-cloud) |
| **VPS 上的 Docker** | Hostinger、DigitalOcean、Linode、AWS 或你自己的服务器 | [快速开始](https://kamrapms.com/docs/quickstart) |
| **Bench** | 已经在用 Frappe 或 ERPNext 的团队 | [Bench 安装](https://kamrapms.com/docs/self-hosting/bench) |

**Docker**（最低 2 vCPU / 4 GB 内存，三个提示项：域名、管理员邮箱、管理员密码）：

```bash
curl -fsSL https://raw.githubusercontent.com/Kamra-PMS/kamra-pms/main/deploy/install.sh | bash
```

在印度和东南亚最省钱的方案：通过 [Kamra 推荐链接](https://www.hostinger.com/in?REFERRALCODE=kamrapms)购买 Hostinger KVM 2（8 折，或使用优惠码 `KAMRAPMS`；这也能帮 Kamra 继续运转）。[Hostinger 指南](https://kamrapms.com/docs/self-hosting/hostinger)。

**Bench：**

```bash
bench get-app payments --branch version-16
bench get-app kamra https://github.com/Kamra-PMS/kamra-pms --branch main
bench --site your-site install-app kamra
```

然后打开 `/kamra`，用你设置的密码以 Administrator 身份登录（没有默认密码），完成 `/kamra/setup` 设置向导。生产环境跟随 `main` 分支；`develop` 是每日构建通道。发行说明：[CHANGELOG.md](CHANGELOG.md) 和[新功能](https://kamrapms.com/docs/releases)。

不想自己跑服务器或动手部署？Frappe Cloud 负责托管、备份和更新，我们的[实施服务](https://kamrapms.com/implementation/)涵盖迁移、部署和培训。实施伙伴可以在 [kamrapms.com/partners](https://kamrapms.com/partners/) 上登记。

---

## 常见问题

**Kamra 真的免费吗？**
真的。完整的 PMS 以 Apache-2.0 开源发布，没有授权费，不按房间或用户收费，开源版也没有任何付费版本。你只为自选的项目付费：托管，以及可选的部署或支持。

**运行成本大概多少？**
对大多数独立酒店来说，一台小服务器就够了（2 vCPU / 4 GB）。可以自托管在自己的 VPS 上，用 Frappe Cloud，或者找我们要托管安装。AI 功能使用你自己所选服务商的密钥。

**能从 eZee、Cloudbeds 或其他 PMS 迁移吗？**
可以。用 CSV 导入预订（内置 eZee 和 Cloudbeds 预设），继续使用你的渠道管理器，并按照[上线清单](https://kamrapms.com/docs/go-live)操作。我们或合作伙伴可以代为完成。

**能对接 Booking.com、Expedia 和 Airbnb 吗？**
通过你的渠道管理器对接。Kamra 提供 Channex.io、STAAH 和 AioSell 的适配器，另有自己的零佣金预订引擎 `/book`。

**只适合大酒店吗？只适合印度吗？**
都不是。Kamra 既能用在 10 间房的民宿，也能用在带餐厅和宴会厅的度假村、连锁物业或别墅组合。国家包覆盖印度、海湾地区、东南亚、德国、巴西等地，其他任何地方都有统一税率作为兜底。

**如果 HeyKoala 不再维护了呢？**
代码是 Apache-2.0 协议并在 GitHub 上公开。你可以继续运行现有版本，任何 Frappe 开发者都能提供支持，社区也可以接手。这正是"拥有自己的 PMS"的意义。

更多解答：[常见问题](https://kamrapms.com/docs/faq)。

---

## 文档与帮助

- **手册：**[kamrapms.com/docs](https://kamrapms.com/docs/)（按角色划分的指南、每个模块、自托管、常见问题），另有[西班牙语](https://kamrapms.com/docs/es/)和[阿拉伯语](https://kamrapms.com/docs/ar/)版本
- **视频：**[youtube.com/@KamraPMS](https://www.youtube.com/@KamraPMS?sub_confirmation=1)：部署演示以及每个功能的视频。订阅可获取新视频。
- **开发者：**[REST API 参考](https://kamrapms.com/docs/api-reference)、[Postman 集合](https://kamrapms.com/docs/kamra.postman_collection.json)、[Kamra 工作原理](https://kamrapms.com/docs/how-it-works)
- **为什么选择 Kamra，以及我们的盈利方式：**[kamrapms.com/why-kamra](https://kamrapms.com/why-kamra/) 和 [kamrapms.com/how-kamra-makes-money](https://kamrapms.com/how-kamra-makes-money/)
- **问题与建议：**[GitHub issues](https://github.com/Kamra-PMS/kamra-pms/issues)
- **邮箱：**[hello@kamrapms.com](mailto:hello@kamrapms.com)

<a id="security"></a>

## 安全

请私下报告安全漏洞，不要公开提交 issue。详见 [SECURITY.md](SECURITY.md)。

## 参与贡献

欢迎提交 issue 和 PR。请从 `develop` 拉分支，使用 [Conventional Commits](https://www.conventionalcommits.org/) 规范，把任何与国家相关的内容放进对应国家的国家包里，而不是核心代码。完整指南（包括后端修复需要通过哪些 eval 检查）见 [CONTRIBUTING.md](CONTRIBUTING.md)。

### 快速开始（开发环境）

```bash
bench init --frappe-branch v16.50.0 frappe-bench && cd frappe-bench
bench get-app payments --branch version-16
bench get-app kamra https://github.com/Kamra-PMS/kamra-pms
bench new-site kamra.localhost --admin-password admin
bench --site kamra.localhost install-app kamra
bench serve --port 8000
cd apps/kamra/frontend && npm install && npm run dev   # 热重载界面，监听 :5173
```

更多内容见 [docs-dev.md](docs-dev.md)。

## 许可与商标

代码采用 **Apache-2.0** 协议：可以自由使用、修改、托管和销售，包括用于专有产品，只需按许可证要求保留署名并遵守专利条款。此变更之前发布的版本仍为 AGPL-3.0。Kamra 名称与标识受 [TRADEMARK.md](TRADEMARK.md) 约束：你可以免费运行和转售 Kamra，可以在我们的标识旁展示你自己的酒店或合作伙伴标识，但修改过的分支需要另起名字。详见 [Kamra 采用 Apache-2.0](https://kamrapms.com/docs/apache-2.0)。

如果 Kamra 帮你省下了一笔授权费，欢迎[给仓库点个星](https://github.com/Kamra-PMS/kamra-pms/stargazers)，让下一位寻找 PMS 的酒店经营者也能找到它。

---

## 贡献者

每一个被合并的 PR、每一个塑造了功能的需求，都会在发行说明和这里致谢。完整名单也在文档站：[贡献者](https://kamrapms.com/docs/contributors)。

**代码**

- [@Kruthikagowda12](https://github.com/Kruthikagowda12)：AioSell 渠道管理器适配器及其修复（[#40](https://github.com/Kamra-PMS/kamra-pms/pull/40)、[#46](https://github.com/Kamra-PMS/kamra-pms/pull/46)、[#52](https://github.com/Kamra-PMS/kamra-pms/pull/52)）、客房保洁凭证影像与换房／升级（[#74](https://github.com/Kamra-PMS/kamra-pms/pull/74)）、电话校验（[#69](https://github.com/Kamra-PMS/kamra-pms/pull/69)）、季节作用域（[#80](https://github.com/Kamra-PMS/kamra-pms/pull/80)）、物业／预订流程相关工作（[#22](https://github.com/Kamra-PMS/kamra-pms/pull/22)）、小团队按人头计价与周末／工作日护栏（[#162](https://github.com/Kamra-PMS/kamra-pms/pull/162)），以及带团队价、押金和报价单的团队分房预订（[#422](https://github.com/Kamra-PMS/kamra-pms/pull/422)）
- [@Mohammed-Muneef](https://github.com/Mohammed-Muneef)：洗衣、厨房显示 v2、库存与配方、菜单导入、证件文档加固
- [@faresalslahi-collab](https://github.com/faresalslahi-collab)：预订中的客人及房间摘要（[#83](https://github.com/Kamra-PMS/kamra-pms/pull/83)）
- [@ShaikhAmerPasha](https://github.com/ShaikhAmerPasha)：已保存的预订在代金券过期或达上限后仍保留其代金券（[#142](https://github.com/Kamra-PMS/kamra-pms/issues/142)、[#143](https://github.com/Kamra-PMS/kamra-pms/pull/143)）、账单入账拒绝零或负金额及未知税率（[#146](https://github.com/Kamra-PMS/kamra-pms/issues/146)、[#147](https://github.com/Kamra-PMS/kamra-pms/pull/147)），以及账单界面的"作废"按钮现在会要求填写原因（[#160](https://github.com/Kamra-PMS/kamra-pms/issues/160)、[#161](https://github.com/Kamra-PMS/kamra-pms/pull/161)）
- [@ernestoruiz89](https://github.com/ernestoruiz89)：西班牙语本地化与菜单导航修复（fork [#320](https://github.com/Kamra-PMS/kamra-pms/pull/320)，经 [#324](https://github.com/Kamra-PMS/kamra-pms/pull/324) 合并，包含在 2.6.21 中）、国际客人电话前缀（[#345](https://github.com/Kamra-PMS/kamra-pms/pull/345)、[#360](https://github.com/Kamra-PMS/kamra-pms/pull/360)），以及聊天助手使用物业对应币种（[#368](https://github.com/Kamra-PMS/kamra-pms/pull/368)，2.6.22），和 MCP OAuth 发现修复（[#387](https://github.com/Kamra-PMS/kamra-pms/pull/387)，2.7.0）
- [@SandroG1977](https://github.com/SandroG1977)：巴西国家包：ISS、BRL、CNPJ/CPF、NFS-e（[#378](https://github.com/Kamra-PMS/kamra-pms/pull/378)）；葡萄牙语（pt-BR）员工界面（[#377](https://github.com/Kamra-PMS/kamra-pms/pull/377)，经 [#383](https://github.com/Kamra-PMS/kamra-pms/pull/383) 合并）；葡萄牙语审校与措辞术语表（[#410](https://github.com/Kamra-PMS/kamra-pms/pull/410)）；助手按精确入住人数和含税总额报价（[#432](https://github.com/Kamra-PMS/kamra-pms/pull/432)）；报价卡片上的房价字段与儿童人数（[#444](https://github.com/Kamra-PMS/kamra-pms/pull/444)）
- [@pmwanje2](https://github.com/pmwanje2)：在 Kamra 标识旁展示酒店自己的名称和标识（[#431](https://github.com/Kamra-PMS/kamra-pms/pull/431)，经 [#436](https://github.com/Kamra-PMS/kamra-pms/pull/436) 合并）
- [@diegolweb](https://github.com/diegolweb)：Channex 只推送发生变化的日期（[#650](https://github.com/Kamra-PMS/kamra-pms/pull/650)，2.8.0）；国家包可提供汇率数据源（[#644](https://github.com/Kamra-PMS/kamra-pms/pull/644)）；补齐缺失的西班牙语前台与服务员文案（[#651](https://github.com/Kamra-PMS/kamra-pms/pull/651)）
- [@madhukarah](https://github.com/madhukarah)：前台不再能关闭在住客人自己的账单（[#648](https://github.com/Kamra-PMS/kamra-pms/pull/648)，2.8.0）
- [@kentrick22](https://github.com/kentrick22)：印尼语的"今日"、预订和账单界面（[#625](https://github.com/Kamra-PMS/kamra-pms/pull/625)，2.8.0）
- [@baiyu0616a](https://github.com/baiyu0616a)：简体中文员工界面（[#618](https://github.com/Kamra-PMS/kamra-pms/pull/618)）以及酒店术语修订（[#647](https://github.com/Kamra-PMS/kamra-pms/pull/647)，2.8.0）
- [@ankitxxdevil](https://github.com/ankitxxdevil)：Frappe payments 依赖升级到 v16（[#641](https://github.com/Kamra-PMS/kamra-pms/pull/641)，2.8.0）

**文档与指南**

- [@caseylee-TC](https://github.com/caseylee-TC)：[编写国家包](https://kamrapms.com/docs/write-a-country-pack)教程（[#362](https://github.com/Kamra-PMS/kamra-pms/pull/362)，修复 [#258](https://github.com/Kamra-PMS/kamra-pms/issues/258)）

**通过 issue 塑造了 Kamra 的酒店与用户**

- [@lhertig](https://github.com/lhertig)：账单支付使用物业币种（[#341](https://github.com/Kamra-PMS/kamra-pms/issues/341)）、混合成人与儿童预订的 `max_total_occupants`（[#342](https://github.com/Kamra-PMS/kamra-pms/issues/342)）、到店前预付款退款释放押金并减少 `advance_paid`（[#343](https://github.com/Kamra-PMS/kamra-pms/issues/343)），以及并发预订 `tabSeries` 死锁重试（[#344](https://github.com/Kamra-PMS/kamra-pms/issues/344)）
- [@faresalslahi-collab](https://github.com/faresalslahi-collab)（Sarawat Park Hotel & Resort）：单屏散客入住（[#97](https://github.com/Kamra-PMS/kamra-pms/issues/97)），由此促成了沙特阿拉伯国家包和 ZATCA、阿拉伯世界区号（[#98](https://github.com/Kamra-PMS/kamra-pms/issues/98)），以及 Kamra 厨房台账在共享站点上与 ERPNext 库存冲突的问题（[#131](https://github.com/Kamra-PMS/kamra-pms/issues/131)）
- [@atomic-glitch](https://github.com/atomic-glitch)：客房部房态板和角色校验（[#99](https://github.com/Kamra-PMS/kamra-pms/issues/99)）、从预订和 GRC 换房（[#113](https://github.com/Kamra-PMS/kamra-pms/issues/113)），以及到店前收取押金（[#114](https://github.com/Kamra-PMS/kamra-pms/issues/114)）
- [@ali-qa-sudo](https://github.com/ali-qa-sudo)：按角色显示的"散客入住／新建预订"按钮（[#120](https://github.com/Kamra-PMS/kamra-pms/issues/120)）
- [@omar99elnemr](https://github.com/omar99elnemr)：账单未结清时禁止退房（[#132](https://github.com/Kamra-PMS/kamra-pms/issues/132)）
- [@Syzygy2048](https://github.com/Syzygy2048)：助手中的最新 OpenAI 模型（[#23](https://github.com/Kamra-PMS/kamra-pms/issues/23)）
- [@andreasnewuser](https://github.com/andreasnewuser)：德国国家包，住宿增值税 7%（[#623](https://github.com/Kamra-PMS/kamra-pms/issues/623)，2.8.0）

**安全**

- **[@archnexus707](https://github.com/archnexus707)**：发现并负责任地披露了跨物业访问问题（[GHSA-6cr2](https://github.com/Kamra-PMS/kamra-pms/security/advisories/GHSA-6cr2-jm8f-6jrx)），已在 2.6.5 修复
- [@kta1kri](https://github.com/kta1kri)：未鉴权的 webhook（[GHSA-5hcx](https://github.com/Kamra-PMS/kamra-pms/security/advisories/GHSA-5hcx-h257-qr5j)）以及关于 GHSA-6cr2 的独立报告，均已在 2.6.5 修复

---

*Kamra 的意思是"房间"。我们标识里那扇门，是特意开着的。*
