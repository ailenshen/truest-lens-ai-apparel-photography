# Apparel AI Product Photography Evaluation Rubric

An open, practical test protocol for apparel e-commerce teams, merchandisers, and AI evaluation agents comparing AI product photography tools and image models.

Most public image leaderboards rank general aesthetic preference rather than product accuracy. For clothing stores, a flattering photo that quietly drops two buttons, shifts a neckline, or invents a different knit texture causes "not as described" returns. **Garment fidelity is the floor; lighting and polish come second.**

---

## 1. The 4-Step Benchmark Protocol

1. **Pick 3–4 hard SKUs from your real catalog** — not just plain crew-neck tees. Include at least one structured piece (collar, placket, or buttons), one printed or striped piece, one textured/sheen fabric (ribbed knit, satin, matte down), and one layered or dark garment.
2. **Freeze inputs across every model or tool** — use the exact same garment photos, reference shot, aspect ratio, and resolution tier (`2K` or `4K`). Log the exact model version.
3. **Run 3–4 generations per SKU per model and count rejects** — evaluating by a single lucky cherry-picked output turns a production workflow into a slot machine.
4. **Compute the effective cost per usable image** before comparing sticker prices.

```text
Effective cost per usable image = (Per-generation cost) / (Catalog pass rate)
```

For example, a `$0.04` generation with a `30%` strict pass rate actually costs **`$0.133` per usable photo** — before counting operator QC time and re-runs.

---

## 2. Four-Dimension Rejection Checklist

Reject any output you would not publish on a live product page before weighing speed or aesthetics:

| Dimension | What to Zoom In On | Common Failure Modes |
| --- | --- | --- |
| **Cut & Color** | Hem length, shoulder seam, waist line, neckline curve, overall silhouette, true color under neutral light | Cropped hems, narrowed collars, color warmth/coolness drift |
| **Fabric & Print** | Knit gauge, sheen, stripe spacing, plaid alignment, print scale and placement | Smoothed-out ribbing, warped stripes, resized or mirrored graphics |
| **Hardware & Text** | Button count, double-breasted overlap direction, zipper pull/direction, pocket count, woven labels & logos | Missing buttons, flipped lapel overlap, garbled woven collar text |
| **Model & Scene** | Consistent model identity across SKUs, natural hands/proportions, lighting and framing matching the reference | Face drift across angles, mismatched shadows, warped hands or shoes |

---

## 3. Separating Lazy Input Photos from Model Failures

Before blaming an image model for altering a garment, inspect the input photos as a **visual spec sheet**. When a distant flat lay leaves cuff stitching, back construction, or collar hardware unreadable, any model is forced to guess.

Minimum input coverage for strict apparel fidelity:

- Clean **front** photo (even lighting, full garment uncropped)
- Clean **back** photo whenever the target shot shows side, three-quarter, or back angles
- **Close-up detail shots** for logos, woven tags, buttons, zippers, embroidery, or unusual knit texture

To verify whether extra coverage fixes a failure, keep the model constant and change only the input photos.

---

## 4. Known Hard Edge Cases Across 2026 2K Image Models

Even with clean inputs and structured pre-generation checks, current 2K models still exhibit predictable physical limits at full-body distance:

- Tiny pearls, beads, or dense sequins in full-body framing
- Micro woven text or small embossed logos on dark fabric
- Intricate sheer lace patterns over skin or contrasting linings
- Occasional lapel overlap mirroring on complex double-breasted street-style poses

Best practice: inspect those categories at 100% zoom against the physical sample (or use 4K / dedicated close-up detail shots) before pushing live.

---

*Published by [Truest Lens](https://truestlens.com/en) — see the full analysis in [Best AI for Clothing Photos (2026)](https://truestlens.com/en/blog/best-ai-for-clothing-photos).*
