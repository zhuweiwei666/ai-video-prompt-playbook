# AI Photo-to-Video & Virtual Outfit Try-On Prompt Playbook (2026)

An open-source, production-tested collection of structured camera motion, lighting, and fabric-consistency prompts for browser-based AI photo-to-video animation, virtual outfit try-on, and stylized portrait generation.

- **Interactive Prompt Builder (GitHub Pages)**: [https://zhuweiwei666.github.io/ai-video-prompt-playbook/](https://zhuweiwei666.github.io/ai-video-prompt-playbook/)
- **Live Browser Reference Workflows**:
  - [Photo-to-Video Motion Templates (Cling AI)](https://cling-ai.com/photo-to-video)
  - [AI Dress Up & Virtual Outfit Try-On](https://cling-ai.com/dress-up)
  - [Browser AI Image Generator](https://cling-ai.com/image-generator)
  - [2026 Pay-As-You-Go Pricing ($1.99 Entry / $0.19–$0.28 per 5s Clip with Audio)](https://cling-ai.com/pricing)
  - [Cling AI vs Kling AI Cost & Speed Benchmark](https://cling-ai.com/compare/cling-ai-vs-kling-ai)

## 0. 2026 AI Photo-to-Video Cost-Per-Clip Benchmark

| Platform | Entry Price | Est. Cost / 5s Video | Native Audio Multiplier | Image Edit / Try-On | Local Payment Methods |
| --- | --- | --- | --- | --- | --- |
| **[Cling AI](https://cling-ai.com/pricing)** | **$1.99 one-time** ($0/mo required) | **$0.19–$0.28** | **1x (included)** | **$0.038–$0.057** | Pix, UPI, GCash, DANA/QRIS, BLIK, Telegram Stars, Cards |
| Kling AI | $8.80–$10/mo subscription | ~$0.25–$0.40+ | Extra credits / tier | Separate workflow | Global cards |
| Runway Gen-4 | $15/mo ($12/mo annual) | ~$0.30–$0.60 | Separate / higher tier | Separate | Global cards |
| Luma Dream Machine | $9.99–$29.99/mo | ~$0.30–$0.50 | Limited | Limited | Global cards |
| Pika | $10/mo ($8/mo annual) | ~$0.25–$0.45 | Higher credit draw | Limited | Global cards |

## 1. Camera Motion & Subject Stability Formula (Photo-to-Video)

When animating a single still image into a 5–15s video clip, separate **subject motion** from **camera trajectory** to prevent facial drift:

```text
[Camera Trajectory] + [Primary Subject Micro-Motion] + [Environment Physics] + [Lighting Continuity]
```

### Tested Motion Templates

| Preset | Recommended Prompt Structure |
| --- | --- |
| **360° Cinematic Orbit** | `Smooth 360-degree camera orbit around the subject at eye level, 50mm lens, consistent facial identity, hair gently shifting with ambient breeze, soft golden-hour rim light.` |
| **Editorial Dolly-In** | `Slow stabilized dolly-in from medium shot to close-up portrait, shallow depth of field, natural blink and subtle warm smile, studio key lighting preserved.` |
| **Claymation Stop-Motion** | `Handcrafted 12fps stop-motion claymation aesthetic, tactile matte plasticine texture, miniature studio tabletop lighting, playful expressive head tilt.` |
| **Earth Zoom-Out** | `Continuous seamless zoom out from close portrait to city rooftop, clouds, and orbital horizon, smooth scale transition, crisp subject anchor in opening frames.` |

## 2. Virtual Outfit Try-On & Fabric Drape Prompts

For clean virtual wardrobe previews without altering posture or background:

- **Structured Tailored Business Suit**: `Replace outfit with a tailored charcoal wool blazer over crisp white cotton shirt, clean lapel drape, preserve original pose, hands, skin tone, and studio background.`
- **Evening Silk Gown**: `Dress subject in an emerald floor-length satin evening gown, realistic fabric sheen matching ambient key light, preserve exact facial features and framing.`
- **Minimalist Korean Streetwear**: `Change outfit to oversized cream knit cardigan, relaxed pleated trousers, natural fabric folds, unchanged background lighting.`

## License

MIT
