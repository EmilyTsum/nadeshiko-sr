# nadeshiko-sr

イラスト・ゲームテクスチャ向けの超解像モデルと推論スクリプトです。

![preview](preview.png)

## モデル（v2.0.0）

| 倍率 | ファイル名 | SHA-256 |
| :--- | :--- | :--- |
| 4x | `4x_nadeshiko_dat2_v2.safetensors` | `1ccdbbffef5b722d7530350bd65c5d3bb012384252567b06528cbb6378d14e2f` |
| 4x (8-bit Indexed PNG) | `4x_nadeshiko_dat2_indexed_v2.safetensors` | `895e3a1dc6e97a74e235dd27756a4584a7412dcfa3a7068909d0d7f53dd12371` |
| 2x | `2x_nadeshiko_fdat_v2.safetensors` | `ef0123c73a4ce820a9e8a8f784c6d6d56da4dea68d217675e70dcd047b08bced` |

- **4x（DAT2）**: 元絵の色味・質感の再現と、太りやすい主線の補正を重視したモデルです。
- **4x Indexed（DAT2）**: 誤差拡散ディザを含む 256 色パレット PNG 向けの派生モデルです。ディザを抑えつつ 4x と同じ傾向に揃えています。
- **2x（FDAT）**: 4x モデルから蒸留した軽量な 2 倍モデルです。

※ 推論には FP32 を使用してください（DAT2 は FP16 で数値オーバーフローを起こす場合があります）。旧バージョンは [Releases](https://github.com/EmilyTsum/nadeshiko-sr/releases) にあります。

## セットアップ

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdir -p ./models

# Releases からモデルをダウンロード
curl -L -o ./models/4x_nadeshiko_dat2_v2.safetensors https://github.com/EmilyTsum/nadeshiko-sr/releases/download/v2.0.0/4x_nadeshiko_dat2_v2.safetensors
curl -L -o ./models/4x_nadeshiko_dat2_indexed_v2.safetensors https://github.com/EmilyTsum/nadeshiko-sr/releases/download/v2.0.0/4x_nadeshiko_dat2_indexed_v2.safetensors
curl -L -o ./models/2x_nadeshiko_fdat_v2.safetensors https://github.com/EmilyTsum/nadeshiko-sr/releases/download/v2.0.0/2x_nadeshiko_fdat_v2.safetensors
```

## 実行

```bash
python3 infer.py \
  --model ./models/2x_nadeshiko_fdat_v2.safetensors \
  --input input.png \
  --output output.png
```
