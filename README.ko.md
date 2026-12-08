[中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

# queke · Trixie (鹊可) LoRA

HoYoverse 《星布谷地 / Petit Planet》 등장인물 **Trixie(鹊可)** 캐릭터 LoRA입니다.

**단어 하나로 나옵니다.** 학습 캡션에서 외형 태그를 의도적으로 삭제했기 때문에, 얼굴과 복장은 오직 트리거 단어 `queke`가 담당합니다. 머리색·눈·의상·종족 태그를 **추가하지 마세요** — 베이스 모델의 기본값으로 되돌아갑니다.

---

## 빠른 시작

### Anima 버전 (권장)

| | |
|---|---|
| 베이스 모델 | `anima-base-v1.0` (`qwen_3_06b` 텍스트 인코더 + `qwen_image_vae`) |
| LoRA | `queke-anima-A.safetensors` |
| 강도 | **1.2** |
| 프롬프트 | `queke, 1girl, solo, <구도 태그>` |
| 해상도 | 768×1024 |
| 샘플러 | steps 28 · cfg 5.0 · euler / simple |

네거티브 프롬프트:

```
worst quality, low quality, score_1, score_2, score_3, blurry, jpeg artifacts,
bad anatomy, bad hands, extra fingers, watermark, signature, artist name, text
```

### Illustrious 버전

| | |
|---|---|
| 베이스 모델 | `Illustrious-XL-v2.0` |
| LoRA | `queke-v3.safetensors` |
| 강도 | **1.0** (CLIP도 1.0) — 0.8로 내리면 다른 인물이 됩니다 |
| 프롬프트 | `queke, 1girl, solo, <구도 태그>` |
| 해상도 | 768×1024 |
| 샘플러 | steps 30 · cfg 7.0 · euler / normal |

---

## 잘 먹는 구도 태그

```
화각   full body · cowboy shot · upper body · close-up
각도   from behind · looking back over shoulder
포즈   standing · sitting · walking · waving · jumping
표정   smiling · gentle smile · big smile · surprised expression
        calm expression · looking at viewer · looking away
```

## 쓰면 안 되는 태그

| 종류 | 예시 | 이유 |
|---|---|---|
| 외형 | `blue hair` `purple eyes` `feather crest` | 학습 시 삭제되었습니다. 넣으면 베이스 모델의 사전 확률이 이겨서 흔한 파란 머리 다른 인물이 나옵니다 |
| 종족 | `animal ears` `bird girl` `wings` `fluffy tail` | 위와 동일. 캐릭터 특징은 `queke` 하나에 모아져 있습니다 |
| 의상 | `jacket` `tie` `skirt` | 캡션에 없어서 결과를 오염시킵니다 |

**의상 교체는 괜찮습니다.** `school uniform`, `dress` 같은 교체 레이어는 정상적으로 작동합니다. 위 세 가지는 "본인의 기본 모습을 그리고 싶을 때"만 해당됩니다.

---

## 파일 및 다운로드

| 파일 | 설명 | 용량 |
|---|---|---|
| `queke-anima-A.safetensors` | Anima 버전, 권장 | 54.8 MB |
| `queke-anima-B.safetensors` | Anima 비교 학습분 (종족 태그가 들어간 캡션) | 54.8 MB |
| `queke-v3.safetensors` | Illustrious 버전, 권장 | 162.6 MB |

가중치는 [Releases](https://github.com/wanaka77-1030/lora-queke/releases) 페이지에서 바로 다운로드됩니다 (로그인·크레딧 불필요).
`examples/` 폴더에는 완성 이미지와 원본 이미지가 들어 있으며, 파라미터는 위 표를 참고하세요.

---

## 후처리

**업스케일만 하세요. 리샘플링(img2img로 다시 그리기)은 피하세요.**

```
768×1024 → 4x-UltraSharp → lanczos로 1536×2048, 장당 약 9초
```

이유: 하프톤(網点)이나 평색 계열 화풍은 img2img로 다시 그리면 규칙적인 도트가 노이즈로 흩어져서 오히려 나빠집니다.

---

## 알려진 제약

1. **강도는 충분히.** Anima 1.2, Illustrious 1.0. 한 단계 낮추면 캐릭터 정체성이 무너집니다.
2. **넓은 배경 + 작은 인물은 붕괴됩니다.** 피사체가 화면의 약 30% 이하로 내려가면 디테일이 무르고 윤곽이 흐려집니다. 배경을 길게 쓰기보다 `upper body` / `close-up` / `cowboy shot`이 안전합니다.
3. **다른 인물이 스스로 나타날 수 있습니다.** 다른 캐릭터가 포함된 학습 이미지는 가중치를 낮추기만 하고 삭제하지 않았습니다. `looking at viewer`와 클로즈업을 함께 쓰면 억제됩니다.
4. **클로즈업에서 `smiling`을 넣으면 조류 특징이 약해져** 사람에 가까운 그림이 됩니다. 관측된 현상이며 원인은 검증하지 않았습니다.

---

## 라이선스 및 면책

이 저장소는 **두 가지 라이선스**를 함께 씁니다. 우리가 그렇게 골라서 그렇 게 아니라, 상위 모델의 조건이 다르기 때문입니다.

| 내용 | 라이선스 | 상업 이용 |
|---|---|---|
| `queke-v3.safetensors` | **Apache 2.0** | ✅ 가능 ([NOTICE](NOTICE)의 귀속 표기를 유지할 때) |
| 문서, 예시 이미지, 스크립트 | **Apache 2.0** | ✅ 가능 |
| `queke-anima-A` / `-B` | 비상업(상속) | ❌ 불가 — [LICENSE.ANIMA-NC](LICENSE.ANIMA-NC) 참고 |
| Trixie 캐릭터 자체 | **아무도 권한을 부여하지 않았습니다** | ❌ [IP-NOTICE.md](IP-NOTICE.md) 참고 |

Apache 2.0 는 OSI 인증된 오픈소스 라이선스입니다(전문은 [LICENSE](LICENSE)). 상업 이용을 허용하지만 제 4(d) 조에 따라 재배포하는 사람은 NOTICE 의 귀속 표기를 그대로 두어야 합니다. 이는 허락의 조건이므로 지키지 않으면 라이선스를 잃습니다.

Anima 버전 두 가중치는 `anima-base-v1.0` 의 CircleStone Labs Non-Commercial License(및 파생 모델에 대한 NVIDIA 조항)를 상속합니다. **이 제한은 우리가 정한 것이 아니며, 해제할 수도 없습니다.** 상위 쪽에서 상업 권리를 받지 못했기에 우리가 드릴 수도 없습니다.

**생성 이미지에 대해서는 어떤 권리도 주장하지 않습니다.** 공개, 2차 창작, 동인지 수록 모두 가능합니다. 단, Trixie(鹊可) 는 HoYoverse 《星布谷地 / Petit Planet》의 캐릭터이므로 캐릭터에 대한 권리는 원 저작권자에게 있으며, 본 모델로부터 부여되는 것이 **아닙니다**.

상업 라이선스나 권리 관련 문의는 [NOTICE](NOTICE) 맨 아래로. 상위 모델 라이선스 목록: [NOTICES.md](NOTICES.md).

**이것도 꼭 보세요**: [IP-NOTICE.md](IP-NOTICE.md). miHoYo 는 Honkai: Star Rail 2차 창작 가이드라인 V3.0 Q&A 에서 "AI 제작물은 공식 콘텐츠 모델을 추출해 판매하는 행위에 해당하므로 굿즈 제작을 승인하지 않는다" 고 명시했습니다. 이 모델로 만든 이미지로 굿즈를 만들거나 상표·저작권 등록은 불가합니다. 개인 2차 창작은 문제없습니다.
