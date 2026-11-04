# mvmc-rs の現状

更新：2026-11-04。対象：main `cffc3dc5`（PR #637・#639 のマージ後）。CPU の数値・乱数仕様は C mVMC 1.3.0 を正とし、Julia は補助参照とする。GPU 常駐 Opt は Julia GPU の数値・乱数契約を参照する。以下は対応する入力・実行経路の範囲を示す。

## できていること

| 分野 | 現状 |
|---|---|
| 入力・実行 | Expert mode を CLI で実行できる。Standard mode では StdFace から Expert 入力を生成・実行できる。 |
| CPU 最適化 | 実数・複素数・FSZ、直接 SR・SR-CG の計算経路がある。Gutzwiller、Jastrow、DH、RBM、並進・スピン射影にも対応経路がある。 |
| PhysCal | 固定パラメータでエネルギー、1 体・2 体 Green 関数を計算できる。 |
| Lanczos | 通常軌道でモード 1・2 に対応し、モード 2 の Green 出力とスピン保存 `InterAll` を扱える。 |
| 並列実行 | CPU 内部並列、MPI、`NSplitSize` によるグループ実行がある。性能は計算経路・スレッド数に依存する。 |
| tenferro | CPU と独立 CUDA workspace を v0.8 Engine API に移行済み。CPU/CUDA 共有の Pfaffian・逆行列拡張 API、実行資源とスレッド予算の検証を整備した。 |
| GPU Opt | 実数・通常軌道などの限定モデルで、walker・乱数・サンプリング・観測量・直接 SR を GPU に保持する専用 API がある。 |
| GPU PhysCal | 専用の常駐 API（`physcal::run_gpu_phys_cal_from_namelist`、`mvmc-cuda resident-physcal`）で、XORWOW 320 walker の乱数・配置・逆行列・平均値の蓄積を GPU に保持する。サンプリング・測定区間の明示的転送は 0 回。通常 CLI と既存 API は単一 SFMT 連鎖のまま残す。PTX 再利用でプロセスごとのコンパイルを削減した。 |

詳細は[日本語マニュアル](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/manual/ja/README.md)と[入力の対応表](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/manual/ja/07-input-files.md)を参照。

## できていないこと・制限

- **Lanczos の入力範囲**：FSZ／general 軌道とスピンを変える `Trans` は拒否する。通常 Lanczos の C 側の扱いも踏まえた制約を[調査記録 #576](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/reference/c-to-julia/verification/issue-576-lanczos-interall.md)に記載している。
- **CPU 入力・SR の制約**：BackFlow、SpinJastrow、グループ最適化と SR-CG の組み合わせ、および `NSRCG >= 2` と `NStore = 0` の組み合わせなどを拒否する。C の未定義ストレージ挙動を含む理由は[調査記録 #577](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/reference/c-to-julia/verification/issue-577-cpu-restrictions.md)を参照。
- **明示的 tenferro 測定 Pfaffian**：共有拡張 API の整備後も、`MVMC_RS_MEASURE_PF_BACKEND=tenferro` の本番経路への接続は未完了。現在は起動時に拒否する。既定の `calc-m-all` と明示的 `c-order` は使用できる。[#613](https://github.com/AtelierArith/mvmc-rs/issues/613)
- **GPU Opt のモデル範囲**：複素数／general／FSZ、RBM、DH、CG、MPI 等の追加対応は未完了。[#572](https://github.com/AtelierArith/mvmc-rs/issues/572)
- **GPU 常駐 PhysCal の範囲**：実数・通常軌道、Gutzwiller/Jastrow、スピン保存ペア、ホッピングのみのサンプリング、Lanczos なしに限る。`resident-physcal` はアンサンブル平均を出力し、通常 CLI の C 形式ファイルは出力しない。範囲の拡張は [#572](https://github.com/AtelierArith/mvmc-rs/issues/572) で扱う。
- **GPU 特異 QP セクター**：cofactor 等による回復処理は未実装で、失敗として扱う。[#573](https://github.com/AtelierArith/mvmc-rs/issues/573)
- **C 順序 GPU ステージ経路**：既存の SFMT／C 順序互換経路の O store・SR の GPU 保持、walker ごとの OS スレッドに代わる有界ワーカー、C 順序 CPU との E2E 受入検証が残る。A100 の主張には A100 での測定が必要。[#640](https://github.com/AtelierArith/mvmc-rs/issues/640)。XORWOW の常駐 Opt・PhysCal は乱数契約が異なるため、これを完了したとは扱わない。
- **大規模な旧 multi-chain Opt**：walker ごとに OS スレッドを起動するため、320 walker で OpenBLAS が abort しうる。現在の main での再現確認とホスト側の並列数の制限が残る。GPU 常駐 Opt・PhysCal とは別経路。[#642](https://github.com/AtelierArith/mvmc-rs/issues/642)

## 今回完了した作業

- GPU 常駐 PhysCal：[PR #637](https://github.com/AtelierArith/mvmc-rs/pull/637)、[Issue #636](https://github.com/AtelierArith/mvmc-rs/issues/636)。GPU 最適化の初期化・サンプリングを共有し、エネルギーと全 Green 関数を GPU 上で計算する。Julia 独立フィクスチャで初期化・配置・採否を厳密に確認し、全 1,025 個の平均値が既存の絶対・相対誤差境界を満たした（最大差 5.681e-11）。
- Julia 参照の更新：[PR #639](https://github.com/AtelierArith/mvmc-rs/pull/639)、[Issue #638](https://github.com/AtelierArith/mvmc-rs/issues/638)。Julia の CPU 並列化（[tmisawa/Julia-mVMC#93](https://github.com/tmisawa/Julia-mVMC/pull/93)）を含む upstream main `73140156` に固定した。共通ベンチマークの Julia は `+1.13` で起動し、解決版（今回 1.13.3）を記録する。`Manifest-v1.13.toml` は変更していない。既存フィクスチャ・測定値は再生成していない。
- CPU・GPU ベンチマークの一括実行：[PR #635](https://github.com/AtelierArith/mvmc-rs/pull/635)、[Issue #634](https://github.com/AtelierArith/mvmc-rs/issues/634)。準備・ビルド・計測・結果表の保存まで各 1 コマンドで実行できる。Python は `uv run` を使い、CPU と RTX 3060 の実機で検証した。
- tenferro v0.8 移行：[CPU #569](https://github.com/AtelierArith/mvmc-rs/issues/569)、[CUDA #570](https://github.com/AtelierArith/mvmc-rs/issues/570)、[共有拡張 #571](https://github.com/AtelierArith/mvmc-rs/issues/571)、[移行全体 #585](https://github.com/AtelierArith/mvmc-rs/issues/585)。GPU の古いバージョン表示も [#626](https://github.com/AtelierArith/mvmc-rs/issues/626) で修正した。
- CPU の L=128 並列性能調査と改善：[PR #625](https://github.com/AtelierArith/mvmc-rs/pull/625)、[Issue #586](https://github.com/AtelierArith/mvmc-rs/issues/586)。独立面の Pfaffian と測定行列の準備を並列化した。
- CPU の 8・16 スレッド追加改善：[PR #633](https://github.com/AtelierArith/mvmc-rs/pull/633)、[Issue #629](https://github.com/AtelierArith/mvmc-rs/issues/629)。ワーカーと Pfaffian バッファの再利用、Green 演算の負荷分散により、L=128 最適化・PhysCal の全 4 条件で C/Rust ≥ 1.1 を達成した。
- GPU PhysCal の再現・CUDA 追跡・PTX キャッシュ・数値と乱数検証：[PR #627](https://github.com/AtelierArith/mvmc-rs/pull/627)、[Issue #587](https://github.com/AtelierArith/mvmc-rs/issues/587)。すべて main にマージ済み。

## 性能の現状

全実装・全スレッド数の最新値、計時範囲、出典は [Benchmark Wiki](Benchmark-2026-11-01) にまとめている。ここでは要点のみ示す。Hubbard L=128、共通の入力・固定パラメータ、ウォームアップ 1 回＋本計測 3 回の中央値。全項目を同じコミット・セッションで再測定した値ではない。

CPU の C/Rust は #629 の交互計測。Docker 起動を除外し、プロセス起動・終了（C は `mpirun -np 1`）を含む wall time。物理コアに固定、BLAS は 1 スレッド、Rust は明示的 `c-order` 経路。

| CPU 対象 | スレッド数 | C | Rust | C/Rust |
|---|---:|---:|---:|---:|
| 最適化・20 SR ステップ | 8 | 19.565 秒 | 17.660 秒 | 1.108 倍 |
| 最適化・20 SR ステップ | 16 | 21.817 秒 | 16.417 秒 | 1.329 倍 |
| PhysCal・1 窓・Lanczos なし | 8 | 1.261 秒 | 1.026 秒 | 1.229 倍 |
| PhysCal・1 窓・Lanczos なし | 16 | 1.291 秒 | 0.961 秒 | 1.343 倍 |

4 条件すべてで C より 1.1 倍以上高速。明示的 `c-order` 経路・当該ホストの 3 回の中央値についての結果で、既定 `calc-m-all` 全体や他の入力への保証ではない。8 スレッド最適化の余裕は小さく、周波数固定・ホスト占有はしていない。変更前後の 1/4/8/16 スレッドで SFMT 全状態・消費語数・採否判断・保存配置が一致し、C/Rust 出力 56 ファイル対は既存の誤差境界を通過した（最大の誤差／許容境界比 0.188）。[測定条件・全反復・再現手順](https://github.com/AtelierArith/mvmc-rs/blob/c7c003db/benchmark/cpu_scaling_l128/results/20261103-issue629/report.md)

Julia CPU は #93 の並列化後に 1/4/8/16 スレッドを Julia 1.13.3 で再測定した（起動・初回 JIT を除く公開 API）。値は Benchmark Wiki と [Julia 側の測定記録](https://github.com/tmisawa/Julia-mVMC/blob/73140156ce813efb8b528516b4a9b5640247f23b/benchmark/cpu_l128/results/20261103/report.md)を参照。

GPU PhysCal は RTX 3060 で、起動・初回コンパイル・ファイル保存を除く公開 API が Rust 常駐 **0.554 秒**、Julia GPU **0.717 秒**（`+1.13`、1.13.3）。既存の単一 SFMT API は 2.488 秒。常駐 API と Julia は 320 XORWOW walker・81,920 提案、既存 API と CPU は単一 SFMT 連鎖・41,088 提案で、乱数経路と計算量が異なる。CPU/GPU 間や既存/常駐 API 間の時間比は同じカーネルの加速率ではない。サンプリング・測定区間の明示的転送は 0 回、呼び出し全体では upload 26 回・download 3 回。初回プロセスの CLI は NVRTC・準備・出力・終了を含めて 8.54 秒。[測定条件・全反復・転送記録](https://github.com/AtelierArith/mvmc-rs/blob/main/benchmark/gpu_physcal_resident/README.md)

GPU 最適化は既存の測定値（Rust 4.8553 秒、Julia 5.1455 秒）のままで、今回は再測定していない。

PR #637・#639 では Linux/macOS の CI が通過した。#639 のローカル全体テストは 1,645 件成功。#637 では CUDA ライブラリ 22 件、CLI・既存経路の統合 10 件などを確認した。

[CPU 調査と生データ](https://github.com/AtelierArith/mvmc-rs/tree/main/benchmark/cpu_scaling_l128)、[GPU 常駐 PhysCal の生データ](https://github.com/AtelierArith/mvmc-rs/tree/main/benchmark/gpu_physcal_resident)、[既存 GPU PhysCal の調査](https://github.com/AtelierArith/mvmc-rs/tree/main/benchmark/gpu_physcal_l128)を参照。GPU の機能拡張と残作業は [#574](https://github.com/AtelierArith/mvmc-rs/issues/574) で追跡する。

## ベンチマークを実行する

main（`cffc3dc5` 以降）のリポジトリのルートで実行する。共通の Hubbard L=128 の最適化と PhysCal（Lanczos なし）を対象とし、GPU PhysCal は常駐 API を計測する。

```bash
bash scripts/benchmark_cpu.sh
bash scripts/benchmark_gpu.sh
```

CPU は C・Julia・Rust の 1・4・8・16 スレッド、GPU は Julia・Rust を計測する。短い動作確認は `--smoke`、計測せず設定を見る場合は `--dry-run`。結果は `target/bench/` 以下の新規ディレクトリに保存される。[必要環境・全オプション・計時範囲とサンプリングの違い](https://github.com/AtelierArith/mvmc-rs/blob/main/scripts/benchmark/README.md)を参照。
