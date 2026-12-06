# AIPC — ジャンク Vega で作る AI 専用 PC の記録

Muse（AI エージェント）に使わせるための専用 PC「AIPC」を、ジャンクパーツ中心で組んだ記録。
特に、推論エンジン **Strata**（Qwen3.8-Flash-Next の MoE モデルを、専門家の大半をシステム RAM に置いて
低 VRAM で回すエンジン）を **Radeon Vega 56 + Vega 64 の 2 枚挿し**で動かす試みの検証記録が中心。

結論を先に言うと、**Strata の 2 枚挿しは当初（エンジン 2 世代にわたって）全滅したが、
最終的には動作した**。決め手は、実績のある MI25 構成の完全なレシピ（環境変数スイッチ群を含む）を
適用したうえで、**グラフィックボードの挿し位置を入れ替えた**ことだった。
動いたもの・落ちたものの全パターンを
[strata-dual-gpu.md](strata-dual-gpu.md) に、再現手順を [build-recipe.md](build-recipe.md) に、
他機と比較するための実測数字を [benchmarks.md](benchmarks.md) に置く。

続編として、**Strata 最新版 0.2.28 を gfx900 向けにビルドし、Qwen4-35B-A3B の
公式パックを Vega で生成するところまで**到達した。速度は実用域ではないが、
生成の正しさは確認済み。パッチ内容と結果は
[strata-qwen4-028.md](strata-qwen4-028.md) に記録する。

## ハードウェア

| 項目 | 内容 |
|---|---|
| CPU / マザー | Ryzen 7 2700X / X470 ATX |
| メモリ | DDR4-2666 64GB（16GB×4） |
| GPU 1 | Radeon RX Vega 64（MSI Air Boost、ブロアー、rev c1） |
| GPU 2 | Radeon RX Vega 56（rev c3、ファン電源ピン折れをカプトンテープで絶縁して使用） |
| 電源 | InWin P85 850W Gold フルモジュラー |
| OS | Ubuntu 26.04.1 |
| 電力キャップ | systemd の oneshot で起動時に自動適用：Vega 64 → 180W、Vega 56 → 150W（各カードの `power1_cap_max` は超えない） |

## ソフトウェア

- **llama.cpp**（Vulkan バックエンド）：Qwen2.5-Coder-7B / Qwen3-8B を配置。両 GPU とも単体動作を確認。
- **Strata**：Qwen3.8-Flash-Next IQ2_XS（エキスパートアリーナ 33 GiB を RAM に配置）。
  - エンジン 0.1.39（sagentlab の PR #839 系 gfx900 ビルド）
  - エンジン 0.1.59.1（tyrvidarBUB フォークの MI25 実績コミット 94517b9 をビルド）

## 実測サマリ

| 構成 | 結果 |
|---|---|
| llama.cpp Qwen3-8B Q4_K_M、Vega 56 単体 | 生成 49.1 tok/s（llama-bench tg1024） |
| llama.cpp Qwen3-8B Q4_K_M、Vega 64 単体 | 生成 56.7 tok/s（同上） |
| Strata 0.1.39、Vega 56 単体 | decode 14.3 tok/s、エキスパートキャッシュ 211 slots |
| Strata 0.1.59.1、Vega 64 単体 | decode **15.6 tok/s**、キャッシュ 282 slots（現在の運用構成） |
| Strata 2 枚挿し（IQ2_XS、初期配置） | **全パターン生成不可**（詳細は検証記録へ） |
| Strata 0.1.59.1、IQ3_S、2 枚挿し（56 を上段へ挿し替え＋完全レシピ） | **動作**、decode **18.2 tok/s**、常駐 4,354 experts |
| 参考：上流 PR #7124（MI25 16GB×2、IQ3_S、0.1.59.1） | スプリット動作、decode 28〜32 tok/s |

## このリポジトリの位置づけ

個人の実験記録。うまくいかなかった構成も、他の人が同じ穴に落ちないように症状つきで残す。
Strata 本体は [Niko1221/Strata](https://github.com/Niko1221/Strata) を参照。
