# Strata 0.2.28 で Qwen4-35B-A3B を gfx900（Vega）で動かす

2026-12-06 の記録。Strata 最新版 v0.2.28（タグ ea6895d）は Qwen4-35B-A3B に
対応するが、AMD 向けの wave64 ビルドは gfx906（MI50/MI60/Radeon VII）止まりで、
gfx900（Vega 56/64）向けのビルドは上流に存在しない。
gfx906 用の互換レイヤーを gfx900 に差し替える方式（Issue #4982 の手法）で
ビルドを通し、公式パックで Qwen4 の生成まで確認した記録。

## ビルドしたもの（2つ）

ROCm は TheRock 7.14 の gfx900 ホイール（既存の venv）を使用。

1. **メインエンジン**: `cmake -S engine -DSTRATA_HIP_GFX906=ON
   -DCMAKE_HIP_ARCHITECTURES=gfx900`
   - Inkling エンジンだけは素の CUDA ツールキットを要求するため除外
     （`-DSTRATA_BUILD_INKLING2=OFF -DSTRATA_BUILD_INKLING=OFF`）
   - `./strata --families` → `qwen4exp` と表示される
2. **strata-q4-lite**（.strata パック用エンジン、独立プロジェクト）:
   `cmake -S engine/src/q4lite -DQ4LITE_HIP=ON -DQ4LITE_HIP_ARCH=gfx900`

## 必要だったパッチ（すべて小さく機械的）

上流は 0.2.28 の新コードを gfx906 でもコンパイルしていないようで、
互換レイヤーの穴が数カ所に残っていた。

1. QSA 系 .cu ファイル 8 本: カーネルヘッダより前に `<cuda_runtime.h>` を
   読むよう順序を入れ替え（HIP clang では `__forceinline__` が未定義になる）
2. カーネルヘッダ 41 本: `__HIPCC__` 時に `<hip/hip_runtime.h>` と
   `<cstdint>` を先行 include
3. `strata_hip.h` に CUDA→HIP の対応付けを追加:
   `cudaDeviceGetP2PAttribute`、`cudaDeviceGetPCIBusId`、
   `cudaDevP2PAttrNativeAtomicSupported`、`cudaErrorInvalidValue` ほか
   エラーコード 4 種
4. `qsa_decode_attn.cu`: wave32 用 DPP/permlanex16 カーネル（gfx10+ 命令）を
   `__gfx900__` では除外し、ベースカーネルを使う
5. `q4_moe.cu`: `__shared__` 配列への汎用ポインタの波括弧初期化が
   gfx900 では「静的初期化子での addrspacecast」として弾かれるため、
   宣言と代入に分離
6. `q4_gdn_wmma.cu`: WMMA（行列コア）前提のため、gfx900 では既存の
   スタブ経路に合流（GDN は FP32 チャンクスキャンで処理される）

## 実行結果

公式パック Compact（11.49GB）＋ PLE 表 Q4（11.52GB）を Vega 56 単体で実行。

- ロード成功: 40 層、エキスパート 4,354 個が VRAM（3.97GiB）、
  5,886 個がピン留め RAM（4.02GiB）
- 生成は **正しい**: 「自己紹介をしてください」に対し、思考トレースが
  破綻なく生成されることをデコードして確認
- エキスパートヒット率 77.8% → 85.5%（2 ラウンド目）、ドライブ読み 0
- 速度: prefill 52.7 秒 / 13 トークン、decode **0.16 tok/s**

## 速度についての所見

- llama.cpp のサーバを止めてカードを空にしても速度は変わらなかった。
  エキスパート配置率（42.5%）も同一で、ボトルネックは VRAM や配置では
  なく、gfx900 での計算経路そのものにあると判断した
- Vega 64 側（device 1）での実行は 15 分 GPU 100% のまま完了せず、
  中断した（未解決）
- 実用速度は llama.cpp 版 Qwen4（14 tok/s）が本命のまま。
  こちらは「最新版 Strata の Qwen4 が Vega で正しく動く」ことの実証として
  記録する。速度の原因特定（プロファイリング）は今後の課題
