# AI Photo-to-Video & Virtual Outfit Try-On Prompt Playbook (2026)

An open-source, production-tested collection of structured camera motion, lighting, and fabric-consistency prompts for browser-based AI photo-to-video animation, virtual outfit try-on, and stylized portrait generation.

- **Interactive Prompt Builder (GitHub Pages)**: [https://zhuweiwei666.github.io/ai-video-prompt-playbook/](https://zhuweiwei666.github.io/ai-video-prompt-playbook/)
- **Live Browser Reference Workflows**:
  - [Photo-to-Video Motion Templates (Cling AI)](https://cling-ai.com/photo-to-video)
  - [AI Dress Up & Virtual Outfit Try-On](https://cling-ai.com/dress-up)
  - [Browser AI Image Generator](https://cling-ai.com/image-generator)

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
