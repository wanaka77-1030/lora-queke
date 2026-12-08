[中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

# queke · Trixie (鹊可) LoRA

HoYoverse 《星布谷地 / Petit Planet》 등장인물 **Trixie(鹊可)** 캐릭터 LoRA입니다.

**단어 하나로 나옵니다.** 학습 캡션에서 외형 태그를 의도적으로 삭제했기 때문에, 얼굴과 복장은 오직 트리거 단어 `queke`가 담당합니다. 머리색·눈·의상·종족 태그를 **추가하지 마세요** — 베이스 모델의 기본값으로 되돌아갑니다.

> **⚠ 오른쪽의 Apache-2.0 배지について**: GitHub 이 LICENSE 파일을 읽고 자동으로 표시한 것뿐이며,
> 적용 범위는 **문서·코드·`queke-v3.safetensors`** 입니다.
> `queke-anima-A` 와 `queke-anima-B` 는 **비상업**입니다 (베이스 모델이 부과, [LICENSE.ANIMA-NC](LICENSE.ANIMA-NC) 참고).
> 이 저장소는 복수 라이선스입니다. 배지만 보지 마세요.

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

## 라이선스

| 대상 | 라이선스 | 상업 이용 |
|---|---|---|
| `queke-v3.safetensors`·문서·코드 | [Apache 2.0](LICENSE), [NOTICE](NOTICE) 의 귀속 표기 유지 | ✅ |
| `examples/` 예시 이미지 (= 생성 결과물) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko) | ✅ 출처 표기 시 가능
| `queke-anima-A` / `-B` | [비상업](LICENSE.ANIMA-NC) (베이스 모델에서 상속, 해제 불가) | ❌ |
| Trixie 캐릭터 자체 | HoYoverse 소속, [IP-NOTICE.md](IP-NOTICE.md) 참고 | — |

**생성 이미지에 대해 우리가 권리를 가진 범위에서 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko) 의 조건으로 허락합니다** — 상업 이용·수정·재배포 가능, 출처 표기 필수 (표기 예시는 [NOTICE](NOTICE)).
다만 이 문장의 범위에 주의하세요. AI 생성물이 저작물로 인정되는지, 그 권리가 누구에게 귀속되는지는 국가마다 확정되지 않았습니다. 우리가 처분할 수 있는 것은 **우리의 기여분뿐**입니다. Trixie(鹊可)의 캐릭터 권리는 HoYoverse 에 속하므로 CC BY 로 허락할 수 없습니다. **굿즈·크라우드펀딩·출판·상표처럼 금전이 얽히는 용도는 반드시 [IP-NOTICE.md](IP-NOTICE.md) 를 먼저 읽어 주세요.**
모순이 아닙니다. 베이스 모델 측이 풀어준 것은 「결과물에 권리를 주장하지 않는다」는 것이고, 우리의 표기 요구는 「우리의 기여분」에 대한 것입니다. 앞자는 우리가 주는 허락이 아니며, 뒷자는 앞자를 바꾸지 않습니다.

상위 라이선스 목록: [NOTICES.md](NOTICES.md). 상업·권리 관련 문의: [NOTICE](NOTICE) 맨 아래.
