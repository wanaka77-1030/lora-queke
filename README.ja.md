[中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

# queke · 鵲可（トリクシー）LoRA

HoYoverse『星布谷地 / Petit Planet』に登場する **Trixie（鹊可）** のキャラクター LoRA です。

**単語ひとつで描けます。** 学習時のキャプションから外見タグを意図的に削除したため、見た目はすべてトリガーワード `queke` が担います。髪色・瞳・服装・種族のタグを**追加しないでください**——ベースモデルの初期値に引き戻されます。

---

## クイックスタート

### Anima 版（おすすめ）

| | |
|---|---|
| ベースモデル | `anima-base-v1.0`（`qwen_3_06b` テキストエンコーダ + `qwen_image_vae`） |
| LoRA | `queke-anima-A.safetensors` |
| 強度 | **1.2** |
| プロンプト | `queke, 1girl, solo, <構図タグ>` |
| 解像度 | 768×1024 |
| サンプラー | steps 28 · cfg 5.0 · euler / simple |

ネガティブプロンプト：

```
worst quality, low quality, score_1, score_2, score_3, blurry, jpeg artifacts,
bad anatomy, bad hands, extra fingers, watermark, signature, artist name, text
```

### Illustrious 版

| | |
|---|---|
| ベースモデル | `Illustrious-XL-v2.0` |
| LoRA | `queke-v3.safetensors` |
| 強度 | **1.0**（CLIP も 1.0）—— 0.8 にすると別人になります |
| プロンプト | `queke, 1girl, solo, <構図タグ>` |
| 解像度 | 768×1024 |
| サンプラー | steps 30 · cfg 7.0 · euler / normal |

---

## 効く構図タグ

```
画角   full body · cowboy shot · upper body · close-up
アングル from behind · looking back over shoulder
ポーズ standing · sitting · walking · waving · jumping
表情   smiling · gentle smile · big smile · surprised expression
        calm expression · looking at viewer · looking away
```

## 書かない方がいいタグ

| 分類 | 例 | 理由 |
|---|---|---|
| 外見 | `blue hair` `purple eyes` `feather crest` | 学習時に削除済み。書くとベースモデルの先験が勝り、ありふれた青髪の別キャラになります |
| 種族 | `animal ears` `bird girl` `wings` `fluffy tail` | 同上。キャラクターの特徴は `queke` ひとつに集約されています |
| 服装 | `jacket` `tie` `skirt` | キャプションに含まれないため、結果を乱します |

**着せ替えは問題ありません。** `school uniform` や `dress` などの差し替えレイヤーは普通に機能します。上の三つは「本人の通常の姿を描きたい」場合にだけ当てはまります。

---

## ファイルとダウンロード

| ファイル | 内容 | 容量 |
|---|---|---|
| `queke-anima-A.safetensors` | Anima 版、おすすめ | 54.8 MB |
| `queke-anima-B.safetensors` | Anima 版の比較用（種族タグ入りのキャプションで学習） | 54.8 MB |
| `queke-v3.safetensors` | Illustrious 版、おすすめ | 162.6 MB |

Weight は [Releases](https://github.com/wanaka77-1030/lora-queke/releases) から直接ダウンロードできます（ログイン不要・ポイント不要）。
`examples/` には完成画像とその元画像を収録しています。パラメータは上の表を参照してください。

---

## 後処理

**拡大（アップスケール）だけ行ってください。再描画（img2img での作り直し）は避けてください。**

```
768×1024 → 4x-UltraSharp → lanczos で 1536×2048 に、1 枚あたり約 9 秒
```

理由：網点（ハーフトーン）やベタ塗り系の画风は、img2img で作り直すと規則的なドットがノイズに分解され、かえって劣化します。

---

## 既知の制限

1. **強度は十分にとる。** Anima 1.2、Illustrious 1.0。一段下げるとアイデンティティが崩れます。
2. **広い背景＋小さな人物は崩れます。** 被写体が画面の約 30% 以下になるとディテールが甘くなり、輪郭がぼやけます。背景を詳しく書くより `upper body` / `close-up` / `cowboy shot` の方が安全です。
3. **人物がもうひとり現れることがあります。** 他のキャラクターが写った学習画像は重みを下げましたが削除はしていません。`looking at viewer` と近景の組み合わせで抑えられます。
4. **近景で `smiling` をつけると鳥類らしい特徴が弱まり**、人間的な描画に寄ります。観測された現象で、原因は未検証です。

---

## ライセンスと免責

**Weight は非商用利用のみ。** 完全な条件は [LICENSE](LICENSE) をご覧ください。Anima 版の 2 つの Weight はベースモデル `anima-base-v1.0` の CircleStone Labs Non-Commercial License（および派生モデルに対する NVIDIA の条項）を継承します。**この制限は当方で選んだものではなく、解除もできません。**

**生成画像については一切の権利を主張しません。** 公開・二次創作・同人誌への収録は自由です。ただし鹊可 / トリクシーは HoYoverse『星布谷地』のキャラクターであり、キャラクターの権利は原著作権者に帰属します。本モデルから付与されるもの**ではありません**。商用利用の前に IP リスクをご自身でご確認ください。

**再アップロード禁止：** Weight（統合・量子化・追加学習したものを含む）を有料ダウンロード、有料会員制、レベニューシェア、寄付募集のあるプラットフォームにアップロードしたり、有料サービスの一部として提供したりしないでください。

商用ライセンスや権利に関するお問い合わせは LICENSE 末尾まで。転載の際は出典の明記をお願いします。

上位モデルのライセンス一覧：[NOTICES.md](NOTICES.md)
