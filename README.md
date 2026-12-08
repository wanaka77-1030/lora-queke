[中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

# queke · 鹊可 LoRA

《星布谷地 / Petit Planet》Trixie（鹊可）角色 LoRA。

**提示词里只写一个词就能出她。** 训练时我们刻意把外貌描述从标注里删掉了，长相完全由触发词 `queke` 承载。所以**不要再写发色、瞳色、服装、物种**——写了反而会把画面推回底模的默认形象。

---

## 快速上手

### Anima 版（推荐）

| | |
|---|---|
| 底模 | `anima-base-v1.0`（配 `qwen_3_06b` text encoder + `qwen_image_vae`） |
| LoRA | `queke-anima-A.safetensors` |
| 强度 | **1.2** |
| 提示词 | `queke, 1girl, solo, <构图词>` |
| 分辨率 | 768×1024 |
| 采样 | steps 28 · cfg 5.0 · euler / simple |

负面词（可直接复制）：

```
worst quality, low quality, score_1, score_2, score_3, blurry, jpeg artifacts,
bad anatomy, bad hands, extra fingers, watermark, signature, artist name, text
```

### Illustrious 版

| | |
|---|---|
| 底模 | `Illustrious-XL-v2.0` |
| LoRA | `queke-v3.safetensors` |
| 强度 | **1.0**（CLIP 也 1.0）—— 降到 0.8 会出成别的形象 |
| 提示词 | `queke, 1girl, solo, <构图词>` |
| 分辨率 | 768×1024 |
| 采样 | steps 30 · cfg 7.0 · euler / normal |

---

## 实测可用的构图词

```
景别   full body · cowboy shot · upper body · close-up
角度   from behind · looking back over shoulder
动作   standing · sitting · walking · waving · jumping
表情   smiling · gentle smile · big smile · surprised expression
        calm expression · looking at viewer · looking away
```

## 不要写这些

| 类型 | 例子 | 原因 |
|---|---|---|
| 外貌 | `blue hair` `purple eyes` `feather crest` | 训练时已删除，写了等于给底模先验让路，会跑成通用蓝发角色 |
| 物种 | `animal ears` `bird girl` `wings` `fluffy tail` | 同上，角色特征由 `queke` 一个词承载 |
| 服装 | `jacket` `tie` `skirt` | 训练标注里没有，加了会污染画面 |

**想换装是另一回事**：`school uniform`、`dress` 这类替换层可以正常写，上面三条只针对"想画出她本人默认形象"的情况。

---

## 文件与下载

| 文件 | 说明 | 大小 |
|---|---|---|
| `queke-anima-A.safetensors` | Anima 版，推荐 | 54.8 MB |
| `queke-anima-B.safetensors` | Anima 版对照训练（标注不含物种词） | 54.8 MB |
| `queke-v3.safetensors` | Illustrious 版，推荐 | 162.6 MB |

权重在 [Releases](https://github.com/wanaka77-1030/lora-queke/releases) 页下载，不需要登录、不需要积分。
本仓库 `examples/` 目录里是成品图与对应原图，参数见上表。

---

## 后期处理

**只做超分，不要二次采样重绘。**

```
768×1024 原图 → 4x-UltraSharp 放大 → lanczos 收到 1536×2048，约 9 秒/张
```

原因：网点、平涂这类画风一旦被二次采样重绘，规律网点会被重新撒成脏噪点，画面反而变差。

---

## 已知限制

1. **强度要给够。** Anima 1.2、Illustrious 1.0，低一档身份就会滑走。
2. **大场景 + 小人物会崩。** 主体占画面低于约 30% 时细节守不住、边缘发虚。用 `upper body` / `close-up` / `cowboy shot` 比写大环境更安全。
3. **个别构图会自己冒出第二个人物。** 训练集里含其他角色的图做过降权但未剔除；写 `looking at viewer` 配合近景可以压住。
4. **近景 + `smiling` 时兽形特征会减弱**，画面更偏人形。这是实测现象，原因未验证。

---

## 授权与声明

这个仓库用两套条款，不是因为想搞复杂，是因为上游给了我们两套。

| 内容 | 许可 | 能商用吗 |
|---|---|---|
| `queke-v3.safetensors` | **Apache 2.0** | ✅ 能，但必须携带 [NOTICE](NOTICE) 里的署名 |
| 文档、示例图、以后的脚本 | **Apache 2.0** | ✅ 能 |
| `queke-anima-A` / `-B` | 非商业（继承底模） | ❌ 不能，见 [LICENSE.ANIMA-NC](LICENSE.ANIMA-NC) |
| 鹊可这个角色本身 | **不属于我们，也没人授权过** | ❌ 见 [IP-NOTICE.md](IP-NOTICE.md) |

Apache 2.0 是 OSI 认证的开源许可（全文见 [LICENSE](LICENSE)）。它允许商用，但第 4(d) 条要求任何再分发的人必须保留 NOTICE 里的归属声明——这是许可条件，不遵守就自动失去授权。

Anima 那两个权重的限制来自 `anima-base-v1.0` 的 CircleStone Labs Non-Commercial License（叠加 NVIDIA 对衍生模型的条款）。**这一层不是我们选的，也解除不了**：上游没把商用权交给我们，我们就没法交给你。

**生成的图：我们不主张任何权利。** 发布、二创、做同人志都随意。但鹊可是 HoYoverse《星布谷地》的角色，形象权利归原版权方，不因本模型而获得授权——**商用请自行评估 IP 风险**。

需要商业授权、或者认为本仓库有侵权之处，请联系我们（见 [NOTICE](NOTICE) 末尾）。各底模与依赖的许可证清单：[NOTICES.md](NOTICES.md)。

**另外这份一定要看**：[IP-NOTICE.md](IP-NOTICE.md) —— 角色 IP 的实际边界。米哈游在《崩坏：星穹铁道》同人指引 V3.0 补充问答里写明「**AI 制图违反同人制品规则中"提取官方内容模型并销售的盈利行为"，不予授权**」，也就是说用本模型生成的形象做实体周边、申请商标、登记著作权，目前都是不被允许的。同人自娱完全没问题。
