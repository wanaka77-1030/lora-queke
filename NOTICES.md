# 上游许可清单

本仓库的 LoRA 是下列模型的衍生作品。它们的版权与许可条件不属于我们，
也不由本仓库传递。

| 组件 | 许可 | 对本仓库的影响 |
|---|---|---|
| `anima-base-v1.0`（CircleStone Labs，与 Comfy Org 合作） | CircleStone Labs Non-Commercial License；其自身又是 NVIDIA Cosmos-Predict2-2B-Text2Image 的衍生，叠加 NVIDIA Open Model License | `queke-anima-A/B` 必须非商业，见 LICENSE.ANIMA-NC |
| `Illustrious-XL-v2.0`（Onoma AI Research） | CreativeML Open RAIL-M | `queke-v3` 可商用，但须保留 RAIL 的使用限制条款 |
| `qwen_3_06b` text encoder · `qwen_image_vae`（Alibaba） | **未核实**：Apache-2.0 或 Qwen Research License | 按较严者对待。两代协议都不限制生成产物 |

Qwen 那两个文件的代次无法从文件名判断：Qwen-Image v1 是 Apache 2.0，
Qwen-Image-2.1 是 Qwen Research License（权重非商用）。核实方法是回到下载来源
页看 License 字段，或比对哈希。

四方的条款**都不约束产物（Outputs）**。真正约束商用的是角色本身，见 IP-NOTICE.md。
