# CPU・GPU 共通入力：Hubbard L=128 最適化・PhysCal

更新日：2026-11-03。各実装・条件で確認できる最新のフルサイズ測定値のみを掲載する。全項目を同じ最新コミットで再測定した表ではない。

## 実行方法

Linux、Rust/Cargo、`uv`、Juliaup（Julia 1.13.1）、BLAS/LAPACK が必要。CPU は Docker、GPU は NVIDIA ドライバーと CUDA 12 系ライブラリも必要。準備・ビルド・計測・結果表の作成はスクリプトが行う。

```bash
git clone https://github.com/AtelierArith/mvmc-rs.git
cd mvmc-rs
git checkout --detach ab10344c499872923ccbb96695d3a99c64d61e7a

# CPU：C・Julia・Rust、1/4/8/16 物理コア
bash scripts/benchmark_cpu.sh

# GPU：Julia・Rust、NVIDIA GPU 1 台（CPU 計測の終了後に実行）
bash scripts/benchmark_gpu.sh
```

CPU コア数や GPU を指定する場合：

```bash
bash scripts/benchmark_cpu.sh --threads 8 16
bash scripts/benchmark_gpu.sh --device 1
```

結果は `target/bench/cpu-<UTC>-<pid>/` または `gpu-<UTC>-<pid>/` に保存される。`report.md` が結果表、`timings.json` が全反復、`metadata.json` がソース・入力・実行環境の記録。前提条件と全オプションは [実行手順](https://github.com/AtelierArith/mvmc-rs/blob/ab10344c499872923ccbb96695d3a99c64d61e7a/scripts/benchmark/README.md) を参照。

## 共通条件

半充填 Hubbard 鎖 L=128、実数、U=4、t=1、seed 79、8 QP 面、320 サンプル／walker。最適化は **20 SR ステップ**、PhysCal は **固定パラメータ・1 窓・Lanczos なし**。入力は [opt](https://github.com/AtelierArith/mvmc-rs/tree/ab10344c499872923ccbb96695d3a99c64d61e7a/benchmark/cpu_scaling_l128/inputs/opt)／[phys](https://github.com/AtelierArith/mvmc-rs/tree/ab10344c499872923ccbb96695d3a99c64d61e7a/benchmark/cpu_scaling_l128/inputs/phys)。PhysCal の固定パラメータ SHA-256 は `9130219b4af78438bee2f30171833e7a8f86a01ff11e23276af439652230fd90`。

ウォームアップ 1 回＋本計測 3 回、結果は秒単位の中央値（GPU 最適化の既存結果のみ本計測 5 回）。BLAS は 1 スレッド。`--smoke` は短縮入力の動作確認用で、以下の性能表には含めない。

## 最新結果：最適化

| 実行環境 | C | Julia | Rust |
|---|---:|---:|---:|
| CPU 1 コア | 93.232 | 75.519 | 79.786 |
| CPU 4 コア | 29.637 | 62.933 | 29.226 |
| CPU 8 コア | 19.565 | 59.006 | 17.660 |
| CPU 16 コア | 21.817 | 62.500 | 16.417 |
| RTX 3060 | GPU 版なし | 5.1455 | 4.8553 |

## 最新結果：PhysCal

| 実行環境 | C | Julia | Rust |
|---|---:|---:|---:|
| CPU 1 コア | 5.833 | 4.278 | 4.446 |
| CPU 4 コア | 1.909 | 4.711 | 2.930 |
| CPU 8 コア | 1.261 | 3.714 | 1.026 |
| CPU 16 コア | 1.291 | 3.835 | 0.961 |
| RTX 3060（公開 API） | GPU 版なし | 0.735 | 2.563 |

## 計測範囲・出典

CPU の C・Rust は起動・終了を含むプロセス時間（C は `mpirun` を含む、Docker 起動は除外）、Julia は起動・初回 JIT を除く公開 API。Rust CPU は明示的な PF/SR `c-order` 経路。GPU は起動・初回コンパイルを除く公開 API、PhysCal はファイル保存も計時外。

CPU は SFMT の単一連鎖、GPU 最適化は 320 walker。GPU PhysCal は Rust が単一 SFMT 連鎖・41,088 提案、Julia が 320 XORWOW walker・81,920 提案。共通入力でもサンプリング量・乱数経路が異なるため、CPU/GPU の時間比は同一計算量の加速率を示さない。

測定機：Linux x86_64、Xeon E5-2699 v3、RTX 3060 12 GiB、Rust 1.99.0、Julia 1.13.1。測定ソースと全反復の出典：

- **CPU C/Rust・8/16 コア（11/03）**：[最新の交互測定 #629](https://github.com/AtelierArith/mvmc-rs/blob/ab10344c499872923ccbb96695d3a99c64d61e7a/benchmark/cpu_scaling_l128/results/20261103-issue629/report.md)。Rust `f2645823`、C `d73d06bd`。
- **CPU C/Rust・1/4 コア（11/03）**：[最新の該当条件 #586](https://github.com/AtelierArith/mvmc-rs/blob/ab10344c499872923ccbb96695d3a99c64d61e7a/benchmark/cpu_scaling_l128/README.md)。Rust `4ce6a23c`。C は先行測定の対照値で、最終 Rust との再ペア測定ではない。
- **Julia CPU・GPU 最適化（11/01）、Julia CPU PhysCal（11/02）**：[直近の記録](https://github.com/AtelierArith/mvmc-rs/wiki/Benchmark-2026-11-01/774808c)。Julia 参照 `22bc829d`。以降のフルサイズ再測定は未収録。
- **Rust GPU 最適化（11/02）**：[tenferro v0.8 測定](https://github.com/AtelierArith/mvmc-rs/blob/ab10344c499872923ccbb96695d3a99c64d61e7a/benchmark/tenferro_gpu_v08/README.md)。Rust `e4240834`。Julia 列とは別の測定セッション。
- **GPU PhysCal（11/03）**：[公開 API 測定 #587](https://github.com/AtelierArith/mvmc-rs/blob/ab10344c499872923ccbb96695d3a99c64d61e7a/benchmark/gpu_physcal_l128/README.md)。Rust `e760ad79`、Julia 参照 `22bc829d`。
