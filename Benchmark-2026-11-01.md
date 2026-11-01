# ベンチマーク（2026-11-01、計測中）

対象の Rust main は `5f5a490e3f4a4b77149b147f684ed2bbae252d77`、Julia-mVMC は `22bc829d3607e4aff860d5b0d1244932fac585fe`、C は mVMC 1.3.0 `d73d06bd529d3b2573f38eb5817c4a5f52971006`。ホストは Linux x86_64、Xeon E5-2699 v3、Rust 1.99.0、Julia 1.13.1。計測の詳細と CPU 結果は完了後に追記する。

## CPU：Lanczos PhysCal

6 サイト Hubbard 鎖の固定パラメータ PhysCal を対象とする。従来の `phys_lanczos`（Lanczos モード 1）と、スピン保存 `InterAll` を追加したモード 1・2 を計測する。各試行は `NVMCSample=20000`、`NDataQtySmp=20`、乱数 seed 1。実装ごとに計算スレッドを 1・4・8 とし、BLAS は 1 スレッドに固定する。ウォームアップ 1 回、計測 3 回。Rust／C は交互に計測し、Julia は同じ入力を別途実行する。各言語のタイマーの範囲は結果とともに示す。

| 計算スレッド | C | Julia | Rust | 状態 |
|---:|---:|---:|---:|---|
| 1 | 計測中 | 待機中 | 計測中 | 3 入力を順次実行 |
| 4 | 待機中 | 待機中 | 待機中 |  |
| 8 | 待機中 | 待機中 | 待機中 |  |

設定スレッド数と、実際に各カーネルが並列実行されたかは区別する。小さな問題では実装の閾値により直列で実行される場合がある。

## RTX 3060：GPU 常駐 Opt

こちらは Lanczos PhysCal ではなく、半充填 Hubbard 鎖 `L=128` の変分最適化を計測している。320 walker、20 SR ステップ、FP64、seed 79、walker ごとにウォームアップ 128 提案・サンプリング間隔 128 提案、8 QP 面。GPU 1（RTX 3060 12 GiB）を用い、ホスト／BLAS は 1 スレッド。各公開 API のパース、準備、初期化、全ステップ、最終データ転送を含むウォーム実行 5 回の中央値。プロセス起動と Julia の初回 JIT は含まない。Rust の状態破棄は含み、Julia の明示的 GC と診断用配置転送は計時外。

| 実装 | ウォーム中央値 | 初回実行 | 実行可否 |
|---|---:|---:|---|
| Rust GPU 常駐 Opt | 4.8731 秒 | 15.3669 秒 | RTX 3060 で成功 |
| Julia GPU Opt | 5.1455 秒 | 54.3784 秒 | RTX 3060 で成功 |
| C 1.3.0 | — | — | この C 実行ファイルは CPU 版であり、同じ GPU Opt 経路はない |

Rust／Julia の 20 個のエネルギーと最終 772 パラメータを `atol=rtol=1e-10` で比較し通過。最大絶対差は各 `2.76e-10` と `1.48e-11`。同一実装内の繰り返し差は 0。これは上記 GPU Opt 入力についての結果であり、今回の `InterAll` Lanczos PhysCal が GPU 対応したことを意味しない。GPU Opt の対象は[対応表](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/design/gpu-resident-opt.md)を参照。

### GPU 計測の再現

以下はこのホストと同じ GPU ordinal・CUDA ライブラリ配置を使う。GPU ロックを保持し、必要な Julia パッケージを事前に用意する。比較ハーネス内に `CUDA_VISIBLE_DEVICES=1` と CUDA ライブラリの絶対パスがあるため、別ホストでは調整し記録する。

```bash
julia +1.13.1 --startup-file=no --project=extern/Julia-mVMC/test/gpu -e 'using Pkg; Pkg.instantiate()'
cargo build --release --locked --manifest-path gpu/mvmc-gpu-cuda/Cargo.toml --example resident_opt_worker
mkdir -p /tmp/mvmc-gpu-bench/input
cp -a benchmark/hubbard_chain/inputs/hubbard_chain_L128/. /tmp/mvmc-gpu-bench/input/
cp benchmark/host_gpu_comparison/results/L128-opt-20261012/{modpara.def,namelist.def} /tmp/mvmc-gpu-bench/input/
uv run --no-project python benchmark/host_gpu_comparison/results/L128-opt-faster-20261013/mvmc-opt-gpu-comparison.py \
  "$PWD/gpu/mvmc-gpu-cuda/target/release/examples/resident_opt_worker" \
  "$PWD/extern/Julia-mVMC" /tmp/mvmc-gpu-bench/input/namelist.def /tmp/mvmc-gpu-bench/results
uv run --no-project python benchmark/host_gpu_comparison/results/L128-opt-faster-20261013/verify_receipts.py /tmp/mvmc-gpu-bench/results
```

過去の同条件記録：[L128 GPU Opt 比較](https://github.com/AtelierArith/mvmc-rs/blob/main/benchmark/host_gpu_comparison/results/L128-opt-faster-20261013/README.md)。
