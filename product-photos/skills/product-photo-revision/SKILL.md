---
name: product-photo-revision
description: Perform Banana 3 or Seedream 5.5 layer decomposition (up to 99 RGBA/OCR layers), zero-credit deterministic recomposition, and consistent multi-turn product photo editing.
---

# Product Photo Revision, Layer Editing & Multi-Turn Consistency

Choose `modelId` on every `photo_quote`: `seedream-5-5` (default) or `gemini-nano-banana-3` (Banana 3). Keep pure white and standalone RGBA on Seedream. Banana 3 supports scenes, precise edits and 3â€“6 full-canvas layers (2â€“5 foreground plus base, no OCR). Quote model, tier and maximum, never switch silently. The Seedream layer limits below apply only to Seedream.

1. Connect `/mcp/photos` and reopen the existing project via `creative_projects_context` so you work on saved originals, SKU items, and past delivered outputs instead of starting from scratch.
2. **Layer Decomposition & Zero-Credit Recomposition** (for promo posters, banners, or multi-SKU template reuse):
   - Call `photo_quote` with `decomposeRequest: { assetId, maxLayers, prompt }` to split a poster or scene into a clean text-free base background + RGBA subject/prop layers + editable Rich-Text OCR metadata (up to 99 layers).
   - After user budget approval, submit `photo_generate` and poll `creative_jobs_get` to obtain the `compositionId`.
   - Toggle layer visibility, edit OCR promo copy, or swap the subject layer's `assetId` with another SKU's RGBA cutout, then call `photo_layers_render` to composite a crisp final PNG at **0 AI credits**.
3. **Consistent Multi-Turn Iterative Editing** (for targeted lighting, prop, or backdrop tweaks without product drift):
   - Call `photo_quote` with `editRequest: { itemId, parentOutputId, instruction, styleRefAssetId? }`. The backend automatically anchors Image 1 (ground-truth original SKU) + Image 2 (`parentOutputId` scene) so packaging text and silhouette stay locked across rounds.
   - Present the quote before submitting `photo_generate`.
4. **Lock Approved Style Reference**: Save any approved sample output as a reusable template via `photo_templates_save` (`styleRefAssetId`) to roll out consistent lighting across the rest of the catalog.
5. Export updated deliverables via `creative_exports_create`, save the manifest in the user's workspace, and return the project deep link.

Discover exact tool schemas at runtime. Never log tokens or signed URLs.
