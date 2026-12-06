# AIPC 実測ベンチマークまとめ

他の PC と比較するための、AIPC の実測数字。すべてこのマシンでの実測値
（llama-bench は標準テスト、Strata はサーバログの decode 表示、短いプロンプト＋推測デコード有効）。

## マシン構成

| 項目 | 内容 |
|---|---|
| CPU | Ryzen 7 2700X |
| メモリ | DDR4-2666 64GB |
| GPU | Radeon RX Vega 56（rev c3）＋ Radeon RX Vega 64（rev c1）、各 8GB HBM2 |
| 電力キャップ | 150W ＋ 150W（下段スロットでは `power1_cap_max` が 150W になるため、64 も現在 150W） |
| OS / ストレージ | Ubuntu 26.04.1 / NVMe 256GB ＋ SATA SSD 1TB（モデルデータ置き場） |

## llama.cpp（Vulkan バックエンド、llama-bench）

| モデル | カード | 生成 (tg) | プロンプト処理 (pp) |
|---|---|---:|---:|
| Qwen3-8B Q4_K_M | Vega 56 単体 | 49.1 tok/s | — |
| Qwen3-8B Q4_K_M | Vega 64 単体 | **56.7 tok/s** | 572.9 tok/s |
| Qwen2.5-Coder-7B-Instruct Q4_K_M | Vega 56 単体 | 54.8 tok/s | — |

## Strata 0.1.59.1（Qwen3.8-Flash-Next、エキスパートは RAM 配置）

| 構成 | decode |
|---|---:|
| IQ2_XS、Vega 64 単体 | 15.6 tok/s |
| IQ3_S、Vega 64 単体 | 14.1 tok/s |
| **IQ3_S、2 枚挿し（layer split 27：56 が層 0–26、64 が層 27–47）** | **18.2 tok/s**（常駐 4,354 experts、キャッシュヒット率 78.8%） |

## 参考値（他機の公表値）

| 構成 | 生成 |
|---|---:|
| GTX 1060 6GB、llama.cpp（7B 級 Q4） | 約 28 tok/s |
| RTX 3060、llama.cpp（7B 級 Q4） | 約 76 tok/s |
| MI25 ×2、Strata IQ3_S スプリット（上流 PR #7124） | 28〜32 tok/s |

つまり 7〜8B 級の素の生成速度では、AIPC の Vega 1 枚で GTX 1060 の約 2 倍、
RTX 3060 には届かない、という立ち位置。Strata の大型 MoE（IQ3_S）を
2 枚挿しで 18 tok/s 台で回せるのが、このマシンの個性。
