# mvmc-rs の現状

更新：2026-11-03。対象：main `ab10344c499872923ccbb96695d3a99c64d61e7a`。CPU の数値・乱数仕様は C mVMC 1.3.0 を正とし、Julia は補助参照とする。GPU 常駐 Opt は Julia GPU の数値・乱数契約を参照する。以下は対応する入力・実行経路の範囲を示す。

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
| GPU PhysCal | L=128 の既存単一 SFMT 連鎖で、GPU の Pfaffian・局所エネルギー・Green 計算が動作する。逆行列全体の CPU 転送を省ける。PTX 再利用でプロセスごとのコンパイルを削減した。 |

詳細は[日本語マニュアル](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/manual/ja/README.md)と[入力の対応表](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/manual/ja/07-input-files.md)を参照。

## できていないこと・制限

- **Lanczos の入力範囲**：FSZ／general 軌道とスピンを変える `Trans` は拒否する。通常 Lanczos の C 側の扱いも踏まえた制約を[調査記録 #576](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/reference/c-to-julia/verification/issue-576-lanczos-interall.md)に記載している。
- **CPU 入力・SR の制約**：BackFlow、SpinJastrow、グループ最適化と SR-CG の組み合わせ、および `NSRCG >= 2` と `NStore = 0` の組み合わせなどを拒否する。C の未定義ストレージ挙動を含む理由は[調査記録 #577](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/reference/c-to-julia/verification/issue-577-cpu-restrictions.md)を参照。
- **明示的 tenferro 測定 Pfaffian**：共有拡張 API の整備後も、`MVMC_RS_MEASURE_PF_BACKEND=tenferro` の本番経路への接続は未完了。現在は起動時に拒否する。既定の `calc-m-all` と明示的 `c-order` は使用できる。[#613](https://github.com/AtelierArith/mvmc-rs/issues/613)
- **GPU Opt のモデル範囲**：複素数／general／FSZ、RBM、DH、CG、MPI 等の追加対応は未完了。[#572](https://github.com/AtelierArith/mvmc-rs/issues/572)
- **GPU 特異 QP セクター**：cofactor 等による回復処理は未実装で、失敗として扱う。[#573](https://github.com/AtelierArith/mvmc-rs/issues/573)
- **統合ステージの GPU 常駐化**：既存経路のホスト側提案・射影・判断、O store／SR データ経路、A100 の指定条件での受入検証などが残る。[#517](https://github.com/AtelierArith/mvmc-rs/issues/517)、[#518](https://github.com/AtelierArith/mvmc-rs/issues/518)、[#519](https://github.com/AtelierArith/mvmc-rs/issues/519)。今回の RTX 3060 PhysCal の改善で、これらを完了したとは扱わない。
- **大規模な旧 multi-chain Opt**：320 OS スレッドでの OpenBLAS abort は、専用の GPU 常駐 Opt とは別経路の未解決課題。[#553](https://github.com/AtelierArith/mvmc-rs/issues/553)
- **MPI の比較・調整**：C・Julia・Rust の native MPI 比較と PhysCal MPI の性能調整は継続課題。[#495](https://github.com/AtelierArith/mvmc-rs/issues/495)、[#497](https://github.com/AtelierArith/mvmc-rs/issues/497)

## 今回完了した作業

- CPU・GPU ベンチマークの一括実行：[PR #635](https://github.com/AtelierArith/mvmc-rs/pull/635)、[Issue #634](https://github.com/AtelierArith/mvmc-rs/issues/634)。準備・ビルド・計測・結果表の保存まで各 1 コマンドで実行できる。Python は `uv run` を使い、CPU と RTX 3060 の実機で検証した。

- tenferro v0.8 移行：[CPU #569](https://github.com/AtelierArith/mvmc-rs/issues/569)、[CUDA #570](https://github.com/AtelierArith/mvmc-rs/issues/570)、[共有拡張 #571](https://github.com/AtelierArith/mvmc-rs/issues/571)、[移行全体 #585](https://github.com/AtelierArith/mvmc-rs/issues/585)。GPU の古いバージョン表示も [#626](https://github.com/AtelierArith/mvmc-rs/issues/626) で修正した。
- CPU の L=128 並列性能調査と改善：[PR #625](https://github.com/AtelierArith/mvmc-rs/pull/625)、[Issue #586](https://github.com/AtelierArith/mvmc-rs/issues/586)。独立面の Pfaffian と測定行列の準備を並列化した。
- CPU の 8・16 スレッド追加改善：[PR #633](https://github.com/AtelierArith/mvmc-rs/pull/633)、[Issue #629](https://github.com/AtelierArith/mvmc-rs/issues/629)。ワーカーと Pfaffian バッファの再利用、Green 演算の負荷分散により、L=128 最適化・PhysCal の全 4 条件で C/Rust ≥ 1.1 を達成した。
- GPU PhysCal の再現・CUDA 追跡・PTX キャッシュ・数値と乱数検証：[PR #627](https://github.com/AtelierArith/mvmc-rs/pull/627)、[Issue #587](https://github.com/AtelierArith/mvmc-rs/issues/587)。すべて main にマージ済み。

## 性能の現状

Hubbard L=128、各比較で同じ定義、PhysCal では同じ固定パラメータ、ウォームアップ 1 回＋本計測 3 回の中央値。CPU は明示的 `c-order` 測定経路、GPU は既存の単一 SFMT 連鎖。

CPU は #629 で新たに C/Rust を交互計測した。Docker 起動を除外し、プロセス起動・終了（C は `mpirun -np 1`）を含む wall time。物理コアに固定、BLAS は 1 スレッド。

| CPU 対象 | スレッド数 | C | Rust | C/Rust |
|---|---:|---:|---:|---:|
| 最適化・20 SR ステップ | 8 | 19.565 秒 | 17.660 秒 | 1.108 倍 |
| 最適化・20 SR ステップ | 16 | 21.817 秒 | 16.417 秒 | 1.329 倍 |
| PhysCal・1 窓・Lanczos なし | 8 | 1.261 秒 | 1.026 秒 | 1.229 倍 |
| PhysCal・1 窓・Lanczos なし | 16 | 1.291 秒 | 0.961 秒 | 1.343 倍 |

4 条件すべてで C より 1.1 倍以上高速になった。これは明示的 `c-order` 経路・当該ホストの 3 回の中央値についての結果で、既定 `calc-m-all` 全体や他の入力への保証ではない。8 スレッド最適化の余裕は小さく、周波数固定・ホスト占有はしていない。今回 1・4 スレッドや Julia は再計測していない。

変更前後の 1/4/8/16 スレッドと 16 スレッド再実行で、SFMT 全状態・消費語数・採否判断・保存配置が一致した。約 73 万個ずつの数値項目は既存の絶対・相対誤差境界を満たし、観測最大差は 0。今回の C/Rust 出力 56 ファイル対も同じ境界で通過し、最大の誤差／許容境界比は 0.188。C 全プロセスの RNG 状態を新規取得した比較ではない。[測定条件・全反復・再現手順](https://github.com/AtelierArith/mvmc-rs/blob/c7c003db/benchmark/cpu_scaling_l128/results/20261103-issue629/report.md)

GPU は従来の #587 の結果を保持している。RTX 3060 PhysCal CLI は PTX 再利用無効時 5.860 秒 → 有効時 2.852 秒。

出力なしのウォーム API は Rust GPU **2.563 秒**、Julia GPU **0.735 秒**。Rust は単一 SFMT 連鎖・41,088 提案、Julia は 320 XORWOW walker・81,920 提案で、同じカーネルの厳密な加速率ではない。PTX キャッシュは起動時の約 3 秒のコンパイルを省く改善であり、実行中の細かな GPU 往復・同期は残る。

**GPU 改善時の数値確認（#587）**：CPU/GPU 各 4 回で完全な SFMT 状態・消費数・採否判断・保存配置が一致した。33 組の出力の最大絶対差は約 `3.64e-12`。Julia との違いは初期化の乱数・配置から確認し、同じ配置でのエネルギーと全 Green 値は明示的な誤差境界で一致した。浮動小数点値と厳密な乱数・整数状態は分けて検証している。

Linux/macOS の通常・MPI/SIMD 構成を含む全 CI が通過した。#629 のローカル全体テストは 1,645 件成功し、Clippy・整形・ドキュメント検査、CUDA 全ターゲットのコンパイル確認にも成功した。RTX 3060 の関連 CUDA 回帰テスト 8 件は従来の #587 での結果で、今回の GPU 性能再測定ではない。対象条件と検証範囲は各レポートに記録している。

[Benchmark Wiki：全スレッド数・CPU/GPU・再現コマンド](Benchmark-2026-11-01)、[CPU 調査と生データ](https://github.com/AtelierArith/mvmc-rs/tree/main/benchmark/cpu_scaling_l128)、[GPU PhysCal 調査と生データ](https://github.com/AtelierArith/mvmc-rs/tree/main/benchmark/gpu_physcal_l128)を参照。GPU の機能拡張と統合ステージの残作業は [#574](https://github.com/AtelierArith/mvmc-rs/issues/574) で追跡する。

## ベンチマークを実行する

リポジトリのルートで実行する。共通の Hubbard L=128 の最適化と PhysCal（Lanczos なし）を対象とする。

```bash
bash scripts/benchmark_cpu.sh
bash scripts/benchmark_gpu.sh
```

CPU は C・Julia・Rust の 1・4・8・16 スレッド、GPU は Julia・Rust を計測する。短い動作確認は `--smoke`、計測せず設定を見る場合は `--dry-run`。結果は `target/bench/` 以下の新規ディレクトリに保存される。[必要環境・全オプション・計時範囲とサンプリングの違い](https://github.com/AtelierArith/mvmc-rs/blob/main/scripts/benchmark/README.md)を参照。
