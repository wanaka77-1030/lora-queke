[中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

# queke · 鹊可 LoRA

《星布谷地 / Petit Planet》Trixie（鹊可）角色 LoRA。

**提示词里只写一个词就能出她。** 训练时我们刻意把外貌描述从标注里删掉了，长相完全由触发词 `queke` 承载。所以**不要再写发色、瞳色、服装、物种**——写了反而会把画面推回底模的默认形象。

> **⚠ 关于右侧那个 Apache-2.0 标签**：那是 GitHub 读到 LICENSE 文件后自动打的，
> 只适用于**文档、代码与 `queke-v3.safetensors`**。
> `queke-anima-A` 和 `queke-anima-B` 是**非商业**的（底模强加，见 [LICENSE.ANIMA-NC](LICENSE.ANIMA-NC)）。
> 本仓库是复合许可，别只看那个标签。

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

## 授权

| 内容 | 许可 | 商用 |
|---|---|---|
| `queke-v3.safetensors`、文档、代码 | [Apache 2.0](LICENSE)，须保留 [NOTICE](NOTICE) 里的署名 | ✅ |
| `examples/` 示例图（即生成图） | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans) | ✅ 须署名
| `queke-anima-A` / `-B` | [非商业](LICENSE.ANIMA-NC)（继承底模，解除不了） | ❌ |
| 鹊可这个角色 | 归 HoYoverse，见 [IP-NOTICE.md](IP-NOTICE.md) | — |

**生成的图片：只要我们对它享有任何权利，这部分一律按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans) 授权给你**——可商用、可修改、可再分发，须署名（署名格式见 [NOTICE](NOTICE)）。
注意这句话的边界：AI 生成物是否构成作品、权利归谁，各法域尚无定论，我们**只处分自己那一份贡献**。鹊可的形象权利归 HoYoverse，CC BY 许可不了它——**涉及收钱的场景（周边、众筹、出版、商标）请先读 [IP-NOTICE.md](IP-NOTICE.md)**。
两者不矛盾：上游底模放开的，是**底模作者对产物不主张权利**；我们要署名的，是**我们自己的那份贡献**（选角、调参、训练、示例）。前者不是后者给的许可，后者也不改变前者。

上游许可链见 [NOTICES.md](NOTICES.md)；商业授权或侵权申诉见 [NOTICE](NOTICE) 末尾。
