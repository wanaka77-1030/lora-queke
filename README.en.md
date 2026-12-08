[中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

# queke · Magpie Trixie LoRA

Character LoRA for **Trixie (鹊可)** from HoYoverse's *Petit Planet* / 《星布谷地》.

**One word is enough.** Appearance tags were deliberately removed from the training captions, so the trigger word `queke` carries the whole look. Do **not** add hair / eye / outfit / species tags — they push the result back toward the base model's defaults.

---

## Quick start

### Anima version (recommended)

| | |
|---|---|
| Base model | `anima-base-v1.0` (with `qwen_3_06b` text encoder + `qwen_image_vae`) |
| LoRA | `queke-anima-A.safetensors` |
| Strength | **1.2** |
| Prompt | `queke, 1girl, solo, <framing tags>` |
| Resolution | 768×1024 |
| Sampler | steps 28 · cfg 5.0 · euler / simple |

Negative prompt:

```
worst quality, low quality, score_1, score_2, score_3, blurry, jpeg artifacts,
bad anatomy, bad hands, extra fingers, watermark, signature, artist name, text
```

### Illustrious version

| | |
|---|---|
| Base model | `Illustrious-XL-v2.0` |
| LoRA | `queke-v3.safetensors` |
| Strength | **1.0** (CLIP 1.0 too) — dropping to 0.8 produces a different character |
| Prompt | `queke, 1girl, solo, <framing tags>` |
| Resolution | 768×1024 |
| Sampler | steps 30 · cfg 7.0 · euler / normal |

---

## Framing tags that work

```
Framing   full body · cowboy shot · upper body · close-up
Angle     from behind · looking back over shoulder
Pose      standing · sitting · walking · waving · jumping
Expression smiling · gentle smile · big smile · surprised expression
          calm expression · looking at viewer · looking away
```

## What NOT to write

| Type | Examples | Why |
|---|---|---|
| Appearance | `blue hair` `purple eyes` `feather crest` | Removed during training; adding them hands the image back to the base model's prior and you get a generic blue-haired character |
| Species | `animal ears` `bird girl` `wings` `fluffy tail` | Same — `queke` alone carries the character features |
| Outfit | `jacket` `tie` `skirt` | Not in the training captions, they pollute the result |

**Changing her outfit is fine.** `school uniform`, `dress` and other swappable layers work normally. The three rules above apply only when you want her default look.

---

## Files & download

| File | Notes | Size |
|---|---|---|
| `queke-anima-A.safetensors` | Anima version, recommended | 54.8 MB |
| `queke-anima-B.safetensors` | Anima control training (captions without species tags) | 54.8 MB |
| `queke-v3.safetensors` | Illustrious version, recommended | 162.6 MB |

Weights are attached to [Releases](https://github.com/wanaka77-1030/lora-queke/releases) — no login, no credits.
`examples/` in this repo holds the finished images plus their raw outputs; parameters are in the table above.

---

## Post-processing

**Upscale only. Do not re-sample.**

```
768×1024 → 4x-UltraSharp → lanczos down to 1536×2048, about 9 s per image
```

Reason: halftone dots and flat colour get destroyed by img2img refinement — regular dot patterns get re-scattered into noise.

---

## Known limits

1. **Keep the strength up.** Anima 1.2, Illustrious 1.0. One step lower and the identity slides away.
2. **Wide shots with a small character break down.** Below roughly 30% subject coverage, details soften and edges go blurry. `upper body` / `close-up` / `cowboy shot` are safer than describing a big environment.
3. **A second character can appear on its own.** Images containing other characters were down-weighted but not removed from the training set. `looking at viewer` plus a close framing keeps it away.
4. **Close-up + `smiling` weakens the avian features**, making her read more human. Observed behaviour; cause not verified.

---

## License & disclaimer

This repository carries **two licenses**, not by preference but because our upstreams gave us two.

| Content | License | Commercial OK |
|---|---|---|
| `queke-v3.safetensors` | **Apache 2.0** | ✅ yes, provided you keep the attribution in [NOTICE](NOTICE) |
| Docs, example images, scripts | **Apache 2.0** | ✅ yes |
| `queke-anima-A` / `-B` | Non-commercial (inherited) | ❌ no — see [LICENSE.ANIMA-NC](LICENSE.ANIMA-NC) |
| The character Trixie herself | **Not licensed by anyone here** | ❌ see [IP-NOTICE.md](IP-NOTICE.md) |

Apache 2.0 is an OSI-approved open-source license (full text in [LICENSE](LICENSE)). It permits commercial use, but clause 4(d) requires every redistributor to carry the attribution in [NOTICE](NOTICE). That is a condition of the grant — drop it and you lose the license.

The two Anima weights inherit the CircleStone Labs Non-Commercial License of `anima-base-v1.0` (plus NVIDIA's terms for derivative models). **We did not choose that layer and we cannot lift it:** commercial rights were never granted to us, so we have none to pass on.

**Generated images: we claim nothing.** Publish them, remix them, put them in a doujinshi — all fine. But Trixie is a HoYoverse character from *Petit Planet*; her rights belong to the rights holder and are **not** granted by this model. Assess IP risk before any commercial use.

For commercial licensing or to report an IP concern, contact us (end of [NOTICE](NOTICE)). Upstream license chain: [NOTICES.md](NOTICES.md).

**Please also read** [IP-NOTICE.md](IP-NOTICE.md). miHoYo states in its Honkai: Star Rail fan-work guidelines (V3.0, Q&A 6) that *AI-generated artwork violates the rule against "extracting official content models and selling it", and is not authorized for merchandise*. So using images from this model for physical goods, trademarks or copyright registration is not permitted. Personal fan use is fine.
