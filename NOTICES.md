# 上游许可清单

本仓库的 LoRA 是下列模型的衍生作品。它们的版权与许可条件不属于我们，
也不由本仓库传递。

| 组件 | 许可 | 对本仓库的影响 |
|---|---|---|
| `anima-base-v1.0`（CircleStone Labs，与 Comfy Org 合作） | CircleStone Labs Non-Commercial License；其自身又是 NVIDIA Cosmos-Predict2-2B-Text2Image 的衍生，叠加 NVIDIA Open Model License | `queke-anima-A/B` 必须非商业，见 LICENSE.ANIMA-NC |
| `Illustrious-XL-v2.0`（Onoma AI Research） | CreativeML Open RAIL-M | `queke-v3` 可商用，但须保留 RAIL 的使用限制条款 |
| `qwen_3_06b` text encoder · `qwen_image_vae`（Alibaba） | **未核实**：Apache-2.0 或 Qwen Research License | 按较严者对待。两代协议都不限制生成产物 |

## 分发 queke-v3 时必须附带的条款（RAIL-M 传递义务）

CreativeML 系列的许可结构决定了：使用限制不是建议，是随模型一起走的条件，
**漏掉这一节的分发不合规**。任何人再分发 queke-v3（含融合、量化、继续训练版本）时，
必须同时声明以下限制：

```
不得用于：
· 违反法律、欺骗性、伤害性的用途
· 制造或传播儿童性虐待材料
· 对真实个人的仇恨、歧视、骚扰内容
· 未经同意侵犯他人隐私（含可识别真人的人脸）
· 用于医疗、法律、金融、执法、招聘等场景的自动决策而不做专业审核
· 冒充真实人物或真实机构的官方身份
```

这是 Illustrious-XL-v2.0 所采用的 CreativeML Open RAIL-M 对衍生模型的既有要求，
不是本仓库增设的条件。Apache 2.0 本身不含这些条款，因此不能单靠 LICENSE 表达。

## 其余说明

Qwen 那两个文件的代次无法从文件名判断：Qwen-Image v1 是 Apache 2.0，
Qwen-Image-2.1 是 Qwen Research License（权重非商用）。核实方法是回到下载来源
页看 License 字段，或比对哈希。

四方的条款**都不约束产物（Outputs）**。真正约束商用的是角色本身，见 IP-NOTICE.md。
