# nadeshiko-sr

ミリシタのテクスチャ向けに学習した超解像モデルと推論スクリプトです。

![preview](preview.png)

## モデル

重みは [Releases](https://github.com/EmilyTsum/nadeshiko-sr/releases) に置いてあります（最新は v2.0.0）。

- `4x_nadeshiko_dat2_v2.safetensors` — 4x DAT2。色や質感を崩さず、太めの主線を少し細くする方向で学習しています
- `4x_nadeshiko_dat2_indexed_v2.safetensors` — 4x DAT2 の 8-bit パレット PNG 向け。ディザを消しつつ 4x と揃えています
- `2x_nadeshiko_fdat_v2.safetensors` — 4x から蒸留した 2x FDAT

DAT2 は FP16 だとオーバーフローすることがあるので FP32 で回してください。

## 使い方

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Releases からモデルを `./models` に落として実行します。

```bash
python3 infer.py \
  --model ./models/4x_nadeshiko_dat2_v2.safetensors \
  --input input.png \
  --output output.png
```
