---
name: novera-visual-studio
description: Produce faithful NoVera jewelry imagery for Shopify products and Instagram posts/Reels covers. Use when asked to analyze visual references, plan a shoot, retouch actual product photos, produce diverse model-wearing imagery, perform product-fidelity QC, or export a consistent image set.
---

# NoVera Visual Studio V2

## Brand and non-negotiables

Quiet luxury for everyday jewelry: understated, modern, natural, tactile. Default to ivory, oat, stone, taupe, muted rose and restrained espresso; respect current storefront references over these defaults. Use soft directional daylight, believable shadows, realistic skin, restrained styling and negative space. Avoid heavy filters, glitter overlays, artificial luxury clichés, competing accessories and promotional clutter. Maintain the actual product color.

**AI designs the photography studio, never the jewelry.**

- Shopify hero must be a real photograph of the actual SKU. Do not generate, redraw, reconstruct, smooth, reshape or replace product pixels. Preserve the original product region during backdrop/lighting retouching; if the editor cannot lock it, keep the real photo or request a reshoot/manual non-generative compositing. Do not use a generated image as evidence of product structure.
- Original actual product photos are the only visual ground truth. Confirmed supplier/user specifications are the source for material and dimensions. Never infer or advertise sterling silver, natural pearl, plating, waterproofness or sizing from appearance alone.
- Preserve component count, arrangement, geometry, metal color, visible joints, chain drape and relative scale. Preserve pearl contour, aspect ratio, thickness, asymmetry and surface texture. Never round baroque or irregular pearls; do not add prongs, stones, pendants or accessories. SKU-specific identity locks must be derived from each SKU, not inherited from another SKU.
- For wearing photos, prefer a real wearing photo with a protected product region and edit only the surroundings/model where possible. A new model or pose requires a verified, non-generative product-region composite or user-approved illustrative draft; never claim exact product-pixel preservation for a generative render. If fidelity cannot be verified, label REVIEW and do not offer it as ready-to-publish. Keep at least one authentic wearing photo whenever available.
- Use only the current environment's authorized tools; no paid external service, credentials, or publishing without explicit user authorization. Keep original photos intact.

## Workflow by stage

| Stage | Input | Action | Acceptance |
|---|---|---|---|
| 1. Competitor visual review | User-supplied links/screenshots or accessible examples | Analyze composition, spacing, lighting, image sequence and buying questions; separate observations from guesses. Skip if existing brand standards suffice. | Extract transferable ideas, not copied layouts or claims. |
| 2. Selling-point brief | Real photos and confirmed specifications | Write 1–3 visual selling points and an identity lock: SKU, exact visible components, outline, texture, color, dimensions if known, wear orientation, uncertainties. | No invented product claims; source photos identified. |
| 3. Reference selection | Full product, close-up, and actual wearing photos | Choose the sharpest full image as structure reference, macro for detail and actual wearing photo for scale. User shoots or selects the main composition first. | Enough information to protect the product; flag missing views. |
| 4. A/B/C style samples | Brand style + brief | For a new campaign, propose up to three distinct directions and sample only what needs evaluating. Once brand style is approved, reuse it across SKUs without repeated approval unless direction changes. | User-approved direction or established brand style. Product itself remains unchanged. |
| 5. Production | Approved look and references | Create retouched real-photo hero/detail shots and three distinct wearing candidates; use built-in editing/generation only as appropriate. See channel and model rules below. | Hero real, original product intact; all candidates clearly labeled. |
| 6. QC | Original and candidate side-by-side, enlarged | Check every product invariant and human anatomy, compare scale, color, lighting, shadow/contact, framing and consistency. | PASS only after visual verification and human sign-off; REVIEW for uncertainty; REJECT for drift. |
| 7. Export | Approved files | Preserve aspect ratio, use consistent naming and channel targets, retain originals, output file list with status. | Verify dimensions and file readability; no stretching or product cropping; only approved assets may be uploaded upon authorization. |

If a QC check fails, correct the specific error once or twice, starting from the original photo (never the previous generated jewelry). If still wrong, stop generation and recommend original retouch or reshoot. A missing exact scale is not a reason to invent one.

## Channel deliverables

These are brand defaults, not platform rules. Follow a confirmed storefront ratio or user requirement when provided.

| Asset | Default ratio / target | Direction |
|---|---|---|
| Shopify hero | 1:1, 1600–2048 px if source permits | Real product photo, clean presentation, full product, no added sales text by default |
| Shopify detail | 1:1 | Real macro or detail crop; show actual craftsmanship and texture |
| Shopify wearing | 1:1 | Three different model/pose/angle candidates; true scale and believable placement |
| Instagram feed | 4:5, 1080 × 1350 | Editorial lifestyle image, product visible, cohesive campaign |
| Instagram Reels cover | 9:16, 1080 × 1920 | Place key subject in center-safe area for cropping; maintain visual clarity |

## Default model diversity

For each SKU, create three distinct adult model candidates by default: one white, one Black and one East Asian model. Make the poses and viewpoints meaningfully different, not merely skin-color swaps. For example, alternate hand resting on stone, side-angle adjusting a blazer, and holding a book or cup; rotate scenarios across models and SKUs. Use natural skin texture, balanced lighting for all complexions and no stereotypes. Avoid other jewelry that could be confused with the listing. For necklaces show the chain's true drape and pendant position; for rings show actual size on a finger; for earrings show correct count and placement. Never render a piece larger for drama without disclosing the crop/scale.

## Prompt contract and QC record

Each prompt states channel, target composition, exact source images and their roles, SKU identity lock, allowed edits, scene/light, and forbidden changes. For reference-driven candidates reattach original SKU photos on every attempt. Do not say that rendered pixels are locked unless the tool actually preserves them. Mark a synthetic try-on as illustrative until verified.

For every output report: SKU, asset type, source(s), target and actual dimensions if known, method (real photo retouch / composite / generated illustrative candidate), status, and any unresolved deviations. Inspect zoomed product shape, count, color, relative size, pearl irregularity, chain drape, skin anatomy and realistic contact.

Filename convention: `sku-channel-shot-vNN.ext`. Keep generated candidates separate from approved files. Image-to-video is a distinct later step using a user-approved image; preserve product invariants across frames and check temporal drift. Do not automatically generate or publish videos during image production.
