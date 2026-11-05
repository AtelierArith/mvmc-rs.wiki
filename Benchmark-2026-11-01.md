# CPU・GPU 共通入力：Hubbard L=128 最適化・PhysCal（履歴）

**履歴ページ。C 1.3.0 時代の測定。最新は [Benchmark-2026-11-05](Benchmark-2026-11-05)。**

更新日：2026-11-04。各実装・条件の最新測定値のみを掲載する。全項目を同じコミット・セッションで再測定した表ではない。

## 実行方法

[CPU 参照更新 #639](https://github.com/AtelierArith/mvmc-rs/pull/639)・[GPU 改善 #637](https://github.com/AtelierArith/mvmc-rs/pull/637) はマージ済み。main `cffc3dc5` は両方を含み、ベンチマークスクリプトは GPU 測定時のソース `a08418e2` と同一。CPU 測定時のソース `629629f8` との差分は GPU 経路の更新と Julia 版の記録追加のみ。

Linux、Rust/Cargo、`uv`、Juliaup（`juliaup add 1.13`）、BLAS/LAPACK が必要。CPU は Docker、GPU は NVIDIA ドライバーと CUDA 12 系ライブラリも必要。スクリプトが準備・ビルド・計測・結果表の作成を行う。

```bash
git clone https://github.com/AtelierArith/mvmc-rs.git
cd mvmc-rs

git checkout --detach cffc3dc53ccdc17c432ce8825ccb2c3ae26efbbe

# CPU：C・Julia・Rust、1/4/8/16 物理コア
bash scripts/benchmark_cpu.sh

# GPU：Julia・Rust、NVIDIA GPU 1 台（常駐 PhysCal）
bash scripts/benchmark_gpu.sh
```

CPU コア数は `--threads 8 16`、GPU は `--device 1` で指定できる。CPU/GPU の計測を相互に待たせる必要はない。結果は `target/bench/cpu-<UTC>-<pid>/` または `gpu-<UTC>-<pid>/` に保存され、`report.md` が結果表、`timings.json` が全反復、`metadata.json` がソース・入力・環境の記録。全オプションは [実行手順](https://github.com/AtelierArith/mvmc-rs/blob/cffc3dc53ccdc17c432ce8825ccb2c3ae26efbbe/scripts/benchmark/README.md) を参照。

main の Julia 参照は `73140156`。下表の GPU PhysCal は Julia `61103114` で測定した。両者の差分は CPU 並列化（#93）の変更で、main での GPU 再測定はしていない。

## 共通条件

半充填 Hubbard 鎖 L=128、実数、U=4、t=1、seed 79、8 QP 面、320 サンプル／walker。最適化は **20 SR ステップ**、PhysCal は **固定パラメータ・1 窓・Lanczos なし**。入力は [opt](https://github.com/AtelierArith/mvmc-rs/tree/ab10344c499872923ccbb96695d3a99c64d61e7a/benchmark/cpu_scaling_l128/inputs/opt)／[phys](https://github.com/AtelierArith/mvmc-rs/tree/ab10344c499872923ccbb96695d3a99c64d61e7a/benchmark/cpu_scaling_l128/inputs/phys)。固定パラメータ SHA-256 は `9130219b4af78438bee2f30171833e7a8f86a01ff11e23276af439652230fd90`。

ウォームアップ 1 回＋本計測 3 回、秒単位の中央値（GPU 最適化の既存結果のみ本計測 5 回）。BLAS は 1 スレッド。Julia は `+1.13` で起動し、解決された版を記録する。`--smoke` は動作確認用で、性能表には含めない。

## 最新結果：最適化

| 実行環境 | C | Julia | Rust |
|---|---:|---:|---:|
| CPU 1 コア | 93.232 | 77.078 | 79.786 |
| CPU 4 コア | 29.637 | 39.793 | 29.226 |
| CPU 8 コア | 19.565 | 33.702 | 17.660 |
| CPU 16 コア | 21.817 | 28.504 | 16.417 |
| RTX 3060 | GPU 版なし | 5.1455 | 4.8553 |

## 最新結果：PhysCal

| 実行環境 | C | Julia | Rust |
|---|---:|---:|---:|
| CPU 1 コア | 5.833 | 4.384 | 4.446 |
| CPU 4 コア | 1.909 | 2.618 | 2.930 |
| CPU 8 コア | 1.261 | 2.262 | 1.026 |
| CPU 16 コア | 1.291 | 1.900 | 0.961 |
| RTX 3060（公開 API） | GPU 版なし | 0.717 | 0.554 |

## 計測範囲・出典

CPU の C・Rust は起動・終了を含むプロセス時間（C は `mpirun` を含む、Docker 起動は除外）、Julia は起動・初回 JIT を除く公開 API。Rust CPU は明示的な PF/SR `c-order` 経路。GPU は起動・初回コンパイルを除く公開 API、PhysCal のファイル保存は計時外。

CPU は SFMT の単一連鎖、GPU は XORWOW の 320 walker。PhysCal の提案数は CPU 41,088、GPU 81,920。入力が共通でも乱数経路・計算量が異なるため、CPU/GPU の時間比は同一計算量の加速率ではない。Rust GPU PhysCal は PR #637（マージ済み）の明示的な resident API。

測定機：Linux x86_64、Xeon E5-2699 v3、RTX 3060 12 GiB、Rust 1.99.0。Julia CPU・GPU PhysCal は `+1.13`（実版 1.13.3）、既存 GPU 最適化は 1.13.1。

- **Julia CPU（11/03）**：[CPU 並列化 #93 の測定・全反復](https://github.com/tmisawa/Julia-mVMC/blob/73140156ce813efb8b528516b4a9b5640247f23b/benchmark/cpu_l128/results/20261103/report.md)。変更前後を同じ Julia 1.13.3 で再測定し、出力・乱数列も検証。PR はマージ済み。
- **GPU PhysCal（11/03）**：[resident GPU #636/#637 の測定・全反復](https://github.com/AtelierArith/mvmc-rs/blob/a08418e2d59c204e03539a773c2525947baae755/benchmark/gpu_physcal_resident/README.md)。Rust 実装 `03b33998`、Julia `61103114`。
- **CPU C/Rust・8/16 コア（11/03）**：[交互測定 #629](https://github.com/AtelierArith/mvmc-rs/blob/ab10344c499872923ccbb96695d3a99c64d61e7a/benchmark/cpu_scaling_l128/results/20261103-issue629/report.md)。Rust `f2645823`、C `d73d06bd`。
- **CPU C/Rust・1/4 コア（11/03）**：[該当条件 #586](https://github.com/AtelierArith/mvmc-rs/blob/ab10344c499872923ccbb96695d3a99c64d61e7a/benchmark/cpu_scaling_l128/README.md)。Rust `4ce6a23c`。C は先行測定の対照値。
- **GPU 最適化**：Julia（11/01）は [既存記録](https://github.com/AtelierArith/mvmc-rs/wiki/Benchmark-2026-11-01/774808c)、参照 `22bc829d`。Rust（11/02）は [tenferro v0.8 測定](https://github.com/AtelierArith/mvmc-rs/blob/ab10344c499872923ccbb96695d3a99c64d61e7a/benchmark/tenferro_gpu_v08/README.md)、ソース `e4240834`。別セッションの測定。
