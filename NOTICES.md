# NOTICES · 上游许可清单

本仓库发布的 LoRA 权重是在下列第三方模型之上训练得到的**衍生作品**。
这些模型的版权与许可条件不属于本仓库作者，本文件只做记录，不构成再授权。

| 组件 | 作者 | 许可证 | 对衍生的影响 |
|---|---|---|---|
| `anima-base-v1.0` | CircleStone Labs（与 Comfy Org 合作） | **CircleStone Labs Non-Commercial License** | 模型与衍生模型仅限非商业使用，本 LoRA 的 Anima 版继承该限制，不可解除 |
| ↳ 其上溯 | NVIDIA Cosmos-Predict2-2B-Text2Image | **NVIDIA Open Model License Agreement** | Anima 自述为 Cosmos 的 Derivative Model，故该协议对衍生链同样适用 |
| `Illustrious-XL-v2.0` | Onoma AI Research (Karimen) | **CreativeML Open RAIL-M** | 允许商用与微调；含伦理使用限制条款；发布者保留对违规使用的运行时限制权 |
| `qwen_3_06b_base`（text encoder） | Alibaba Qwen Team | **待核实** | 见下方说明 |
| `qwen_image_vae` | Alibaba Qwen Team | **待核实** | 见下方说明 |

## 关于 Qwen 那两个文件

Qwen-Image 家族两代许可不同，且差别是决定性的：

```
Qwen-Image (v1, 20B)        Apache 2.0                 允许商用
Qwen-Image-2.1 (7.1B)       Qwen Research License      权重仅限研究/非商用，商用需授权
```

本仓库训练与推理所用的 `qwen_3_06b_base.safetensors` 与 `qwen_image_vae.safetensors`
**取自哪一代尚未核实**。两者文件名单身不能区分代次，本地权重头部亦未记录许可证信息。

在核实之前，按**较严格的那一种**（Qwen Research License）对待。

值得注意的一点：两代协议都**只约束权重本身，不约束生成产物**。因此不论结果如何，
用本模型出图都不受 Qwen 条款限制。

> 核实方法：查下载来源页面（Hugging Face / ModelScope 的仓库页 License 字段），
> 或比对文件哈希与官方仓库中同名文件的发布记录。

## 生成的图片

CircleStone、NVIDIA、CreativeML、Qwen 四方的条款**均不对产物（Outputs）主张权利**。

但**角色本身是另一回事**：鹊可 / Trixie 是 HoYoverse《星布谷地 / Petit Planet》的角色，
其形象权利归原版权方，不受上述任何一条许可影响。

米哈游在《崩坏：星穹铁道》同人指引 V3.0 补充问答中已就 AI 制图明确表态：
**「AI 制图违反同人制品规则中『提取官方内容模型并销售的盈利行为』，不予授权」**。
完整说明与出处见 [IP-NOTICE.md](IP-NOTICE.md)。

## 未随本仓库分发的内容

以下内容仅在本仓库文档中被**提及**，并未包含在任何下载包里，其许可也不由本仓库传递：

```
4x-UltraSharp        超分模型，使用者需自行获取
Anima-Standalone-Trainer   训练脚本，见其上游仓库
训练用素材            游戏官方截图与社区立绘，版权归原版权方，未随包发布
```

## 本仓库自身的授权

见 [LICENSE](LICENSE)。要点：权重非商业、不得搬运至收费平台、生成图不主张权利、
转发需署名。
