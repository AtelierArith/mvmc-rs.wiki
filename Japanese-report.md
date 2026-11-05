# mvmc-rs の現状

更新：2026-11-05。対象：main `c71e5fb7`（PR #696 のマージ後）。CPU の数値・乱数仕様は C mVMC 1.4.0 を正とする（[#682](https://github.com/AtelierArith/mvmc-rs/issues/682) で 1.3.0 から移行済み）。GPU 常駐 Opt・PhysCal は Julia GPU の数値・乱数契約を参照する。以下は対応する入力・実行経路の範囲を示す。方針の一覧は [docs/PROJECT_DECISIONS.md](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/PROJECT_DECISIONS.md) を参照。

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
- **C 参照の移行**：mVMC 1.4.0 への移行（[#682](https://github.com/AtelierArith/mvmc-rs/issues/682)）は完了。submodule・引用・フィクスチャ出典を 1.4.0 に更新し、SR-CG（停止条件、DiagScale CG、`RescaleSmat`、fallback）・Jastrow 読み込み・出力書式の新仕様を採用した。GPU の DiagScale 等は [#694](https://github.com/AtelierArith/mvmc-rs/issues/694)、1.3.0・Julia CPU 参照の削除は [#695](https://github.com/AtelierArith/mvmc-rs/issues/695)。Julia 側にも同じ移行を提案した（[tmisawa/Julia-mVMC#95](https://github.com/tmisawa/Julia-mVMC/issues/95)）。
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
- **C 参照の 1.4.0 移行の決定**：[#682](https://github.com/AtelierArith/mvmc-rs/issues/682)（完了：PR [#691](https://github.com/AtelierArith/mvmc-rs/pull/691)・[#692](https://github.com/AtelierArith/mvmc-rs/pull/692)・[#693](https://github.com/AtelierArith/mvmc-rs/pull/693)・[#696](https://github.com/AtelierArith/mvmc-rs/pull/696)。1.3.0・Julia CPU 参照の削除は [#695](https://github.com/AtelierArith/mvmc-rs/issues/695) で段階的に行う）。Julia 側の提案は [tmisawa/Julia-mVMC#95](https://github.com/tmisawa/Julia-mVMC/issues/95)。
- **方針の文書化**：PR [#683](https://github.com/AtelierArith/mvmc-rs/pull/683) で [docs/PROJECT_DECISIONS.md](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/PROJECT_DECISIONS.md) にオーナーの決定（C 参照の移行、C の不具合の扱い、GPU の方針など）をまとめた。

## 性能の現状

2026-11-05 に main `c71e5fb7`（C 1.4.0 移行後）で、C 1.4.0・Julia・Rust の全項目を同じセッションで再測定した。全反復・条件・再現手順は [Benchmark-2026-11-05](Benchmark-2026-11-05)。Hubbard L=128、共通の入力・固定パラメータ、ウォームアップ 1 回＋本計測 3 回の中央値（秒）。

| 対象 | 1 コア | 4 コア | 8 コア | 16 コア | RTX 3060 |
|---|---:|---:|---:|---:|---:|
| 最適化 C 1.4.0 | 92.735 | 29.915 | 19.558 | 21.161 | GPU 版なし |
| 最適化 Julia | 78.035 | 40.257 | 34.204 | 29.170 | 5.159 |
| 最適化 Rust | **69.036** | **24.377** | **16.721** | **14.779** | **4.980** |
| PhysCal C 1.4.0 | 5.785 | 1.925 | 1.266 | 1.290 | GPU 版なし |
| PhysCal Julia | 4.377 | 2.841 | 2.304 | 2.006 | 0.718 |
| PhysCal Rust | **3.728** | **1.382** | **0.946** | **0.901** | **0.570** |

全 10 条件で Rust が最速。CPU では C より 1.17〜1.55 倍、Julia より 1.13〜2.44 倍速い。#649 の CPU 高速化により、前回（[Benchmark-2026-11-01](Benchmark-2026-11-01)）負けていた 1 コア最適化（Julia 77.078 秒に対し Rust 79.786 → 69.036 秒）と 4 コア PhysCal（C 1.909 秒に対し Rust 2.930 → 1.382 秒）も逆転した。CPU の C・Rust は起動・終了を含むプロセス時間、Julia と GPU は初回 JIT・コンパイルを除く公開 API。CPU は SFMT 単一連鎖、GPU は XORWOW 320 walker で計算量が異なるため、CPU/GPU の時間比は同じ計算の加速率ではない。

## ベンチマークを実行する

main（`c71e5fb7` 以降）のリポジトリのルートで実行する。共通の Hubbard L=128 の最適化と PhysCal（Lanczos なし）を対象とし、GPU PhysCal は常駐 API を計測する。

```bash
bash scripts/benchmark_cpu.sh
bash scripts/benchmark_gpu.sh
```

CPU は C・Julia・Rust の 1・4・8・16 スレッド、GPU は Julia・Rust を計測する。短い動作確認は `--smoke`、計測せず設定を見る場合は `--dry-run`。結果は `target/bench/` 以下の新規ディレクトリに保存される。[必要環境・全オプション・計時範囲とサンプリングの違い](https://github.com/AtelierArith/mvmc-rs/blob/main/scripts/benchmark/README.md)を参照。
