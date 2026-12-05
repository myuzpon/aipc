# Strata 2 枚挿し検証記録（Vega 64 + Vega 56、gfx900）

環境：Ryzen 7 2700X / 64GB RAM / Vega 64（rev c1、上段）+ Vega 56（rev c3、下段）/ Ubuntu 26.04.1。
モデルは全て **Qwen3.8-Flash-Next IQ2_XS**（`--expert-cache auto`、`--max-context 8192` が基本形）。
電力キャップは Vega 64 = 180W、Vega 56 = 150W。

## 試したパターンと結果

| # | エンジン | 方式 | 主な設定 | ロード | 生成 |
|---|---|---|---|---|---|
| 1 | 0.1.39 | レイヤースプリット auto（K=39） | config `gpu:[0,1]`, `layer_split:auto`、reserve 3072MiB | ○ 常駐 1,617 experts（GPU0: 1,208 / GPU1: 409 slots） | ✕ 初回リクエストで GPU1 の `native_mmvq_wave_kernel` がメモリフォールト（layer 40、illegal memory access） |
| 2 | 0.1.39 | ヘルパーキャッシュ | `--expert-cache-device1 auto`（スプリットなし） | ○ GPU1 に 5,575 experts / 7.47 GiB | ✕ 落ちないが計算が静かに壊れる（2〜3 トークンでゴミを出して停止、応答 content が null のことも） |
| 3 | 0.1.59.1 | レイヤースプリット auto（K=31） | engine 引数 `--layer-split auto`、`--kv int8`、spec 4、環境変数 `STRATA_HIP_PROMPT_F16=1` / `STRATA_SPLIT_OVERLAP=1` | ○ 常駐 3,458 experts（1,880 / 1,578 slots） | ✕ GPU1 の `native_mmvq_wave_kernel<IQ4XSTraits,1,1>` が HSA aperture violation（layer 41、verify 経路） |
| 4 | 0.1.59.1 | 同上、spec 2 | spec を最小の 2 に（0 は IQ パックが拒否：`--spec T (T >= 2)` が必須） | ○ | ✕ フォールトは消えたが **non-finite logits（#879）** で全リクエスト終了 |
| 5 | 0.1.59.1 | MI25 実績レシピ寄せ | `--layer-split 27`（手動）、`--vram-reserve-mib 768`、`--ple-io ram`、spec 4、環境変数スイッチは全て off | ○ | ✕ 同じく non-finite logits |

## 読み取れること

- **ロードは全パターン成功**する。落ちる／壊れるのは常に生成フェーズで、常に 2 枚目（GPU1）側。
- 症状は 2 系統：(a) IQ4_XS 系 mmvq カーネルのメモリアクセス違反、(b) NaN/Inf ロジット。
  設定（分割位置、予備メモリ、PLE の運び方、FP16 プロンプト経路、スプリット重ね合わせ、spec 幅）を
  振っても結末は変わらなかった。
- 動作実績のある構成（上流 PR #7124）は **MI25 16GB ×2 + IQ3_S** で、量子化方式が違う。
  IQ2_XS の dense テンソルは IQ4_XS ブロックを使うため、**IQ2_XS のスプリット経路自体に
  問題がある**可能性が高い（未証明。切り分けには IQ3_S パックでの再検証が必要）。
- カード容量（8GB vs 16GB）が原因かどうかは未切り分け。ただし #1 では GPU1 の空きが
  5.53 GiB ある状態でフォールトしており、単純な VRAM 不足では説明しにくい。

## 単体では動く

| エンジン | カード | decode | キャッシュ |
|---|---|---|---|
| 0.1.39 | Vega 56 | 14.3 tok/s | 211 slots / 0.29 GiB |
| 0.1.39 | Vega 64 | 12.7 tok/s（初回リクエスト計測） | 211 slots |
| 0.1.59.1 | Vega 64 | **15.6 tok/s** | 282 slots / 0.39 GiB |

計測は同一プロンプト（日本語 61 トークン、生成 200 トークン、temperature 0）、サーバログの decode 表示。
単体の生成品質は両エンジンとも正常（日本語の説明文として破綻なし）。

## 残る検証案

1. **IQ3_S パック**を入手して、PR #7124 の構成をそのまま 8GB カードで再現する（本命）。
2. スプリットのカード順を入れ替える（56 をメイン、64 を 2 枚目）。GPU1 側の問題なら症状は移動するはず、という切り分け用。
3. 上流に Issue を立てる（この記録の要約＋ログ抜粋）。
