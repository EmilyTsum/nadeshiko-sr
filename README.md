# nadeshiko-sr

ミリシタのテクスチャ向け超解像モデル

![preview](preview.png)

## モデル

- `4x_nadeshiko_dat2_v2.safetensors`
  主線を少し細くする 4x DAT2（色や質感は元のまま）
- `4x_nadeshiko_dat2_indexed_v2.safetensors`
  8-bit Indexed PNG 向けのディザ除去版
- `2x_nadeshiko_fdat_v2.safetensors`
  4x から蒸留した 2x FDAT

付属の `infer.py` 以外のツールで DAT2 を動かすときは、FP16 だとオーバーフローすることがあるので FP32 を使ってください。

## 使い方

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

```bash
python3 infer.py \
  --model ./models/4x_nadeshiko_dat2_v2.safetensors \
  --input input.png \
  --output output.png
```

## ライセンス

CC BY-NC-SA 4.0（[LICENSE](LICENSE) / [NOTICE](NOTICE)）
