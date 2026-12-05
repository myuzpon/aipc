# Strata 0.1.59.1（gfx900）ビルド手順 — Vega 56/64 での再現メモ

上流 PR #7124 で 2×MI25 の動作実績があるツリーを、コンシューマ Vega（8GB）でビルドした手順。
元のフォーク（jonathanmajh/Strata、ブランチ `gfx900-mi25`）は公開が消えているが、
ベンチ実施者 **tyrvidarBUB/Strata** のフォークに実績コミットが残っていた
（GitHub のフォークネットワーク共有）。

## ソース取得

```sh
git clone https://github.com/tyrvidarBUB/Strata.git Strata-mi25
cd Strata-mi25
git fetch origin 94517b9ab9e7984fc9cdc24df8f33114009ad010
git checkout 94517b9ab9e7984fc9cdc24df8f33114009ad010   # engine 0.1.59.1
```

## ROCm（TheRock ホイール）

gfx900 対応の ROCm は AMD の TheRock ナイトリーを使う。検証済みピンは
`rocm[libraries,devel]==7.14.0a20260612`（`--index-url https://rocm.nightlies.amd.com/v2/gfx900/`）。
手元に 0.1.39 用の venv（同じピン）があったので流用した。新規に作る場合は
ツリーの `docs/AMD_GFX900.md` の手順通りでよい。

## ビルド

venv 内の `ninja` を PATH に通し、`rocm-sdk` から devel ルートを取る。

```sh
V=$HOME/Strata-gfx900/.venv            # 流用した venv（rocm 7.14.0a20260612）
HP=$($V/bin/rocm-sdk path --root)      # .../site-packages/_rocm_sdk_devel
CORE=$(find $V -type d -name _rocm_sdk_core | head -n1)
LIBW=$(find $V -type d -name _rocm_sdk_libraries_gfx900 | head -n1)

PATH=$V/bin:$PATH cmake -S . -B build-gfx900 -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DSTRATA_HIP_GFX900=ON -DSTRATA_ENABLE_CUDA=OFF -DSTRATA_BUILD_TESTS=ON \
  "-DCMAKE_PREFIX_PATH=$HP;$LIBW;$CORE" \
  -DCMAKE_HIP_COMPILER=$HP/llvm/bin/clang++ -DCMAKE_HIP_COMPILER_ROCM_ROOT=$HP \
  -DCMAKE_HIP_FLAGS="--rocm-path=$HP --rocm-device-lib-path=$HP/lib/llvm/amdgcn/bitcode"

cmake --build build-gfx900 --target strata -j8        # Ryzen 7 2700X で約 5 分
cmake --build build-gfx900 --target strata-device -j8 # 自己テスト用
```

注：ggml はツリー同梱の `third_party/strata-ggml` が既定で使われる
（ドキュメントにある `-DSTRATA_GGML_DIR=third_party/llama.cpp` はこのコミットでは不要だった）。

## 自己テスト

```sh
S=$V/lib/python3.14/site-packages
LD_LIBRARY_PATH=$S/_rocm_sdk_devel/lib:$S/_rocm_sdk_libraries_gfx900/lib:$S/_rocm_sdk_core/lib \
  ./build-gfx900/strata-device --selftest
# → "strata-device selftest OK"
```

`LD_LIBRARY_PATH` がないと `libamdhip64.so.7` が見つからず起動しない。

## サーバ起動（単体構成）

既存の IQ2_XS 用 config（`strata-*.json` 形式）の `exe` を新しいバイナリに差し替えるだけで、
旧エンジンと同じモデルデータ（packs / models / mtp、合計 68GB）がそのまま使えた。

```json
"exe": "/home/<user>/Strata-mi25/build-gfx900/strata"
```

2 枚挿しを試す場合は engine 引数に `--layer-split auto`（または手動の層番号）を足す。
ただし IQ2_XS では生成が成立しない（[検証記録](strata-dual-gpu.md) 参照）。

## 電力キャップ（参考）

起動時に各カードの `power1_cap` を書く systemd oneshot を使っている。
gfx900（device 0x687f）を列挙し、リビジョンで判別して Vega 64 → 180W / Vega 56 → 150W、
ただし各カードの `power1_cap_max` を上限とする。2 枚とも自動で入ることを確認済み。
