# mvmc-rs の現状

更新：2026-11-05。対象：main `e517d71b`（PR #688 のマージ後）。CPU の数値・乱数仕様は C mVMC 1.3.0 を正とし、Julia は補助参照とする。C 参照を mVMC 1.4.0 へ移す方針を決定し、移行作業中（[#682](https://github.com/AtelierArith/mvmc-rs/issues/682)）。GPU 常駐 Opt・PhysCal は Julia GPU の数値・乱数契約を参照する。以下は対応する入力・実行経路の範囲を示す。方針の一覧は [docs/PROJECT_DECISIONS.md](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/PROJECT_DECISIONS.md) を参照。

## できていること

| 分野 | 現状 |
|---|---|
| 入力・実行 | Expert mode を CLI で実行できる。Standard mode では StdFace から Expert 入力を生成・実行できる。 |
| CPU 最適化 | 実数・複素数・FSZ、直接 SR・SR-CG の計算経路がある。Gutzwiller、Jastrow、DH、RBM、並進・スピン射影にも対応経路がある。 |
| PhysCal | 固定パラメータでエネルギー、1 体・2 体 Green 関数を計算できる。 |
| Lanczos | 通常軌道でモード 1・2 に対応し、モード 2 の Green 出力とスピン保存 `InterAll` を扱える。 |
| 並列実行 | CPU 内部並列、MPI、`NSplitSize` によるグループ実行がある。性能は計算経路・スレッド数に依存する。 |
| tenferro | CPU と独立 CUDA workspace を v0.9.0 に移行済み。`MVMC_RS_MEASURE_PF_BACKEND=tenferro` の測定 Pfaffian を、実数・非 FSZ 入力で使用できる。 |
| GPU 常駐 Opt・PhysCal | 専用 API（`opt::run_gpu_para_opt_from_namelist`、`physcal::run_gpu_phys_cal_from_namelist`、`mvmc-cuda resident-physcal`）で、XORWOW walker・乱数・サンプリング・観測量・SR を GPU に保持する。対応範囲は実数・複素数の通常軌道、Gutzwiller/Jastrow、DH2/DH4、RBM（実係数）、OptTrans、局所スピンと交換提案（`NExUpdatePath=1,2`）、SR-CG（Opt）。特異な QP 面は面ごとに回復する。GPU の経路はこの常駐 API のみ。 |

詳細は[日本語マニュアル](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/manual/ja/README.md)、[入力の対応表](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/manual/ja/07-input-files.md)、[GPU 常駐経路のモデル対応表](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/design/gpu-resident-model-support.md)を参照。

## できていないこと・制限

- **Lanczos の入力範囲**：FSZ／general 軌道とスピンを変える `Trans` は拒否する。通常 Lanczos の C 側の扱いも踏まえた制約を[調査記録 #576](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/reference/c-to-julia/verification/issue-576-lanczos-interall.md)に記載している。
- **CPU 入力・SR の制約**：BackFlow、SpinJastrow、グループ最適化と SR-CG の組み合わせ、および `NSRCG >= 2` と `NStore = 0` の組み合わせなどを拒否する。C の未定義ストレージ挙動を含む理由は[調査記録 #577](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/reference/c-to-julia/verification/issue-577-cpu-restrictions.md)を参照。`NExUpdatePath` は 0〜3 のみ受け付ける。1.4.0 の t-J 等（4〜6）は未移植で、起動前に拒否する（[#681](https://github.com/AtelierArith/mvmc-rs/issues/681)）。
- **tenferro 測定 Pfaffian**：複素数・FSZ 入力は、出力前に終了コード 2 で拒否する。
- **GPU 常駐経路のモデル範囲**：general 軌道／FSZ／`2Sz≠0`／`NExUpdatePath=3` は未対応（マイルストーン 7、spin-flip の移動・演算子が必要）。複素数モードでは RBM、OptTrans、DH2/DH4、局所スピン、SR-CG を拒否する。`NSplitSize>1`・MPI と Lanczos は設計がなく、拒否する。いずれも GPU 確保前に拒否する。[#572](https://github.com/AtelierArith/mvmc-rs/issues/572)
- **GPU 常駐 PhysCal の出力**：`resident-physcal` はアンサンブル平均を出力し、通常 CLI の C 形式ファイルは出力しない。
- **C 参照の移行**：mVMC 1.4.0 への移行（[#682](https://github.com/AtelierArith/mvmc-rs/issues/682)）は進行中。参照の固定、フィクスチャ出典の更新、SR-CG 等の契約変更の採用が残る。Julia 側にも同じ移行を提案した（[tmisawa/Julia-mVMC#95](https://github.com/tmisawa/Julia-mVMC/issues/95)）。
- **FSZ の任意実行ゲート**：既定のテストには含まれない FSZ の ctest／phase5 ゲートが main で失敗する（prefix-1 の不一致、フィクスチャ欠落）。#679 以前から失敗しており、原因を調査中。[#689](https://github.com/AtelierArith/mvmc-rs/issues/689)

## 今回完了した作業

前回（2026-11-04）以降に main にマージした作業。

- **旧 C 順序 GPU 経路の削除**：[#643](https://github.com/AtelierArith/mvmc-rs/issues/643)、PR [#646](https://github.com/AtelierArith/mvmc-rs/pull/646)・[#650](https://github.com/AtelierArith/mvmc-rs/pull/650)・[#654](https://github.com/AtelierArith/mvmc-rs/pull/654)・[#655](https://github.com/AtelierArith/mvmc-rs/pull/655)。SFMT／C 順序の GPU `StageBackend`、CUDA provider、旧サンプラー・測定・SR モジュール、PTX キャッシュと関連文書を削除した。`mvmc-cuda` は `resident-physcal` のみを持つ。
- **tenferro 0.9.0 への移行**：[#644](https://github.com/AtelierArith/mvmc-rs/issues/644)、PR [#657](https://github.com/AtelierArith/mvmc-rs/pull/657)。ルート・CUDA・ベンチマークの各 workspace を更新した。ソースの移行は不要で、C 順序の出力と乱数は変わらない。
- **GPU 常駐の特異 QP 面の回復**：[#573](https://github.com/AtelierArith/mvmc-rs/issues/573)、PR [#648](https://github.com/AtelierArith/mvmc-rs/pull/648)・[#653](https://github.com/AtelierArith/mvmc-rs/pull/653)。Julia GPU に合わせ、特異な面を無効とし、その walker は完全 Pfaffian と厳密な余因子で計算を続ける。全体の重なりが 0 または非有限のときは失敗とする。C は失敗したサンプルを捨てるが、CPU/C 順序経路は変更していない。
- **GPU Pfaffian のピボット修正**：[#656](https://github.com/AtelierArith/mvmc-rs/issues/656)、PR [#658](https://github.com/AtelierArith/mvmc-rs/pull/658)。旧来の即時更新経路で、公開する Pfaffian と逆行列のピボットが異なる値を使っていた。C と同じ値に揃え、条件数に基づく誤差境界で検証する。テストを CUDA ゲートに戻した。
- **CPU の高速化**：[#649](https://github.com/AtelierArith/mvmc-rs/issues/649)、PR [#651](https://github.com/AtelierArith/mvmc-rs/pull/651)・[#652](https://github.com/AtelierArith/mvmc-rs/pull/652)・[#661](https://github.com/AtelierArith/mvmc-rs/pull/661)。`UpdateMAll` のレジスタブロック化、Pfaffian・逆行列カーネルの改善、Green 演算子の動的スケジュールなど。結果はビット単位で一致し、乱数状態・採否判断も一致する。PR 内の計測では L128 の 1 スレッドで Julia を上回り、4 スレッド PhysCal で C より高速になった。Benchmark Wiki の値は未更新。
- **tenferro 測定 Pfaffian**：[#613](https://github.com/AtelierArith/mvmc-rs/issues/613)、PR [#663](https://github.com/AtelierArith/mvmc-rs/pull/663)。tenferro 0.9 にも skew 分解がないため、PfaPack 拡張演算を tenferro の準備済みプログラムとして実行する。ネイティブ C との比較は既存の境界のまま通過した。
- **pulp／LoopVectorization の評価（不採用）**：[#641](https://github.com/AtelierArith/mvmc-rs/issues/641)、PR [#664](https://github.com/AtelierArith/mvmc-rs/pull/664)。ビット一致の pulp 実装は手書き AVX2 より全体で 1〜3% 遅く、FMA 版は結果が変わる。本番コードは変更していない。[報告](https://github.com/AtelierArith/mvmc-rs/tree/main/benchmark/pulp_lv_641)
- **GPU 常駐経路のモデル拡張**（[#572](https://github.com/AtelierArith/mvmc-rs/issues/572)）：
  - 対応表：PR [#647](https://github.com/AtelierArith/mvmc-rs/pull/647)。
  - M0：PhysCal で `NSRCG` を受け付ける（PR [#659](https://github.com/AtelierArith/mvmc-rs/pull/659)）。
  - M1：局所スピンと交換提案（[#660](https://github.com/AtelierArith/mvmc-rs/issues/660)、PR [#662](https://github.com/AtelierArith/mvmc-rs/pull/662)）。Julia GPU を参照する。
  - M2：DH2/DH4（[#665](https://github.com/AtelierArith/mvmc-rs/issues/665)、PR [#666](https://github.com/AtelierArith/mvmc-rs/pull/666)）。
  - M3：RBM（[#667](https://github.com/AtelierArith/mvmc-rs/issues/667)、PR [#668](https://github.com/AtelierArith/mvmc-rs/pull/668)）。
  - M4：Opt の SR-CG（[#670](https://github.com/AtelierArith/mvmc-rs/issues/670)、PR [#672](https://github.com/AtelierArith/mvmc-rs/pull/672)）。反復ごとのホスト往復はない。
  - M5：OptTrans（[#674](https://github.com/AtelierArith/mvmc-rs/issues/674)、PR [#675](https://github.com/AtelierArith/mvmc-rs/pull/675)）。
  - M6：複素数の通常軌道（[#678](https://github.com/AtelierArith/mvmc-rs/issues/678)、PR [#688](https://github.com/AtelierArith/mvmc-rs/pull/688)）。

  M2〜M6 は Julia GPU が対応していない新機能で、サンプラーは Julia GPU の乱数契約のまま、物理は C に従う Rust CPU C 順序経路で検証した。残りは M7（general 軌道／FSZ）。
- **C の不具合は再現せず、正しい数式を保つ**：
  - 実数モード RBM：[#669](https://github.com/AtelierArith/mvmc-rs/issues/669)、PR [#671](https://github.com/AtelierArith/mvmc-rs/pull/671)。サンプリングで RBM 因子を省いていた。upstream [tmisawa/Julia-mVMC#59](https://github.com/tmisawa/Julia-mVMC/issues/59)。
  - OptTrans のフラグ：[#676](https://github.com/AtelierArith/mvmc-rs/issues/676)、PR [#684](https://github.com/AtelierArith/mvmc-rs/pull/684)。C `GetInfoOptTrans` の誤ったフラグの再現をやめ、重みを最適化する。upstream [tmisawa/Julia-mVMC#94](https://github.com/tmisawa/Julia-mVMC/issues/94)。
- **mVMC 1.4.0 の調査**：[#677](https://github.com/AtelierArith/mvmc-rs/issues/677)。1.4.0 の修正点と新機能を 1.3.0 と比較した。後続：
  - `NExUpdatePath` 0〜3 以外を拒否する（[#681](https://github.com/AtelierArith/mvmc-rs/issues/681)、PR [#685](https://github.com/AtelierArith/mvmc-rs/pull/685)）。
  - ComplexUHF のレコード数不足をエラーにする（[#680](https://github.com/AtelierArith/mvmc-rs/issues/680)、PR [#686](https://github.com/AtelierArith/mvmc-rs/pull/686)）。
  - 複素 FSZ の交換受理に C の rank-two 更新 `UpdateMAllTwo_fsz` を移植した（[#679](https://github.com/AtelierArith/mvmc-rs/issues/679)、PR [#687](https://github.com/AtelierArith/mvmc-rs/pull/687)）。これまでは Julia 由来の再計算だった。PR 内の計測でサンプリングが 2.8 倍速い。
- **C 参照の 1.4.0 移行の決定**：[#682](https://github.com/AtelierArith/mvmc-rs/issues/682)（進行中）。Julia 側の提案は [tmisawa/Julia-mVMC#95](https://github.com/tmisawa/Julia-mVMC/issues/95)。
- **方針の文書化**：PR [#683](https://github.com/AtelierArith/mvmc-rs/pull/683) で [docs/PROJECT_DECISIONS.md](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/PROJECT_DECISIONS.md) にオーナーの決定（C 参照の移行、C の不具合の扱い、GPU の方針など）をまとめた。

## 性能の現状

**以下の数値は [Benchmark-2026-11-01](Benchmark-2026-11-01) の測定シリーズ（2026-11-01〜04）の値で、それ以降の CPU 高速化（#649）と GPU の機能追加・経路削除を反映していない。#682（C 参照の 1.4.0 移行）の後に再測定する。**

全実装・全スレッド数の値、計時範囲、出典は [Benchmark Wiki](Benchmark-2026-11-01) にまとめている。ここでは要点のみ示す。Hubbard L=128、共通の入力・固定パラメータ、ウォームアップ 1 回＋本計測 3 回の中央値。全項目を同じコミット・セッションで再測定した値ではない。

CPU の C/Rust は #629 の交互計測。Docker 起動を除外し、プロセス起動・終了（C は `mpirun -np 1`）を含む wall time。物理コアに固定、BLAS は 1 スレッド、Rust は明示的 `c-order` 経路。

| CPU 対象 | スレッド数 | C | Rust | C/Rust |
|---|---:|---:|---:|---:|
| 最適化・20 SR ステップ | 8 | 19.565 秒 | 17.660 秒 | 1.108 倍 |
| 最適化・20 SR ステップ | 16 | 21.817 秒 | 16.417 秒 | 1.329 倍 |
| PhysCal・1 窓・Lanczos なし | 8 | 1.261 秒 | 1.026 秒 | 1.229 倍 |
| PhysCal・1 窓・Lanczos なし | 16 | 1.291 秒 | 0.961 秒 | 1.343 倍 |

4 条件すべてで C より 1.1 倍以上高速。明示的 `c-order` 経路・当該ホストの 3 回の中央値についての結果で、既定 `calc-m-all` 全体や他の入力への保証ではない。8 スレッド最適化の余裕は小さく、周波数固定・ホスト占有はしていない。変更前後の 1/4/8/16 スレッドで SFMT 全状態・消費語数・採否判断・保存配置が一致し、C/Rust 出力 56 ファイル対は既存の誤差境界を通過した（最大の誤差／許容境界比 0.188）。[測定条件・全反復・再現手順](https://github.com/AtelierArith/mvmc-rs/blob/c7c003db/benchmark/cpu_scaling_l128/results/20261103-issue629/report.md)

Julia CPU は #93 の並列化後に 1/4/8/16 スレッドを Julia 1.13.3 で再測定した（起動・初回 JIT を除く公開 API）。値は Benchmark Wiki と [Julia 側の測定記録](https://github.com/tmisawa/Julia-mVMC/blob/73140156ce813efb8b528516b4a9b5640247f23b/benchmark/cpu_l128/results/20261103/report.md)を参照。

GPU PhysCal は RTX 3060 で、起動・初回コンパイル・ファイル保存を除く公開 API が Rust 常駐 **0.554 秒**、Julia GPU **0.717 秒**（`+1.13`、1.13.3）。旧単一 SFMT API は 2.488 秒だったが、この経路は #643 で削除した。常駐 API と Julia は 320 XORWOW walker・81,920 提案、旧 API と CPU は単一 SFMT 連鎖・41,088 提案で、乱数経路と計算量が異なる。CPU/GPU 間や旧/常駐 API 間の時間比は同じカーネルの加速率ではない。サンプリング・測定区間の明示的転送は 0 回、呼び出し全体では upload 26 回・download 3 回。初回プロセスの CLI は NVRTC・準備・出力・終了を含めて 8.54 秒。[測定条件・全反復・転送記録](https://github.com/AtelierArith/mvmc-rs/blob/main/benchmark/gpu_physcal_resident/README.md)

GPU 最適化は既存の測定値（Rust 4.8553 秒、Julia 5.1455 秒）のままで、再測定していない。

[CPU 調査と生データ](https://github.com/AtelierArith/mvmc-rs/tree/main/benchmark/cpu_scaling_l128)、[GPU 常駐 PhysCal の生データ](https://github.com/AtelierArith/mvmc-rs/tree/main/benchmark/gpu_physcal_resident)、[旧 GPU PhysCal の調査（履歴）](https://github.com/AtelierArith/mvmc-rs/tree/main/benchmark/gpu_physcal_l128)を参照。tenferro の利用拡大は [#574](https://github.com/AtelierArith/mvmc-rs/issues/574) で追跡する。

## ベンチマークを実行する

main（`cffc3dc5` 以降）のリポジトリのルートで実行する。共通の Hubbard L=128 の最適化と PhysCal（Lanczos なし）を対象とし、GPU PhysCal は常駐 API を計測する。

```bash
bash scripts/benchmark_cpu.sh
bash scripts/benchmark_gpu.sh
```

CPU は C・Julia・Rust の 1・4・8・16 スレッド、GPU は Julia・Rust を計測する。短い動作確認は `--smoke`、計測せず設定を見る場合は `--dry-run`。結果は `target/bench/` 以下の新規ディレクトリに保存される。[必要環境・全オプション・計時範囲とサンプリングの違い](https://github.com/AtelierArith/mvmc-rs/blob/main/scripts/benchmark/README.md)を参照。
