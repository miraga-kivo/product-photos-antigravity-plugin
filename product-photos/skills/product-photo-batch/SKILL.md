---
name: product-photo-batch
description: Prepare a Seedream 5.5 or Banana 3 product photo batch, native RGBA cutouts, and 4K UHD SKU deliverables from a local folder or saved project.
---

# Product Photo Batch (Seedream 5.5 / Banana 3)

Choose `modelId` on every `photo_quote`: `seedream-5-5` (default) or `gemini-nano-banana-3` (Banana 3). Keep pure white and standalone RGBA on Seedream. Banana 3 supports scenes, precise edits and 3â€“6 full-canvas layers (2â€“5 foreground plus base, no OCR). Quote model, tier and maximum, never switch silently. The Seedream layer limits below apply only to Seedream.

1. Connect the `/mcp/photos` MCP server. Read `creative_catalog_get` and `creative_account_get`. Reuse an existing project via `creative_projects_list` / `creative_projects_context`, or create one with a stable idempotency key (`sampleKind: photos` clones the official starter pack).
2. Import only user-requested originals via `creative_assets_prepare` + bundled `scripts/upload-batch.mjs` + `creative_assets_complete`, or `creative_assets_import_url`. Poll inspection jobs before quoting and flag any low-resolution warnings (`<600px`).
3. Map SKU and `shotLabel` (`main`, `side`, `back`, `detail`) with `photo_items_upsert`. Choose:
   - `pure_white` mode: Seedream 5.5 native RGBA extraction (preserving glass, hair, and fine textures) + deterministic `#FFFFFF` canvas compositing, delivering both the pure-white PNG and a reusable RGBA cutout PNG.
   - `scene_render` mode: Seedream 5.5 commercial scene placement with an optional locked `styleRefAssetId` saved via `photo_templates_save`.
   - Standalone RGBA cutout/element: pass `rgbaRequest` to `photo_quote` for transparent PNG extraction or standalone e-commerce badges/elements.
   - Native layer decomposition: pass `decomposeRequest` and select a supported 1K/2K profile. `maxLayers` counts independent layers; one additional base image is included in `maxOutputImages`. Quote per output image and resolution, including the base, with unused reserved credits released. Do not promise native 4K decomposition.
4. Read exact profiles from the catalog (`sq_2k`, `sq_4k` 2880Ã—2880, `portrait_4k` 2400Ã—3200, `feed_4k` 2560Ã—3200, `wide_4k` 3840Ã—2160). Never invent dimensions or promise unreadable source lettering can be recovered.
5. Call `photo_quote` (one sample first when starting a new batch). Present exact dimensions, SKU/angle counts, cached free hits, and maximum reserved credits. Submit `photo_generate` only after explicit user budget approval; reuse the same `idempotencyKey` on retry.
6. Verify product silhouette, logo, and lettering on delivered outputs. Export an ERP ZIP + `products.csv` via `creative_exports_create` (`format: "erp"`), save files and a stable-ID manifest into the user's workspace, and return the project deep link.

Discover exact tool schemas at runtime. Keep tokens and signed URLs out of terminal output and the read-only plugin directory.
