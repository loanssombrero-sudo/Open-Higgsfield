# Sombrero model pricing guide

This guide is based on the VideoRouter model catalog snapshot in `providers/videorouter_models.json`.
Prices are provider quotes in USD and can change. They are not free-credit entitlements. The hosted Open Higgsfield app requires each visitor's own provider API key; model generation is billed to that key.

## Catalog size in this snapshot

- Image models: 148 model entries (267 provider routes)
- Video models: 99 model entries (324 provider routes)
- No video provider route in this snapshot has a confirmed zero price.
- The image catalog also has no confirmed zero-price route. Some prices are token-based rather than per-image, so they cannot be compared directly with per-image prices.

## Cheapest image routes

| Model | Provider route | Catalog starting price | Notes |
|---|---|---:|---|
| FLUX.1 Schnell | DeepInfra | $0.0005 / image | Text-to-image |
| FLUX.2 Klein 4B | Runware | $0.0006 / image | Text-to-image and reference-image |
| FLUX.2 Klein 9B | Runware | $0.0008 / image | Text-to-image and reference-image |
| Juggernaut Lightning FLUX | Together AI | $0.0017 / image | Text-to-image |
| SDXL Base 1.0 | Together AI | $0.0019 / image | Text-to-image |
| HiDream O1 | MachGen | $0.0024 / image | Text-to-image |
| Soul 2 | Higgsfield | $0.003125 / image | Text-to-image |
| FLUX.2 Dev | MachGen | $0.00315 / image | Text-to-image |
| Z-Image Turbo | Runware | $0.0032 / image | Text-to-image |

## Cheapest video routes

| Model | Provider route | Catalog starting price | Notes |
|---|---|---:|---|
| P-Video Draft | Pruna | $0.005 / second | Text-to-video and image-to-video |
| Muse Video | TOAPIS | $0.008 / second | Text-to-video and reference-to-video |
| Seedance 1.0 Pro Fast | TOAPIS | $0.0088 / second | Text-to-video and image-to-video |
| Boreal | Fal | $0.01 / second | Text-to-video; 720p $0.01/s, 1080p $0.03/s |
| P-Video 2 Pro Cost | Pruna | $0.01 / second | Text, image and reference-to-video |
| Pika H3 Flex | Pika | $0.01 / second | Text, image and reference-to-video |
| Seedance 1.5 Pro | TOAPIS | $0.0124 / second | Text-to-video and image-to-video |

## Practical test picks

- Lowest-cost image test: FLUX.1 Schnell via DeepInfra.
- Image editing/reference test: FLUX.2 Klein 9B via Runware.
- Higher-end image option to compare: Soul 2 via Higgsfield.
- Lowest-cost video test: P-Video Draft via Pruna, 5 seconds at the listed base rate is $0.025 before any fees.
- Quality comparison video: Seedance 1.5 Pro via TOAPIS.
- Boreal is a low-cost text-to-video option; the catalog does not list image-to-video for it.

## Important billing and free-credit checks

1. A catalog model count is not a credit balance. The number of available models does not mean daily free generations.
2. This snapshot does not confirm a daily 240-credit allowance or any free image/video quota.
3. Check the user's VideoRouter dashboard for current balance, promotional credits, expiry and per-key limits before generating.
4. Always show the provider route, duration/resolution, estimated cost and billing account before submitting a generation.
5. Do not label a model "Free" unless the live provider account or API response confirms a zero charge / free quota. Use "Cheapest" for low-priced paid models.
6. Catalog prices are snapshots and may be stale. Refresh from the provider before presenting a final estimate.

## Source

- `providers/videorouter_models.json` in this repository (catalog snapshot).
- Project README, Hosted version section: hosted visitors must supply their own VideoRouter, OpenRouter or Vercel API key; generations are billed to the visitor's key.
