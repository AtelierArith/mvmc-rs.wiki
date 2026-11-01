# mvmc-rs の現状

調査日：2026-11-01。対象：main の `5f5a490e3f4a4b77149b147f684ed2bbae252d77`。CPU の数値仕様は mVMC C 1.3.0 を正とし、Julia-mVMC は補助参照とする。GPU 常駐 Opt は Julia GPU を数値・乱数の参照とする。対応の記載は以下の入力条件に限り、すべてのモデルや組み合わせでの同一性を意味しない。

## できていること

| 分野 | 現状 |
|---|---|
| 入力と実行 | Expert mode の入力を CLI で実行できる。Standard mode は StdFace 入力から Expert ファイルを生成して実行できる。 |
| 変分最適化 | 実数・複素数・FSZ の計算経路、直接 SR と SR-CG がある。Gutzwiller、Jastrow、DH、RBM、並進・スピン射影にも対応経路がある。 |
| PhysCal | 固定パラメータでエネルギー、1 体・2 体 Green 関数などを計算できる。 |
| Lanczos | `NLanczosMode=1,2` でエネルギー補正、モード 2 では Green 関数も出力できる。通常軌道のスピン保存 `InterAll` を含むハミルトニアンにも対応する。詳細と制約は下記を参照。 |
| 並列実行 | シリアル、MPI、`NSplitSize` を使ったグループ実行をサポートする。 |
| 数値基盤 | SFMT、Pfaffian・逆行列、および BLAS/LAPACK を使う計算経路がある。 |
| GPU | 限定モデルを対象に、walker、サンプリング、観測量と直接 SR をデバイスに保持する GPU 常駐 Opt 経路がある。 |

詳細は [README](https://github.com/AtelierArith/mvmc-rs/blob/main/README.md) と[日本語マニュアル](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/manual/ja/README.md)を参照。入力の可否は[対応表](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/manual/ja/07-input-files.md)を参照。

## できていないこと・制限

- **Lanczos**：FSZ／general 軌道とスピンを変える `Trans` は拒否する。C の通常 Lanczos 経路はスピン反転 `Trans` の生成側スピンを無視するため、指定された演算子の計算には使えない。[C ソース調査](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/reference/c-to-julia/verification/issue-576-lanczos-interall.md)
- **CPU 入力と SR**：BackFlow と SpinJastrow は拒否する。`NSplitSize > 1` の最適化で SR-CG を使う組み合わせは、C が未初期化の保存領域を読み得るため拒否する。`NSRCG >= 2` は `NStore != 0` で使用でき、`NStore = 0` は C のストレージ挙動が未定義のため拒否する。[調査](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/reference/c-to-julia/verification/issue-577-cpu-restrictions.md)
- **GPU Opt の対象モデル**：GPU 常駐 Opt は実数・通常軌道・直接 SR の限定されたモデルに対応する。複素数／general／FSZ 軌道、RBM、DH、CG、MPI などへの拡張は未完了。[#572](https://github.com/AtelierArith/mvmc-rs/issues/572)
- **GPU の特異 QP セクター**：cofactor 等による回復処理は未実装で、失敗として扱う。[#573](https://github.com/AtelierArith/mvmc-rs/issues/573)
- **GPU PhysCal と統合ステージ**：専用の GPU 常駐 Opt とは別に、既存の統合ステージ経路における Opt／PhysCal 全体の GPU 常駐化と本番相当条件での検証は未完了。[#517](https://github.com/AtelierArith/mvmc-rs/issues/517)、[#518](https://github.com/AtelierArith/mvmc-rs/issues/518)、[#519](https://github.com/AtelierArith/mvmc-rs/issues/519)
- **性能・基盤**：MPI の C／Julia／Rust 比較、PhysCal の性能調整、tenferro Engine API 移行などが残る。大量の Opt walker スレッドでの OpenBLAS abort も調査対象。[#495](https://github.com/AtelierArith/mvmc-rs/issues/495)、[#497](https://github.com/AtelierArith/mvmc-rs/issues/497)、[#553](https://github.com/AtelierArith/mvmc-rs/issues/553)、[#574](https://github.com/AtelierArith/mvmc-rs/issues/574)

## 最近の変更と検証

- マニュアルの PhysCal 入力、SR ストレージ条件とグループ Lanczos に関する古い記述を更新した。[#575](https://github.com/AtelierArith/mvmc-rs/issues/575)
- BackFlow、SpinJastrow とグループ SR-CG の C 実装を調査し、制限を文書化した。[#577](https://github.com/AtelierArith/mvmc-rs/issues/577)
- Lanczos でスピン保存 `InterAll` を追加し、PhysCal の入力検証を共通化した。[#576](https://github.com/AtelierArith/mvmc-rs/issues/576)
- Linux x86_64 でワークスペースの通常対象 1,614 テストが通過。別途、実数・複素数・実数 nodal のモード 1／2 の 6 ケースで、未変更 C の出力との照合と、保存配置・乱数消費数・SFMT 状態の厳密比較に成功した。参照データ、対象条件、誤差境界は[フィクスチャの説明](https://github.com/AtelierArith/mvmc-rs/blob/main/tests/fixtures/native_c_lanczos_576/README.md)に記録している。

この比較は上記ケースの結果であり、すべての入力や将来のプラットフォームでの一致を保証するものではない。浮動小数点値は根拠のある許容誤差で比較し、同じ制御経路の乱数初期化・消費順は別に検証する。

#580 は Linux と macOS の通常構成・MPI／SIMD 構成を含む全 CI が通過した。

## ベンチマーク

[2026-11-01 のベンチマーク](Benchmark-2026-11-01)に対象、実行条件と再現コマンドを記載。RTX 3060 の GPU 常駐 Opt では Rust と Julia が動作し、ウォーム中央値はそれぞれ 4.8731 秒、5.1455 秒だった。GPU と共通の Hubbard L=128 最適化入力について、C・Julia・Rust の CPU 1・4・8・16 スレッド計測を完了した。Lanczos PhysCal の Julia CPU 計測も完了した。

[2026-11-02 の CPU・RTX 3060 共通入力 PhysCal](Benchmark-2026-11-01#physcal-l128-20261102)には、同じ固定パラメータを用いた C・Julia・Rust の CPU 1・4・8・16 スレッドと Julia・Rust GPU の実測値、提案回数、計時範囲、再現スクリプトを掲載している。
