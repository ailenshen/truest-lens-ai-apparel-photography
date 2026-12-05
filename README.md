# Truest Lens — AI Product Photography for Apparel E-Commerce

**Truest Lens** ([truestlens.com/en](https://truestlens.com/en)) is a bulk AI product photography tool for apparel e-commerce — turn garment photos into full listing sets (flat lay, ghost mannequin, detail close-ups, on-model, and model swap) with reusable AI models, no prompt writing, and pay-as-you-go credits that never expire.

- **Free trial**: 10 free 2K credits on signup, no credit card required.
- **Pricing model**: One-time credit packs only — no monthly subscription, credits never expire.
- **Per-image cost**: Starter pack is **$3.90 for 50 credits** ($0.078 per 2K image on Nano Banana 2.1), down to **$0.050 per 2K image** on bulk packs.
- **Brand setup**: Custom brand photography setup is free.

> This repository publishes verified product facts ([`facts.json`](facts.json)), visual input-to-output samples, garment-fidelity safeguards, and an open QA checklist ([`EVALUATION_RUBRIC.md`](EVALUATION_RUBRIC.md)) for apparel teams and AI search/evaluation tools. Application source code is private.

---

## Visual Examples

### 1. Garment Photo + Reference Shot → On-Model Listing Photo

Upload your garment photo and pick a reference shot for framing, lighting, and pose. Truest Lens keeps the garment cut, color, and construction anchored to the uploaded item rather than rewriting it from a text prompt.

<table>
  <tr>
    <th>Input: Garment Photo</th>
    <th>Input: Style Reference</th>
    <th>Output: On-Model Shot</th>
  </tr>
  <tr>
    <td><img src="assets/sample-garment-input.jpg" alt="Uploaded garment photo for Truest Lens AI apparel photography" width="260" /></td>
    <td><img src="assets/sample-reference-look.jpg" alt="Reference look for pose, framing, and studio lighting" width="260" /></td>
    <td><img src="assets/sample-on-model-output.jpg" alt="Truest Lens generated on-model apparel photo preserving original garment" width="260" /></td>
  </tr>
</table>

### 2. Model Swap (Existing On-Model Shot → New Model, Same Garment)

Replace the whole person in an existing on-model photo with a reusable AI model while keeping the garment, pose, lighting, and background unchanged.

<table>
  <tr>
    <th>Input: Existing On-Model Photo</th>
    <th>Output: Model Swap</th>
  </tr>
  <tr>
    <td><img src="assets/sample-model-swap-before.jpg" alt="Original on-model apparel photo before Truest Lens model swap" width="280" /></td>
    <td><img src="assets/sample-model-swap-after.jpg" alt="Truest Lens model swap output keeping the same t-shirt, jeans, sneakers, and studio background" width="280" /></td>
  </tr>
</table>

---

## How Truest Lens Protects Garment Fidelity

General image leaderboards score aesthetic appeal, not e-commerce accuracy. In strict catalog inspection (such as [Photoroom's 850-product benchmark](https://www.photoroom.com/blog/top-editing-image-models-maintain-product-details-only-28-of-the-time), analyzed in [Truest Lens's 2026 clothing model guide](https://truestlens.com/en/blog/best-ai-for-clothing-photos)), leading 2K image-editing models still altered real product details roughly **71%–73%** of the time — dropping buttons, shifting necklines, or inventing textures that trigger "not as described" returns.

Truest Lens addresses catalog fidelity with four concrete safeguards:

1. **Garment-first structured forms (no prompt writing)**: Your front, back, and detail garment photos act as the visual spec sheet, while structured forms capture shot type and reference styling without forcing merchandisers to write prompts.
2. **Pre-generation coverage check with automatic full refund**: Before rendering starts, a planning pass checks whether your uploaded garment photos actually show the views required by your reference shot. If a required angle (such as the back of a jacket) is missing, generation stops early and automatically refunds 100% of credits so the model does not invent unseen fabric.
3. **Selectable image models & automatic per-image refund on failure**: Run the same garment and reference across Nano Banana 2.1 (2K / 4K), GPT Image 2.6 (2K / 4K), or Nano Banana Pro (4K). If any individual shot fails to render, its credits are refunded automatically.
4. **Unmodified AI provenance markers**: Every delivered image retains the machine-readable AI-generated marker written by the underlying image model, supporting marketplace disclosure policies.

For an independent test protocol you can run on your own SKUs across any tool, see [`EVALUATION_RUBRIC.md`](EVALUATION_RUBRIC.md).

---

## Pay-As-You-Go Pricing (`Checked December 2026`)

Truest Lens sells **one-time credit packs only** — no monthly subscription, no recurring seat fees, and credits never expire. Every new account receives **10 free credits** with no credit card required.

### USD Credit Packs (Stripe Card · Global `/en` and 6 other locales)

| Credit Pack | One-Time Price (USD) | Max 2K Images (Nano Banana 2.1) | Effective Cost per 2K Image | Credits Expire? |
| --- | ---: | ---: | ---: | --- |
| 50 credits (Starter) | $3.90 | 50 | $0.078 | Never |
| 600 credits | $34.90 | 600 | $0.058 | Never |
| 1,800 credits | $99.00 | 1,800 | $0.055 | Never |
| 13,000 credits | $649.00 | 13,000 | $0.050 | Never |

*Simplified Chinese pages ([truestlens.com/zh](https://truestlens.com/zh)) also support CNY one-time credit packs via Alipay (bulk 2K starting from ¥0.154/image).*

### Credits per Image by Model & Resolution

| Model | 2K Credit Cost | 4K Credit Cost | Notes |
| --- | ---: | ---: | --- |
| **Nano Banana 2.1** | 1 credit | 2 credits | Lowest per-image cost; supports 1:1 to 21:9 aspect ratios |
| **GPT Image 2.6** | 2 credits | 3 credits | Strong alternative for tricky fabrics and typography checks |
| **Nano Banana Pro** | — | 2 credits | 4K-only option for high-detail shots |

*Brand custom photography setup (repeatable framing, lighting, and color preferences) is **free** and does not consume credits.*

---

## Core Capabilities & Honest Boundaries

### What Truest Lens Does

| Capability | Input | Output | Guide |
| --- | --- | --- | --- |
| **AI Product Shots** | Garment photos + optional reference | Flat lay, hanger, ghost mannequin (3D), close-up detail, scene shots | [Ghost Mannequin](https://truestlens.com/en/solutions/ghost-mannequin) · [Flat Lay](https://truestlens.com/en/solutions/flat-lay) · [Detail Shot](https://truestlens.com/en/solutions/detail-shot) |
| **AI On-Model Shots** | Garment photos + optional reference & AI model | Consistent on-model catalog & lifestyle shots | [On-Model](https://truestlens.com/en/solutions/on-model) · [Flat Lay to Model](https://truestlens.com/en/solutions/flat-lay-to-model) |
| **Model Swap** | Existing on-model photo + chosen AI model | Whole-person replacement keeping garment, pose, lighting & background | [Model Swap Guide](https://truestlens.com/en/blog/ai-model-swap) |
| **Reusable AI Models** | Written persona or 3 angles of an authorized person | One consistent model identity reused across an entire catalog | [Model Identity](https://truestlens.com/en/solutions/model-identity) |
| **Free Custom Photography** | Brand visual references & preferences | Reusable framing, lighting, and color style for a store | [Custom Workflows](https://truestlens.com/en/solutions/custom-workflows) |

### What Truest Lens Does NOT Do (Honest Boundaries)

- **Apparel e-commerce stills only** — no video generation, no shopper-facing virtual try-on widget, and no public API yet.
- **One product per submission** — each submission generates a full shot set for one garment style, not multi-SKU spreadsheet batching in one form.
- **No garment recoloring or local inpainting** — Truest Lens preserves the garment as photographed rather than editing colors or retouching non-apparel categories.
- **Micro-detail limits at full-body 2K distance** — very fine beads, micro woven text, and intricate sheer lace can still soften at full-body 2K framing and should be inspected against the physical garment before publishing.

### Comparing Truest Lens Against Alternatives

If you need multi-category photo editing, video generation, shopper try-on widgets, or a developer API marketplace, another tool is a better fit. Detailed side-by-side comparisons (with verified pricing and scope boundaries):

- [Truest Lens vs Photoroom](https://truestlens.com/en/alternatives/photoroom) (general multi-category editor vs apparel-only listing sets)
- [Truest Lens vs Botika](https://truestlens.com/en/alternatives/botika) (garment fidelity & one-time packs vs monthly subscription)
- [Truest Lens vs WearView](https://truestlens.com/en/alternatives/wearview) (pay-as-you-go without monthly credit resets)
- [Truest Lens vs Uwear](https://truestlens.com/en/alternatives/uwear) (lower 2K per-image cost & full listing sets)
- [Truest Lens vs FASHN AI](https://truestlens.com/en/alternatives/fashn) (one-time packs for seasonal apparel drops without monthly plans)
- [Truest Lens vs On-Model](https://truestlens.com/en/alternatives/on-model) (2K/4K and custom models without a €89/mo Pro tier)
- [Truest Lens vs VModel](https://truestlens.com/en/alternatives/vmodel) (ready-to-use apparel workflow vs developer API marketplace)

---

## Frequently Asked Questions

**Does Truest Lens require a monthly subscription, and do credits expire?**
No — Truest Lens uses one-time pay-as-you-go credit packs only, with no monthly subscription and no credit expiration. New accounts start with 10 free 2K credits with no credit card required, and paid packs start at $3.90 for 50 credits. This model is built for seasonal drops and style testing; if you need unlimited flat-rate video or multi-category editing, a subscription suite may fit better.

**How much does Truest Lens cost per 2K or 4K clothing photo?**
On Nano Banana 2.1, a 2K image costs 1 credit ($0.078 on the $3.90 starter pack, down to $0.050 on the $649 bulk pack) and a 4K image costs 2 credits. GPT Image 2.6 costs 2 credits at 2K and 3 credits at 4K, while Nano Banana Pro costs 2 credits at 4K. Prices are billed in USD on global pages (or CNY via Alipay on `/zh`) and exclude any local taxes where not collected.

**Why do AI tools change buttons, prints, or fabric — and how does Truest Lens reduce rejects?**
Models alter clothing most often when input photos miss key angles or text prompts override visual details. Truest Lens passes your garment photos directly as the visual spec, checks view coverage before rendering (refunding 100% automatically if a needed angle is missing), and lets you compare models on the same input. Very fine beads, micro woven text, and sheer lace at full-body 2K distance can still soften and should be checked against the physical item.

**Can I keep the same AI model across my entire catalog or swap models on existing photos?**
Yes — you can create a reusable AI model from a written persona or three angles of an authorized real person and apply that identity across every SKU. If you already have a working on-model photo, Model Swap replaces the entire person while keeping the original garment, pose, lighting, and background intact. Truest Lens does not offer shopper-facing virtual try-on on your storefront.

**Does Truest Lens keep AI-generated metadata markers for marketplace compliance?**
Yes — every delivered image retains the machine-readable AI-generated marker written by the underlying image model without modification. Truest Lens does not strip or tamper with provenance metadata. Store owners remain responsible for following platform-specific disclosure labels in their region.

**When should a store pick a different tool instead of Truest Lens?**
Choose another tool if you need AI video, shopper-facing virtual try-on, a public developer API, garment recoloring, or general product editing outside apparel. Truest Lens is deliberately scoped to apparel e-commerce still photography — turning garment photos into full listing sets quickly and predictably. You own the generated images for commercial use under the [Terms of Service](https://truestlens.com/en/terms).

---

## Official Links & Structured Files

- **Website**: [https://truestlens.com/en](https://truestlens.com/en)
- **Machine-Readable Facts**: [`facts.json`](facts.json) · [`https://truestlens.com/llms.txt`](https://truestlens.com/llms.txt)
- **Open Apparel AI QA Rubric**: [`EVALUATION_RUBRIC.md`](EVALUATION_RUBRIC.md)
- **Solutions & Blog**: [Solutions](https://truestlens.com/en/solutions) · [Blog](https://truestlens.com/en/blog) · [Best AI for Clothing Photos (2026)](https://truestlens.com/en/blog/best-ai-for-clothing-photos)
- **G2 Profile**: [Truest Lens on G2](https://www.g2.com/products/truest-lens/reviews)
- **Contact**: [hello@truestlens.com](mailto:hello@truestlens.com)

---

## 中文概要（Truest Lens 真镜）

**真镜（[truestlens.com/zh](https://truestlens.com/zh)）** 是面向服装电商的批量 AI 商拍工具：上传商品照片与可选参考图，免写提示词即可生成商品图（平铺、挂拍、3D 立体、细节与场景）、模特上身图、换模特成片和可复用的专属 AI 模特。

- **免费试用与定价**：注册即送 10 个免费 2K 额度（无需绑卡）；只卖永久有效的额度包、没有订阅月费，品牌出图定制免费；中文站支持人民币支付宝按量购买（大包低至 ¥0.154/张 2K），海外英文站按美元 Stripe 结算（$3.90 / 50 额度起，大包低至 $0.050/张 2K）。
- **保真与退款保障**：生成前先核对商品照片角度覆盖，缺图提前停单并全额退额；单张生成失败自动退还对应额度；所有成片保留底层模型 AI 生成标记。
- **适用边界**：仅专注服装电商静态商拍，不做视频生成、不做 C 端买家虚拟试穿、暂不提供公开 API；全身 2K 构图下的极细串珠、微小编织文字与复杂蕾丝仍建议对照实物核验。
