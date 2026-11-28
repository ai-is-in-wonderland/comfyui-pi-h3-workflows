# pi-H3 ワークフロー（ComfyUI）

[English](README.en.md) | **日本語**

バージョン：V1（2026-11-28）

YouTube チャンネル **AI is in Wonderland** の動画で使った、pi-H3（MiniMax H3 を 2・4 ステップで速く動かす）の ComfyUI ワークフローです。音つきの動画を作ります。ワークフローは無料で使えます。

## 解説の動画と記事

- YouTube：[pi-H3｜MiniMax H3 が2ステップで倍速！ワークフロー配布＋解説、画質徹底検証【ComfyUI】](https://youtu.be/MV8GNW9q0f0)
- note：[くわしい解説記事](https://note.com/modern_macaw478/n/n104806176b09)

## 2 種類のワークフロー

| ワークフロー | できること |
|---|---|
| **ti2v**（text / image to video） | 文章から・最初の絵から・最初と最後の絵から。使わない絵は、First Frame・Last Frame のグループごとバイパスします。 |
| **r2v**（reference to video） | 参照画像（三面図など 1〜2 枚）から。参照画像 2 は、使う時だけ「Reference 2 (un-bypass to use)」のグループのバイパスを外します。 |

どちらも、長さは**秒**で入れます（コマ数は Math Expression のノードが計算します）。

## お使いの GPU とワークフロー

`workflows/` の中から、お使いの GPU に合うファイルを 1 つ開きます（違うのは Spark のノードだけです）。

| お使いの GPU | ti2v | r2v |
|---|---|---|
| RTX 30 シリーズ・RTX A6000 など | pi-H3_ti2v_2step_4step_RTX30_SM86.json | pi-H3_r2v_2step_4step_RTX30_SM86.json |
| RTX 40 シリーズ・RTX 6000 Ada など | pi-H3_ti2v_2step_4step_RTX40_SM89.json | pi-H3_r2v_2step_4step_RTX40_SM89.json |
| RTX 50 シリーズ・RTX PRO Blackwell など | pi-H3_ti2v_2step_4step_RTX50_SM120.json | pi-H3_r2v_2step_4step_RTX50_SM120.json |

GPU の名前は、タスクマネージャー →「パフォーマンス」→「GPU」で確かめられます。表に無い GPU の時は、Spark のノードを選んで Ctrl＋B（バイパス）してください。遅くなりますが動きます。

ComfyUI は 0.45.0 以上が必要です。

## 必要なカスタムノード（2 つ）

**ComfyUI-piFlow**（1.4.2 以上）：pi-H3 を動かす部品

ComfyUI **Manager** → Custom Nodes Manager → `piflow` を検索 → **ComfyUI-piFlow**（作者 Lakonik）→ Install

[github.com/Lakonik/ComfyUI-piFlow](https://github.com/Lakonik/ComfyUI-piFlow)

**ComfyUI-Spark-H3**：計算を間引いて速くする部品（Spark）

Manager で `Spark-H3` を検索 → Install（入れる時に GitHub からファイルを取るので、ネットにつながっている必要があります）。

[github.com/zechengtang/Spark-H3](https://github.com/zechengtang/Spark-H3)

入れ終わったら ComfyUI を再起動します。

Spark-H3 を入れると、お使いの GPU に合った Spark のノードが自動で入ります（ノードの名前に SM86・SM89・SM120 が付きます）。NVIDIA の RTX 30・40・50 シリーズ（と同じ世代のプロ向けの RTX）専用です。ワークフローは、お使いの GPU に合うファイルを開いてください。

## ダウンロードするモデル

**models/diffusion_models**（21.0GB）

どちらか1つ（ふつうは int8_convrot）

[minimax_h3_fl2va_pruned_int8_convrot](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors)

[minimax_h3_fl2va_pruned_fp8_scaled](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_fp8_scaled.safetensors)

**models/text_encoders**（15.7GB）

[qwen3vl_32b_minimax_h3_nvfp4_awq](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors)

**models/vae**（2.8GB・0.6GB）

[minimax_h3_video_vae_int8_convrot](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors)

[minimax_h3_audio_vae_fp32](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors)

**models/loras**（2.2GB ずつ・使う方だけでよい）

[pi_h3_2step_dwd_adapter_int8_convrot](https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_2step_dwd_adapter_int8_convrot.safetensors)

[pi_h3_4step_dwd_adapter_int8_convrot](https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_4step_dwd_adapter_int8_convrot.safetensors)

モデルは、RTX 30・40・50 シリーズのどれでも同じファイルで動きます。文章の読み取り（nvfp4）は RTX 50 シリーズで特に速くなります。本体（diffusion_models）の int8_convrot は、CUDA 13.0 用の PyTorch（cu130）が必要です。使えない時は、上の fp8_scaled の版を使ってください（Load Diffusion Model で選び直す）。

## モデルを入れるフォルダ

ダウンロードしたファイルは、ComfyUI のフォルダの中の、次の場所に入れます。入れたら ComfyUI を再起動するか、画面で R キーを押して読み直します。

```
ComfyUI/
└─ models/
   ├─ diffusion_models/
   │   └─ minimax_h3_fl2va_pruned_int8_convrot.safetensors
   ├─ text_encoders/
   │   └─ qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors
   ├─ vae/
   │   ├─ minimax_h3_video_vae_int8_convrot.safetensors
   │   └─ minimax_h3_audio_vae_fp32.safetensors
   └─ loras/
       ├─ pi_h3_2step_dwd_adapter_int8_convrot.safetensors
       └─ pi_h3_4step_dwd_adapter_int8_convrot.safetensors
```

loras のアダプターは、使う方だけ入れれば動きます。2 ステップと 4 ステップを比べたい時は、両方入れます。

## 使い方（短く）

1. ワークフローのファイルを ComfyUI の画面にドラッグして開きます。ノードの名前は ComfyUI の元の名前（英語）のまま、メモ（はじめに読む など）は日本語です。
2. 最初に「はじめに読む」のメモを読みます。
3. オレンジの箱（絵・長さの秒・プロンプト）を変えて、「実行」を押します。長さは「Length (seconds → frames)」のグループの Float に秒数を入れます。
4. 2 ステップと 4 ステップの変え方は、ワークフローの中のメモにあります（4 か所をセットで変えます）。

r2v（参照画像から）は、公式の案内には無い使い方です。私たちの試しでは、顔・髪どめ・服が三面図と合いました。2 ステップは、頼んだよりカメラが寄りやすいです。

## ライセンス

- ワークフロー：Apache License 2.0（`LICENSE`）。元にしたワークフローと変えた所は `NOTICE` に書いています。
- モデル：[MiniMax H3 Community License](https://huggingface.co/Lakonik/pi-H3/blob/main/LICENSE.md)。**EU・英国・韓国・米国は使える国に入っていません。** 商用の製品やサービスは画面に「MiniMax H3」の表示が要り、年の売上が 2,000 万ドルを超える場合は許可が要ります。くわしくはリンク先を読んでください。モデルはこのリポジトリに入っていません。
