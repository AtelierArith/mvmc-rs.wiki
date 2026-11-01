ここに議事録を書きます
## mvmc-rs の現状（2026-11-01）

対象は main の `af6aa25c68e821e4771b9db16580a4706787941a` と、この時点の公開 issue。CPU では mVMC の主要な計算を実行でき、C・Julia との参照比較も進んでいる。C の全機能を網羅した状態ではなく、GPU は経路ごとに対応範囲が異なる。

### できていること

| 領域 | 現状 |
|---|---|
| 入力・実行 | Expert mode 入力から CLI を実行できる。Standard mode は StdFace 入力から Expert ファイルを生成して実行できる。 |
| 変分最適化 | サンプリングと SR 最適化に対応。直接法と SR-CG、実数・複素数・FSZ の経路がある。 |
| 物理量計算 | 最適化済みパラメータを使う PhysCal、エネルギーや Green 関数などの出力に対応。 |
| Lanczos 補正 | `NLanczosMode=1,2` に対応。ただし下記の組み合わせに制限がある。 |
| 並列実行 | シリアル、MPI、`NSplitSize` を使うグループ実行に対応。一部の組み合わせは拒否される。 |
| 数値基盤 | SFMT 乱数、Pfaffian・逆行列、BLAS/LAPACK を使った計算経路がある。 |
| GPU 最適化 | 限定されたモデルで walker、サンプリング、観測量、直接 SR を GPU 上に保持する専用 Opt 経路がある。 |
| 検証・計測 | C／Julia の参照値、乱数や中間状態との比較、および Opt・PhysCal・MPI・GPU のベンチマークツールがある。 |

README には Heisenberg 鎖の real／complex／FSZ と Hubbard 鎖の計4例について、C との10ステップ比較と Julia との50ステップ比較が記録されている。これはその例と条件に対する検証であり、全入力・全モデルの検証完了を意味しない。詳細は [README](https://github.com/AtelierArith/mvmc-rs/blob/main/README.md) と[ユーザーマニュアル](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/manual/README.md)を参照。

### できていないこと・制限

- **CPU の入力・計算上の制限**：BackFlow と SpinJastrow は拒否される。Lanczos と FSZ／general 軌道、`InterAll`、スピンを変える `Trans` との組み合わせも拒否される。C 自体が拒否する場合や未定義の組み合わせも含め、残る制限を [#576](https://github.com/AtelierArith/mvmc-rs/issues/576)、[#577](https://github.com/AtelierArith/mvmc-rs/issues/577) で整理する。
- **グループ実行と SR-CG**：`NSplitSize > 1` の最適化で SR-CG を使う組み合わせは、C のストレージ挙動が未定義として拒否される。[#577](https://github.com/AtelierArith/mvmc-rs/issues/577)
- **GPU Opt の対象モデル**：GPU 常駐 Opt は実数・通常軌道・直接 SR に限定される。複素数／general／FSZ 軌道、RBM、DH、局在スピン、CG、MPI などへの拡張は未完了。[#572](https://github.com/AtelierArith/mvmc-rs/issues/572)
- **GPU の特異 QP セクター**：cofactor 等による回復処理は未実装で、失敗として扱う。[#573](https://github.com/AtelierArith/mvmc-rs/issues/573)
- **GPU PhysCal と統合ステージ経路**：専用 GPU 常駐 Opt とは別に、既存の統合ステージ経路における Opt／PhysCal 全体の GPU 常駐化と本番相当条件での検証は未完了。[#519](https://github.com/AtelierArith/mvmc-rs/issues/519)、[#518](https://github.com/AtelierArith/mvmc-rs/issues/518)、[#517](https://github.com/AtelierArith/mvmc-rs/issues/517)
- **性能・基盤**：MPI の C／Julia／Rust 比較、PhysCal の性能調整、tenferro Engine API への移行が残る。大量の Opt walker スレッド同時実行時の OpenBLAS abort も調査対象。[#495](https://github.com/AtelierArith/mvmc-rs/issues/495)、[#497](https://github.com/AtelierArith/mvmc-rs/issues/497)、[#553](https://github.com/AtelierArith/mvmc-rs/issues/553)、[#574](https://github.com/AtelierArith/mvmc-rs/issues/574)

**資料の注意**：マニュアルの対応表には現行コードより古い記述がある。PhysCal が BackFlow を黙認するという記述は #366 で修正済みで、現在は両実行経路で未対応 section を検査する。また `NSRCG >= 2` の一律拒否は #345 で変更され、`NStore=0` の C 未定義の組み合わせが拒否される。関連する記述の棚卸しは [#575](https://github.com/AtelierArith/mvmc-rs/issues/575) で追跡する。

CPU の数値仕様は C を正とし、Julia を補助参照とする。GPU Opt は Julia GPU を数値・乱数の参照として認めている。実装間の浮動小数点値は根拠のある許容誤差で比較し、乱数の初期化や同一制御経路での消費順は別途検証する。README 冒頭の「full bit-parity」という表現は現行の比較方針とは一致しない。

この整理は既存の記録とコードの確認に基づき、作成時にテストを再実行していない。
