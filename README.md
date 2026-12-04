# 真镜 Truest Lens · 产品说明、架构笔记与公开反馈

> **说明**：这是闭源商业 SaaS 产品 **[真镜 Truest Lens](https://truestlens.com)** 的公开文档、工程架构笔记、更新日志与用户反馈仓。产品源码保持私有（Source code is private），本仓库不包含应用源码。
>
> **English Summary**: Public product overview, engineering architecture notes, changelog, and issue tracker for **Truest Lens** ([truestlens.com](https://truestlens.com)), a closed-source commercial SaaS for bulk AI product photography built for apparel e-commerce.

---

## 真镜解决什么问题

真镜面向服装电商团队和独立站卖家，解决批量测款与上新阶段的拍摄成本和返工问题。

商家上传商品照片，按需选择参考图和专属 AI 模特，通过结构化表单即可生成整套商品图、模特上身图、换模特成片和可复用的 AI 模特，不需要反复写提示词抽卡。商业模式上只卖永久有效的额度包、没有月费订阅，品牌出图定制免费。

![真镜商品照片到 AI 商拍成片示例](assets/truest-lens-demo.jpg)

核心能力包括四块：

- **AI 商品图**：上传商品照片与可选参考图，输出平铺、挂拍、3D 立体、细节与无人场景图。
- **AI 模特图**：结合商品照片、参考图与 AI 模特，输出风格一致的模特上身图与场景图。
- **换模特**：在已有模特图基础上替换整个人物，保留原图的衣服、姿势、光线和背景。
- **AI 模特（身份复用）**：通过人设文字或已授权真人三角度生成专属模特，跨款式长期复用。

## 诚实边界

- **只做服装电商产品拍摄**：不做通用生图，也不面向非服装品类。
- **保留 AI 生成标记**：交付图片不移除或篡改底层模型写入的机读标记。
- **不承诺 100% 零瑕疵**：我们在服装版型、面料和印花还原上比通用生图工具更稳，但微件细节（例如全身 2K 构图下的极小珍珠圆度、复杂街拍里双排扣门襟偶发镜像）仍有边界，目前通过真实服饰样本的回归评测持续收敛。

---

## 整体系统架构

真镜从 2026 年 6 月启动，10 月正式上线，截至 2026 年 12 月已累计超过 1,000 次代码提交与 51 个数据库迁移，从产品定义、前后端研发、多模型路由、计费账本到部署运维均独立完成。

```mermaid
flowchart LR
    Web["React + TypeScript 前端 (SSE 实时进度)"] --> API["Go API 服务 (OpenAPI 生成)"]
    API --> Plan["规划与硬校验 (Plan-and-Execute)"]
    Plan --> DB["PostgreSQL 17 (FOR UPDATE SKIP LOCKED 队列 + FIFO 额度账本)"]
    DB --> Worker["异步并发 Worker 池"]
    Worker --> Router["多模型容灾路由层 (OpenAI / Anthropic / Gemini / 异步生图接口)"]
    Worker --> Storage["对象存储"]
    Worker --> SSE["内存 Broker + SSE 推送"]
    SSE --> Web
    API --> Stripe["Stripe 支付与幂等 Webhook"]
    Stripe --> DB
```

### 工程架构笔记

如果你想了解真镜背后的技术取舍与线上容灾细节，我把最花心思的四块拆成了短笔记：

| 文档 | 内容重点 |
| --- | --- |
| [01 · 多模型路由与错误分级容灾](docs/01-model-routing.md) | 逻辑模型解耦、加密密钥管理，以及 429/5xx、渠道不可用、内容拦截的分级恢复边界 |
| [02 · 服装商拍防变形与评测实践](docs/02-plan-and-eval.md) | 为什么拆成「先规划再并行出图」、缺图提前停单退款、评审台与同题盲评 |
| [03 · PostgreSQL 任务队列与 FIFO 额度账本](docs/03-queue-and-ledger.md) | 早期小团队为何不用 Kafka/Redis、`SKIP LOCKED` 队列、批次扣费与 Stripe 幂等退款 |
| [04 · 契约驱动代码生成与零费用 CI/CD](docs/04-contract-and-ci.md) | OpenAPI / `sqlc` / `goose` 防漂移门禁、本地 Mock 供应商全链路单测与自动发布 |

更多上线节奏与功能演进见 [CHANGELOG.md](CHANGELOG.md)。

---

## 核心技术栈

- **后端与数据**：Go、PostgreSQL 17（`sqlc`、`goose`）、OpenAPI（`oapi-codegen`）、Stripe、SSE
- **前端与多语言**：React、React Router、TypeScript、`orval`、Lingui（8 种语言公开面）
- **工程与运维**：GitHub Actions（`go vet` / `go test -race` / 代码生成漂移校验）、Nginx、Oracle Cloud ARM、Cloudflare

---

## 反馈与建议

如果你在使用 [truestlens.com](https://truestlens.com) 时遇到问题、发现某类服装还原不佳，或有希望支持的新拍法，欢迎直接在本仓库提交 Issue：

- [提交问题反馈（Bug Report）](../../issues/new?template=bug_report.md)
- [提交功能建议（Feature Request）](../../issues/new?template=feature_request.md)
