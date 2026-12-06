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
4. **公式 main の gfx906 互換バックエンドを gfx900 にリターゲット**する（下の追記）。単体の本命ルート候補。

## 追記（2026-12-05）：公式 main + gfx906 互換バックエンドという道（Issue #4982）

上流の現行ツリーには gfx906（MI50 / MI60 / Radeon VII）向けの互換バックエンド
（`-DSTRATA_HIP_GFX906=ON`）が実験的サポートとして入っている。gfx900 専用の公式サポートは
今も無いが、**このバックエンドを流用し、ターゲットを gfx900 に上書きする**構成で
Vega 64 単体の動作実績が報告されている（上流 Issue #4982、2026-11 の計測）。

- 環境：Vega 64（gfx900、8GB）単体、Ryzen 5 1600、32GB RAM、Debian 13（HIP 5.7.1）、engine 0.1.55
- ビルド：`-DSTRATA_HIP_GFX906=ON -DCMAKE_HIP_ARCHITECTURES=gfx900` に小規模な変更 4 件
  - f16 inline asm が gfx900 でアセンブルできない問題 → 上流 #4983 で修正済み
  - `alignas(16) int4` と stream priority API → 公開 PR でカバーされているものを使用
  - hipBLAS < 1.0 向けの型マッピング → Debian の古い HIP 用。ROCm 6.4 以降の環境では不要と報告あり
- 結果：IQ1_M で decode 14〜17 tok/s、約 2 時間の負荷テスト（463 ターン＋サイドリクエスト 115 件）でエラー 0

注意点：これは**単体カード＋IQ1_M** の実績で、2 枚挿しや IQ2_XS については何も言っていない。
速度もフォーク版ビルドと同等。価値は「凍結したフォークではなく、保守が続く公式 main の
現行版で Vega 64 が回る」点にある。うちの環境（TheRock ROCm 7.14）では hipBLAS パッチは
不要な見込みで、現行コミットでは残りのパッチも一部取り込み済みの可能性がある。

## 解決（2026-12-06）：IQ3_S＋完全レシピ＋カード挿し替えで動作

翌日の続行検証。まず IQ3_S パック（GGUF 83.6 GB）を用意し、MI25 実績の**完全なレシピ**で試した。
完全レシピとは、ツリー同梱の compose / ベンチ記録から復元したもので、従来の試行との差分は
`--mmap-experts`、`--resident-budget-gib 16` と環境変数スイッチ 6 個
（`STRATA_ARENA_MMAP`、`STRATA_STAGE_TRIM`、`STRATA_GFX906_ATTN_QUERY_SWIZZLE`、
`STRATA_GFX906_ATTN_REDUCE12`、`STRATA_SPLIT_OVERLAP`、`STRATA_PREFILL_CPU_SHARE=auto`、
加えて `STRATA_HIP_PROMPT_F16`）。

| # | 構成 | 結果 |
|---|---|---|
| 6 | 0.1.59.1、IQ3_S、完全レシピ、split 27、spec 4（初期配置：64 上段 / 56 下段） | ✕ 最初のトークンで non-finite logits、リトライで GPU1 の mmvq（Q4K）が ILLEGAL_INSTRUCTION（layer 40） |
| 7 | 同上、spec 2 | ✕ non-finite logits の後、GPU1 の dequant カーネルがメモリフォールト |
| 8 | デバイス順を論理的に入替（`ROCR_VISIBLE_DEVICES=1,0`、物理配置は同じ） | ✕ フォールトが論理 device 0（＝物理は下段の 56）に移動し layer 4 で即死 → **フォールトは役割ではなく「下段の 56」を追う**ことが判明 |
| 9 | 56 単体（下段のまま）、完全レシピ、IQ3_S | ✕ 単体でも layer 24 で illegal memory access → スプリット固有の問題ではない |
| 10 | 64 単体、完全レシピ、IQ3_S | ○ 正常生成、decode 14.1 tok/s（2 回目） |
| 11 | **カードを物理的に挿し替え（56 上段 / 64 下段）**、完全レシピ、split 27、spec 2 | **○ 正常生成。decode 18.2 tok/s（2 回目）、常駐 4,354 experts、キャッシュヒット率 78.8%** |

読み直し：

- フォールトは一貫して「**下段スロットにある Vega 56**」で起きていた。#8〜#10 で
  カード／役割／スプリットの切り分けができ、#11 で 56 が上段に来た途端に通った。
- ただし下段の 64 は現在正常に動いているので、「下段スロット単独の故障」とも言い切れない。
  「56 と下段スロットの組み合わせ」で起きる問題、というのが正確なところ。機構は未解明。
- 傍証：下段スロットでは、どちらのカードも `power1_cap_max` が 150W と報告される
  （64 は上段では 220W）。スロット側の給電報告が絡んでいる可能性がある。
- 「IQ2_XS のスプリット経路が壊れている」という当初の見立ては撤回する。
  少なくとも本環境では、量子化方式よりも構成（レシピと物理配置）が支配的だった。

現在の運用構成は #11（IQ3_S、split 27、spec 2、完全レシピ）。単体最速だった
IQ2_XS 単体 15.6 tok/s を上回る 18.2 tok/s が 2 枚挿しで得られている。
