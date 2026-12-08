# nadeshiko-sr

ミリシタのテクスチャ用超解像モデルと推論環境です。

![preview](preview.png)

## モデル（v2.0.0）

| 倍率 | ファイル名 | SHA-256 |
| :--- | :--- | :--- |
| 4x | `4x_nadeshiko_dat2_v2.safetensors` | `1ccdbbffef5b722d7530350bd65c5d3bb012384252567b06528cbb6378d14e2f` |
| 4x (8-bit Indexed PNG) | `4x_nadeshiko_dat2_indexed_v2.safetensors` | `895e3a1dc6e97a74e235dd27756a4584a7412dcfa3a7068909d0d7f53dd12371` |
| 2x | `2x_nadeshiko_fdat_v2.safetensors` | `ef0123c73a4ce820a9e8a8f784c6d6d56da4dea68d217675e70dcd047b08bced` |

- **4x**: 元の絵の質感と色への忠実さを重視した DAT2 です。ゲーム内テクスチャの線が元のイラストより太く出る分を補正して、線を細く復元します。
- **4x (8-bit Indexed PNG)**: 4x を初期値にした、256色パレット PNG（誤差拡散ディザ付き）専用の派生モデルです。ディザの粒を消し、線の細さと色は 4x と揃えています。
- **2x**: 4x を先生にして蒸留した FDAT です。4x の出力を Lanczos-3 で 1/2 にした結果に合わせて学習しています。構造は v1 と同じなので、速さは変わりません。

どのモデルも FP32 で推論してください（DAT は FP16 だと値があふれることがあります）。v1 のモデルは [Releases](https://github.com/EmilyTsum/nadeshiko-sr/releases) に残っています。

## セットアップ

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdir -p ./models
# モデルは Releases からダウンロードして ./models に配置
# https://github.com/EmilyTsum/nadeshiko-sr/releases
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
