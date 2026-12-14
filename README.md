# nadeshiko-sr

ミリシタのテクスチャ向け超解像モデル

![preview](preview.png)

## モデル

- `4x_nadeshiko_dat2_v2.safetensors`
  4x DAT2。色や質感を保ちつつ主線を少し細くする方向
- `4x_nadeshiko_dat2_indexed_v2.safetensors`
  8-bit パレット PNG 向け。ディザ除去
- `2x_nadeshiko_fdat_v2.safetensors`
  4x から蒸留した 2x FDAT

DAT2 は FP16 でオーバーフローすることがあるので FP32 推奨

## 使い方

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

python3 infer.py \
  --model ./models/4x_nadeshiko_dat2_v2.safetensors \
  --input input.png \
  --output output.png
```
