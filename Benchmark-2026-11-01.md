# ベンチマーク（2026-11-01）

2026-11-03 の更新：[更新後 Julia・Rust の Lanczos PhysCal 再測定](#cpulanczos-physcal)、[CPU 並列性能の改善（#586）](#cpu-scaling-l128-20261103)、[C より 1.1 倍以上高速化（#629）](#cpu-scaling-l128-issue629)、[GPU PhysCal の再測定と改善](#physcal-l128-20261103)。初回記録と追記は、各節のソース版・計時範囲を分けて記載している。

初回計測で使った Rust main は `5f5a490e3f4a4b77149b147f684ed2bbae252d77`、Julia-mVMC は `22bc829d3607e4aff860d5b0d1244932fac585fe`、C は mVMC 1.3.0 `d73d06bd529d3b2573f38eb5817c4a5f52971006`。ホストは Linux x86_64、Xeon E5-2699 v3、Rust 1.99.0、Julia 1.13.1。計測条件、中央値と再現コマンドを以下に示す。

## CPU・GPU ベンチマークの一括実行

リポジトリのルートから、次の各 1 コマンドで準備・ビルド・計測・結果表の作成まで実行できる。

```bash
bash scripts/benchmark_cpu.sh
bash scripts/benchmark_gpu.sh
```

対象は共通の Hubbard L=128 入力の **20 ステップ最適化と固定パラメータ PhysCal（Lanczos なし）**。CPU は C・Julia・Rust を 1・4・8・16 物理コアで、GPU は Julia・Rust を選択した NVIDIA GPU で計測する。ウォームアップ 1 回＋本計測 3 回。Python はすべて `uv run --no-project python` 経由で実行する。

結果は新規の `target/bench/cpu-<UTC>-<pid>`／`gpu-<UTC>-<pid>` に保存し、`report.md` が結果の表、`summary.json` が中央値、`timings.json` が各反復、`metadata.json` と実装別ログがソース・入力・環境の記録になる。CPU は明示的 PF/SR `c-order` 経路。CPU の CLI と Julia の API、GPU の walker／乱数契約などの違いはレポートと説明書に記載している。

短い動作確認は `--smoke`、実行せず計画を見る場合は `--dry-run`。GPU の指定例は `bash scripts/benchmark_gpu.sh --device 1`。CPU と GPU の入口を同時に実行しようとすると、共通ロックで拒否する。小さい問題・本計測 1 回の smoke 値を、このページのフルサイズ性能表の代わりには使わない。Lanczos の再現は別節の専用ドライバーを使う。

必要な Linux・Rust/BLAS・Juliaup 1.13.1・`uv`、CPU 用 Docker、GPU 用 CUDA ライブラリ等の前提と全オプションは [一括実行の説明書](https://github.com/AtelierArith/mvmc-rs/blob/main/scripts/benchmark/README.md) を参照。[PR #635](https://github.com/AtelierArith/mvmc-rs/pull/635)、[CPU・RTX 3060 の実機検証記録](https://github.com/AtelierArith/mvmc-rs/tree/main/benchmark/entrypoints/results/20261103-smoke)。

## CPU：Lanczos PhysCal

6 サイト Hubbard 鎖の固定パラメータ PhysCal を対象とする。従来の `phys_lanczos`（Lanczos モード 1）と、スピン保存 `InterAll` を追加したモード 1・2 を計測する。各試行は `NVMCSample=20000`、`NDataQtySmp=20`、乱数 seed 1。実装ごとに計算スレッドを 1・4・8・16 とし、BLAS は 1 スレッドに固定する。ウォームアップ 1 回、計測 3 回の中央値。**2026-11-03 に更新後の Julia と現在の Rust だけを再計測した。C 列は初回の過去記録を保持しており、今回の再測定ではない。** 各条件は逐次実行し、CPU affinity・周波数固定はしていない。

Julia は upstream PR [#90](https://github.com/tmisawa/Julia-mVMC/pull/90) を含む `611031147f1bad9704c55084f6817feeba481b13`、Julia 1.13.1、OpenBLAS 0.3.30 ILP64。Rust の実装は main `835cbad931e9303a465ee6845e96755dfe5031a1`（submodule 更新 PR #631 と計測用ファイルのみを重ねた状態）、Rust 1.99.0、OpenBLAS 0.3.26。ホストは Linux x86_64、Xeon E5-2699 v3。Rust は明示的な `c-order` 測定経路を使った。

**計時範囲**：Julia は同一プロセス内の公開 API（入力読み込みと出力を含み、初回 JIT・プロセス起動・直前の明示的 GC を除外）。Rust は CLI の起動から終了まで。C は初回記録の `mpirun` 起動から終了まで。全列を同時期・同じ計時範囲で測った厳密な速度比ではない。

**従来 Lanczos モード 1**

| CPU スレッド数 | C（過去の記録） | Julia（更新後） | Rust（再計測） |
|---:|---:|---:|---:|
| 1 | 37.432 秒 | 57.010 秒 | 32.644 秒 |
| 4 | 59.024 秒 | 57.928 秒 | 40.895 秒 |
| 8 | 80.723 秒 | 58.915 秒 | 45.421 秒 |
| 16 | 121.756 秒 | 59.883 秒 | 47.280 秒 |

**InterAll Lanczos モード 1**

| CPU スレッド数 | C（過去の記録） | Julia（更新後） | Rust（再計測） |
|---:|---:|---:|---:|
| 1 | 55.444 秒 | 112.181 秒 | 62.813 秒 |
| 4 | 76.488 秒 | 117.086 秒 | 73.294 秒 |
| 8 | 103.218 秒 | 114.419 秒 | 77.397 秒 |
| 16 | 149.027 秒 | 117.568 秒 | 79.188 秒 |

**InterAll Lanczos モード 2**

| CPU スレッド数 | C（過去の記録） | Julia（更新後） | Rust（再計測） |
|---:|---:|---:|---:|
| 1 | 79.207 秒 | 166.002 秒 | 85.371 秒 |
| 4 | 110.051 秒 | 171.593 秒 | 96.929 秒 |
| 8 | 136.745 秒 | 172.114 秒 | 101.337 秒 |
| 16 | 217.174 秒 | 174.022 秒 | 114.624 秒 |

**Julia の改善**：1 スレッドの従来モード 1 は 454.257 秒 → 57.010 秒（約 7.97 倍）、InterAll モード 1 は 746.082 秒 → 112.181 秒（約 6.65 倍）、モード 2 は 1117.092 秒 → 166.002 秒（約 6.73 倍）。いずれも当該ホストでの更新前後の観測値で、周波数固定・ホスト占有はしていない。Rust の InterAll モード 2・16 スレッドの本計測は 116.907／114.624／107.865 秒で、全 3 回を除外せず保持した。

**出力検証と制限**：全 96 実行（24 ウォームアップ＋72 本計測）の Lanczos 出力 5,760 ファイルの形状と有限性を検査した。同じスレッド数での反復間の最大絶対差は 0、スレッド数をまたぐ同一実装内の最大差は約 `4.93e-13`。1 スレッドの初回本計測について、更新後 Julia と保存済みの更新前 Julia の差は全 Lanczos 出力で最大約 `3.46e-13`、Rust の 1 スレッド初回本計測は保存済み Rust と数値差 0 だった。計算値を bitwise 比較する検査ではない。

同じ 1 スレッド初回本計測の比較で、従来モード 1 の Julia/Rust 差は最大約 `9.12e-13`。一方、**InterAll モード 1・2 は既存の Julia/Rust 不一致が残る**（QQQQ の最大絶対差 `0.4573802746838851`、`ls_out` は約 `0.02279`）。更新前 Julia との一致を確認しており、今回の高速化で新しく生じた差ではない。Monte Carlo ノイズとして扱ったり、全実装の数値一致が通ったと解釈したりしない。上流の通常 C 参照 Lanczos 統合テスト 65 件と新規 Pfaffian 回帰テスト 328 件は通ったが、この InterAll 入力での不一致の解消を意味しない。

[全反復・出力・ハッシュ・検証結果・再現スクリプト](https://github.com/AtelierArith/mvmc-rs/tree/e1e7cc0d7df1454c824e5ec70d35beced48e7f65/benchmark/lanczos_refresh)、[更新前の表](https://github.com/AtelierArith/mvmc-rs/blob/e1e7cc0d7df1454c824e5ec70d35beced48e7f65/benchmark/lanczos_refresh/historical-wiki.md)、[PR #632](https://github.com/AtelierArith/mvmc-rs/pull/632)。

**スレッド並列について**：今回の 6 サイト入力では、1 スレッドから増やしても明確な高速化は見られず、C はむしろ遅くなった。初回の C 計測では複数コアの使用を観測している。小さい問題では並列処理の管理や同期の負荷が計算時間を上回る可能性があるが、今回の測定では原因を特定していない。設定スレッド数と各カーネルの実際の並列実行は区別する必要がある。

この結果は、Lanczos PhysCal 全般で並列化が効かないことを示すものではない。より大きな系や個々の Lanczos 処理での効果を判断するには、系のサイズを変えた計測と処理ごとのプロファイルが必要。参考として、同じ計算機の [L=128・Lanczos なし PhysCal](#physcal-l128-20261102) では、C は 1 スレッド 6.219 秒から 8 スレッド 1.639 秒、Rust は 4.679 秒から 3.273 秒へ短縮した。入力と計算内容が異なるため、Lanczos 自体の並列効果を直接比較するものではない。

### 更新後 Julia・Rust の再現コマンド

Linux x86_64 と通常の Rust／BLAS・LAPACK 開発環境、Juliaup の Julia 1.13.1、`uv` が必要。以下は新しい checkout と出力先を使い、C は実行しない。3 ケース × 4 スレッド数 × 2 実装 × 4 反復を逐次実行するため、完了まで時間がかかる。別のビルド・ベンチマークと同時実行しない。

```bash
git clone https://github.com/AtelierArith/mvmc-rs /tmp/mvmc-lanczos-630-repro
cd /tmp/mvmc-lanczos-630-repro
git checkout --detach e1e7cc0d7df1454c824e5ec70d35beced48e7f65
git submodule update --init --recursive extern/Julia-mVMC
JULIA_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 \
  julia +1.13.1 --project=extern/Julia-mVMC --startup-file=no \
  -e 'using Pkg; Pkg.instantiate(); Pkg.build("PfaPack"); Pkg.build("SFMT")'
CARGO_TARGET_DIR=/tmp/mvmc-lanczos-630-target \
  cargo build --locked --release -p mvmc-cli
uv run --no-project python benchmark/lanczos_refresh/measure.py \
  --rust /tmp/mvmc-lanczos-630-target/release/mvmc \
  --output /tmp/mvmc-lanczos-630-results
uv run --no-project python benchmark/lanczos_refresh/verify.py \
  /tmp/mvmc-lanczos-630-results
```

ドライバーが元の fixture と固定パラメータをコピーし、`NVMCSample=20000`・`NDataQtySmp=20` を設定する。各条件のスレッド環境、BLAS 1 スレッド、計時、全反復の出力保存もドライバー内で指定している。`summary.json` が中央値、`timings.json` がウォームアップを含む全時間、`verification.json` が検証結果。保存済みの実測データは上記リンクの `results/20261103/raw.tar.gz` から取得できる。

## RTX 3060：GPU 常駐 Opt

こちらは Lanczos PhysCal ではなく、半充填 Hubbard 鎖 `L=128` の変分最適化を計測している。320 walker、20 SR ステップ、FP64、seed 79、walker ごとにウォームアップ 128 提案・サンプリング間隔 128 提案、8 QP 面。GPU 1（RTX 3060 12 GiB）を用い、ホスト／BLAS は 1 スレッド。各公開 API のパース、準備、初期化、全ステップ、最終データ転送を含むウォーム実行 5 回の中央値。プロセス起動と Julia の初回 JIT は含まない。Rust の状態破棄は含み、Julia の明示的 GC と診断用配置転送は計時外。

| RTX 3060 | 中央値 |
|---|---:|
| Julia GPU | 5.1455 秒 |
| Rust GPU | 4.8731 秒 |
| C | GPU 版なし |

Julia・Rust は RTX 3060 で動作した。初回実行は Julia 54.3784 秒、Rust 15.3669 秒。使用した C 実行ファイルは CPU 版。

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

## CPU ベンチマークの再現方法（初回記録）

以下は初回の C・Julia・Rust 計測手順。更新後 Julia と Rust のみを再測定する場合は、上の「更新後 Julia・Rust の再現コマンド」を使う。

Linux x86_64 の開発環境、Julia 1.13.1、`uv`、Docker とリポジトリの Dev Container イメージが必要。参考： [開発コンテナ](https://github.com/AtelierArith/mvmc-rs/blob/main/docs/DEV_CONTAINER.md)、[従来の CPU 計測](https://github.com/AtelierArith/mvmc-rs/blob/main/benchmark/cpu_round/README.md)。計測対象と同一の commit を checkout し、他のビルドや計測を同時実行しない。以下の `/tmp` と `target/bench` は新しい出力先を使うこと。

まず Rust release と、変更していない C を用意する。`IMAGE` は手元の mvmc-rs Dev Container イメージ名に合わせる。

```bash
cargo build --release -p mvmc-cli
export IMAGE=vsc-mvmc-rs-741feed754ed4827a429135e5fcc0e7623f1f847d228698b066da094a8819e32-uid:latest
docker run --rm --entrypoint bash -v "$PWD:/workspace/mvmc-rs" -v /tmp:/host-tmp \
  -w /workspace/mvmc-rs "$IMAGE" -lc \
  'test ! -e /host-tmp/mvmc-576-c-reference && bash c_toolbox/physcal_native/build.sh /host-tmp/mvmc-576-c-reference'
mkdir -p /tmp/claude-1000 target/bench/lanczos-interall-20261101
```

C と Rust は既存 `scripts/bench_cpu_round.py` のランナーを使い、下の追加ドライバーで `InterAll` の 2 入力と出力保存を加える。各試行の wall time、C 互換タイマー、前後のホスト load を記録する。GPU の計測や他の CPU 計測と重ねない。

```bash
cat > /tmp/mvmc-576-benchmark.py <<'PY'
from pathlib import Path
import os
import sys
import shutil

sys.path.insert(0, str(Path.cwd() / 'scripts'))
import bench_cpu_round as bench

base = Path.cwd() / 'tests/fixtures/native_c_lanczos_576'
threads = int(os.environ['MVMC_BENCH_THREADS'])
results = Path.cwd() / 'target/bench/lanczos-interall-20261101' / f'{threads}threads'
results.mkdir(parents=True, exist_ok=True)
for mode in (1, 2):
    bench.WORKLOADS[f'phys_interall_lanczos{mode}'] = (
        base / f'interall_real{mode}' / 'inputs',
        bench.phys({'NVMCSample': '20000', 'NDataQtySmp': '20'}),
        [], '../zqp_opt.dat')

rust_original, c_original = bench.run_rust, bench.run_c
counts = {}
def save_outputs(kind, destination):
    key = (destination.name, kind)
    counts[key] = counts.get(key, 0) + 1
    outputs = sorted((destination / 'output').glob('zvo_ls_qqqq_*.dat'))
    if len(outputs) != 20 or any(not p.read_text().strip() for p in outputs):
        raise RuntimeError(f'{kind} {destination.name}: incomplete Lanczos outputs')
    out = results / 'outputs' / destination.name / f'{kind}-{counts[key] - 1}'
    out.parent.mkdir(parents=True, exist_ok=True)
    shutil.copytree(destination / 'output', out)

def run_rust(binary, dest, flags, para, inner, env):
    result = rust_original(binary, dest, flags, para, inner, env)
    save_outputs('rust', dest)
    return result

def run_c(c_dir, image, dest, flags, para, workers):
    result = c_original(c_dir, image, dest, flags, para, workers)
    save_outputs('c', dest)
    return result

bench.run_rust, bench.run_c = run_rust, run_c
sys.argv = ['bench_cpu_round.py', '--c-dir', '/tmp/mvmc-576-c-reference',
            '--image', os.environ['IMAGE'], '--reps', '3', '--inner', str(threads),
            '--workloads', 'phys_lanczos,phys_interall_lanczos1,phys_interall_lanczos2',
            '--tag', 'main-5f5a490e', '--out', str(results / 'rust-c.csv')]
bench.main()
PY
for n in 1 4 8 16; do
  MVMC_BENCH_THREADS=$n MVMC_RS_SR_BACKEND=c-order MVMC_RS_MEASURE_PF_BACKEND=c-order \
    OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 BLIS_NUM_THREADS=1 \
    uv run --no-project python /tmp/mvmc-576-benchmark.py
done
```

Julia の同一入力を準備する。固定パラメータや定義ファイルをコピーし、上記 C／Rust と同じサンプル数に設定する。

```bash
RESULTS="$PWD/target/bench/lanczos-interall-20261101"
for name in phys_lanczos phys_interall_lanczos1 phys_interall_lanczos2; do mkdir -p "$RESULTS/julia-inputs/$name"; done
cp -a tests/fixtures/physcal_181/hubbard_all_terms_lanczos1/inputs/. "$RESULTS/julia-inputs/phys_lanczos/"
cp tests/fixtures/physcal_181/hubbard_all_terms_lanczos1/zqp_opt.dat "$RESULTS/julia-inputs/phys_lanczos/"
for mode in 1 2; do
  cp -a "tests/fixtures/native_c_lanczos_576/interall_real${mode}/inputs/." "$RESULTS/julia-inputs/phys_interall_lanczos${mode}/"
  cp "tests/fixtures/native_c_lanczos_576/interall_real${mode}/zqp_opt.dat" "$RESULTS/julia-inputs/phys_interall_lanczos${mode}/"
done
for name in phys_lanczos phys_interall_lanczos1 phys_interall_lanczos2; do
  sed -i -E 's/^NVMCSample[[:space:]]+.*/NVMCSample 20000/; s/^NDataQtySmp[[:space:]]+.*/NDataQtySmp 20/' "$RESULTS/julia-inputs/$name/modpara.def"
done
cat > "$RESULTS/julia_physcal.jl" <<'JULIA'
using MVMCOptimizers, LinearAlgebra
BLAS.set_num_threads(1)
input = abspath(ARGS[1])
output = abspath(ARGS[2])
println("Julia=",VERSION," threads=",Threads.nthreads()," BLAS=",BLAS.get_config()," BLAS_threads=",BLAS.get_num_threads())
for rep in 0:3
    dest = joinpath(output,"julia-$(rep)")
    @assert !ispath(dest)
    mkpath(dest)
    GC.gc()
    start = time_ns()
    result = MVMCOptimizers.run_phys_cal_from_namelist(joinpath(input,"namelist.def"); opt_para=joinpath(input,"zqp_opt.dat"),mode=:real,output_dir=dest)
    seconds=(time_ns()-start)/1e9
    @assert result.status == 0
    files=filter(name->startswith(name,"zvo_ls_qqqq_"),readdir(dest))
    @assert length(files)==20 && all(name -> !isempty(strip(read(joinpath(dest,name),String))),files)
    println("BENCH rep=",rep," seconds=",seconds)
    flush(stdout)
end
JULIA
for n in 1 4 8 16; do
  for name in phys_lanczos phys_interall_lanczos1 phys_interall_lanczos2; do
    out="$RESULTS/${n}threads/outputs/$name"
    mkdir -p "$out"
    JULIA_NUM_THREADS=$n JULIA_MVMC_INNER_THREADS=1 JULIA_MVMC_PFAPACK_THREADS=1 \
      OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 MVMC_C_TIMER=1 \
      julia +1.13.1 --project=extern/Julia-mVMC --startup-file=no --threads=$n \
      "$RESULTS/julia_physcal.jl" "$RESULTS/julia-inputs/$name" "$out"
  done
done
```

Julia の時刻は同一プロセス内の公開 API 呼び出しで測り、最初の呼び出しをウォームアップとして捨てる。Rust の wall time は CLI 起動を含み、C はコンテナ内で `mpirun` を起動してからの wall time を測る。計時範囲が完全に同じではない点に注意する。

### 初回記録のスレッド動作観測

4 スレッドを指定した `phys_lanczos` と `phys_interall_lanczos1` では、Rust プロセスに 5 本（呼び出し側とワーカー）の OS スレッドが存在したが、観測時のプロセス CPU 使用率はおよそ 100% だった。この小さな入力では設定だけでは 4 コアの並列実行を確認できていない。C の対応する実行は 5 本の OS スレッド、約 395～398% の CPU 使用率を観測した。これは実行中の `ps` の時点観測で、全時間帯の詳細なプロファイルではない。詳細は各条件の測定ログを参照。

16 スレッド指定の従来 Lanczos 入力では、C プロセスの実行中に約 1,594% の CPU 使用率、Rust の実行中に約 100% を観測した。いずれも `ps` の一時点の観測であり、全区間の平均やすべてのカーネルの並列性を表すものではない。

### 初回記録の CPU 出力確認

1 スレッドの最初の実測について、20 出力単位分の `zvo_ls_*` を C と Rust で読み取り、ファイル数・行数・列数と有限性を確認した。最大絶対差は従来 Lanczos モード 1 が `1.18e-12`、`InterAll` モード 1・2 がそれぞれ `1.99e-13`。比較した出力値の桁・スケールに依存する観測値であり、全試行・全スレッドの検証を意味しない。

8 スレッド指定の従来入力のウォームアップでも、C は OS スレッド 9 本・CPU 使用率約 795%、Rust は OS スレッド 9 本・約 101% を観測した。観測時点に限った結果であり、全カーネルの実行状況を示すものではない。

## CPU・GPU 共通入力：Hubbard L=128 最適化

上記 GPU 計測と同じ定義ファイルを使い、半充填 Hubbard 鎖 L=128、seed 79、20 最適化ステップ、各ステップ 320 サンプルの CPU 計測を追加する。C・Julia・Rust を各 1・4・8・16 スレッド、ウォームアップ 1 回と計測 3 回で順次測定した。

| CPU スレッド数 | C | Julia | Rust |
|---:|---:|---:|---:|
| 1 | 92.316 秒 | 75.519 秒 | 81.596 秒 |
| 4 | 30.196 秒 | 62.933 秒 | 54.937 秒 |
| 8 | 19.537 秒 | 59.006 秒 | 48.010 秒 |
| 16 | 21.485 秒 | 62.500 秒 | 48.652 秒 |

| RTX 3060 | 中央値 |
|---|---:|
| Julia GPU | 5.1455 秒 |
| Rust GPU | 4.8731 秒 |
| C | GPU 版なし |

CPU は 3 回、GPU は 5 回のウォーム実行の中央値。GPU のホスト側は 1 スレッド。

共通入力の 8 スレッド実行中の `ps` 時点観測では、C は約 784%、Rust は約 305% の CPU 使用率だった。どちらも複数コアを使用したが、全区間の平均ではない。Julia も 8 スレッド指定で約 260% の CPU 使用率を観測した。

途中確認：1 スレッドのウォームアップと本計測 3 回で C・Rust ともに 20 ステップ分の有限な出力を生成した。対応する各ステップのエネルギーの最大絶対差は `8.40e-12`。4 スレッドの同じ 4 回も各 20 ステップの有限な出力を生成し、対応エネルギーの最大絶対差は `1.69e-11`。8 スレッドでも同じ 4 回の各 20 ステップを確認し、最大絶対差は `1.92e-11`。16 スレッドでも同様に確認し、最大絶対差は `1.11e-11`。Julia の 1 スレッドの 4 回も各 20 ステップ分の有限な出力を生成し、Rust とのエネルギーの最大絶対差は `7.65e-12`。Julia の 4 スレッドでも同様に確認し、Rust との最大絶対差は `8.99e-12`。Julia の 8 スレッドでも同様に確認し、Rust との最大絶対差は `6.85e-12`。Julia の 16 スレッドでも同様に確認し、Rust との最大絶対差は `5.23e-12`。

時間の範囲：Rust は CLI プロセス起動から終了まで、C はコンテナ内での `mpirun` 起動から終了まで（Docker 起動は除外）、Julia は同一プロセス内の公開 API 呼び出し（プロセス起動と最初の JIT は除外）。各値は処理範囲が完全には同じではない。

**比較の限界**：同じ物理モデル、入力ファイルおよびステップ数を使うが、CPU は SFMT の単一連続 Markov 連鎖からサンプルを取得し、GPU は XORWOW を用いる 320 個の独立 walker を並列実行する。乱数、提案とウォームアップの回数、処理構成が異なるため、CPU と GPU の時間比を同一計算量の加速率として扱うことはできない。GPU の結果と計測範囲は上記の表を参照。C の GPU 版は今回の対象にない。

### 共通入力の CPU 計測を再現

前述の CPU 計測の準備で Rust と C をビルドした後、リポジトリルートで次を実行する。出力先が既存の場合は消さずに別の新しい作業ディレクトリを指定すること。Julia の project はリポジトリ同梱の 1.13 用 Manifest を使用する。C と Rust はウォームアップ 1 回・計測 3 回を交互に実行し、Julia は 1 回のプロセス内でウォームアップ 1 回・計測 3 回を実行する。すべてのベンチマークを逐次実行する。

```bash
mkdir -p target/bench/lanczos-interall-20261101/gpu-input
cp -a benchmark/hubbard_chain/inputs/hubbard_chain_L128/. target/bench/lanczos-interall-20261101/gpu-input/
cp benchmark/host_gpu_comparison/results/L128-opt-20261012/{modpara.def,namelist.def} target/bench/lanczos-interall-20261101/gpu-input/
cat > target/bench/lanczos-interall-20261101/common-opt.py <<'PY'
from pathlib import Path
import os,sys,shutil
sys.path.insert(0,str(Path.cwd()/'scripts'))
import bench_cpu_round as b
threads=int(os.environ['MVMC_BENCH_THREADS']); root=Path.cwd()
results=root/'target/bench/lanczos-interall-20261101'/'common-opt'/f'{threads}threads'
results.mkdir(parents=True,exist_ok=True)
b.WORKLOADS['common_hubbard_l128']=(root/'target/bench/lanczos-interall-20261101/gpu-input',{'NVMCCalMode':'0','NLanczosMode':'0'},[],None)
r0,c0=b.run_rust,b.run_c
counts={}
def save(kind,dest):
    counts[kind]=counts.get(kind,0)+1
    files=list((dest/'output').glob('zvo_out*.dat'))
    if not files or not any(f.read_text().strip() for f in files):
        raise RuntimeError(f'{kind}: missing optimization output')
    target=results/'outputs'/f'{kind}-{counts[kind]-1}'
    target.parent.mkdir(parents=True,exist_ok=True)
    shutil.copytree(dest/'output',target)
def run_rust(binary,dest,flags,para,inner,env):
    value=r0(binary,dest,flags,para,inner,env);save('rust',dest);return value
def run_c(c_dir,image,dest,flags,para,workers):
    value=c0(c_dir,image,dest,flags,para,workers);save('c',dest);return value
b.run_rust,b.run_c=run_rust,run_c
sys.argv=['bench_cpu_round.py','--c-dir','/tmp/mvmc-576-c-reference','--image',os.environ['IMAGE'],'--reps','3','--inner',str(threads),'--workloads','common_hubbard_l128','--tag','main-5f5a490e','--out',str(results/'rust-c.csv')]
b.main()
PY
cat > target/bench/lanczos-interall-20261101/common_opt.jl <<'JL'
using MVMCOptimizers, LinearAlgebra
BLAS.set_num_threads(1)
input=abspath(ARGS[1]); out=abspath(ARGS[2]); mkpath(out)
println("Julia=",VERSION," threads=",Threads.nthreads()," BLAS=",BLAS.get_config()," BLAS_threads=",BLAS.get_num_threads())
for rep in 0:3
    dest=joinpath(out,"julia-$(rep)"); @assert !ispath(dest); mkpath(dest)
    GC.gc(); start=time_ns()
    result=MVMCOptimizers.run_para_opt_from_namelist(joinpath(input,"namelist.def");nsteps=20,nsmp=1,mode=:real,seed=79,output_dir=dest)
    seconds=(time_ns()-start)/1e9
    @assert result.status==0 && isfinite(result.final_energy_per_site)
    println("BENCH rep=",rep," seconds=",seconds," energy_per_site=",result.final_energy_per_site);flush(stdout)
end
JL
for n in 1 4 8 16; do
  MVMC_BENCH_THREADS="$n" MVMC_RS_SR_BACKEND=c-order MVMC_RS_MEASURE_PF_BACKEND=c-order \
    OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 BLIS_NUM_THREADS=1 \
    uv run --no-project python target/bench/lanczos-interall-20261101/common-opt.py
done
for n in 1 4 8 16; do
  out="$PWD/target/bench/lanczos-interall-20261101/common-opt/${n}threads/outputs"
  JULIA_NUM_THREADS="$n" JULIA_MVMC_INNER_THREADS=1 JULIA_MVMC_PFAPACK_THREADS=1 \
    OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 MVMC_C_TIMER=1 \
    julia +1.13.1 --project=extern/Julia-mVMC --startup-file=no --threads="$n" \
    target/bench/lanczos-interall-20261101/common_opt.jl \
    target/bench/lanczos-interall-20261101/gpu-input "$out"
done
```


<a id="physcal-l128-20261102"></a>

## CPU・RTX 3060 共通入力 PhysCal ベンチマーク（2026-11-02）

### 実行結果（2026-11-02 の記録）

ウォームアップ後の 3 回の中央値。

| CPU スレッド数 | C | Julia | Rust |
|---:|---:|---:|---:|
| 1 | 6.219 秒 | 4.278 秒 | 4.679 秒 |
| 4 | 2.352 秒 | 4.711 秒 | 3.999 秒 |
| 8 | 1.639 秒 | 3.714 秒 | 3.273 秒 |
| 16 | 1.649 秒 | 3.835 秒 | 2.966 秒 |

| RTX 3060 | 中央値 |
|---|---:|
| Julia GPU | 0.731 秒 |
| Rust GPU | 5.809 秒 |
| C | GPU 版なし |

<a id="physcal-l128-20261103"></a>

### 2026-11-03：Rust GPU PhysCal の再測定と起動時間の改善

同じ L=128 定義・固定パラメータで、Rust の単一 SFMT 連鎖による PhysCal を再測定した。各条件はウォームアップ 1 回＋本計測 3 回。以下は CLI の起動・CUDA 準備・PhysCal・ファイル出力・終了を含む中央値で、Docker 起動は含まない。

| RTX 3060：Rust CLI の条件 | 中央値 |
|---|---:|
| 改善前 | 5.866 秒 |
| 改善後・PTX キャッシュ無効 | 5.860 秒 |
| 改善後・毎回空の PTX キャッシュ | 5.846 秒 |
| 改善後・PTX キャッシュ再利用 | 2.852 秒 |

NVRTC コンパイルにサンプラーで約 1.594 秒、測定カーネルで約 1.456 秒かかっていた。同じソース・コンパイル条件・NVRTC 情報を照合して生成済み PTX を再利用することで、同じ実行契約の起動込み時間が約 2.05 倍改善した。空キャッシュは mvmc の PTX 保存先が空という意味で、OS・CUDA ドライバーのキャッシュは消去していない。これはカーネル演算自体の高速化ではない。

#### ウォーム済みの公開 API：ファイル出力を除外

| CPU スレッド数 | Rust CPU |
|---:|---:|
| 1 | 4.254 秒 |
| 4 | 3.004 秒 |
| 8 | 2.264 秒 |
| 16 | 1.803 秒 |

| RTX 3060 | 中央値 |
|---|---:|
| Julia GPU API | 0.735 秒 |
| Rust GPU API | 2.563 秒 |
| C | GPU 版なし |

Rust は `prepare_phys_cal_from_namelist` と出力先なしの `vmc_phys_cal`、Julia は同期を挟んだ公開 GPU API を測定した。入力・固定パラメータの読み込みから観測量を返すまでを含み、初回・プロセス起動は除外した。Julia の配列保存も計時後に行った。Rust のファイル出力あり API は別の逐次計測で 2.515 秒だったが、周波数やホスト負荷は固定していないため、両者の差をファイル出力の費用とは解釈しない。

**実行する仕事の違いは残る。** Rust は単一 SFMT 連鎖・41,088 提案・320 保存サンプル、Julia は XORWOW の 320 walker・81,920 提案。計時範囲を近づけても、表の比は同じカーネルの加速率ではない。C・Julia・Rust の CPU 比較は既存の CPU 表とその計時範囲を参照。

#### GPU 内部の診断

速度測定とは別に Nsight Systems で追跡した。カーネル起動 72,110 回、H2D 44,295 回・11,614,480 バイト、D2H 41,944 回・3,199,160 バイト、イベント同期 41,205 回、ストリーム同期 721 回を記録した。データ量より細かな往復と同期が多い。提案・更新カーネルは各 8 ブロックで、GPU の 28 SM に対して独立な仕事が限られている。最初から最後のカーネルまでの区間での実行区間の割合は約 52.5%だが、SM 占有率ではない。

主な GPU 演算時間は採用済み移動の更新約 0.708 秒、サンプリング中の Pfaffian 再構築約 0.318 秒、測定のバッチ Pfaffian 約 0.284 秒、提案約 0.273 秒だった。API 時間・GPU 時間は重なるため合算できない。診断による負荷もあり、この実行時間を上の性能表に混ぜていない。逆行列全体の CPU への転送は 0 バイトで、GPU Green 計算は既に使われている。

#### 数値と乱数の確認

CPU/GPU 各 4 回で完全な SFMT 状態、206,174 語の消費、41,088 件の採否判断、保存配置とカウンターが一致した。33 組の保存出力を形状・整数添字・有限性と明示的誤差境界で照合し、最大絶対差は約 `3.64e-12` だった。

Julia の平均エネルギー `116.29136644085115` と Rust CPU の `116.54573126779692` の違いについて、初期化だけを取り出した検証では最初の乱数語から異なり、初期配置の先頭サイトも 1 と 75 で異なった。さらに同じ CPU 配置を Julia GPU に与えたゼロホップ検証では、エネルギー差約 `2.33e-12`、1 体・2 体 Green の最大差約 `2.56e-13` で一致した。異なる軌跡の平均値を単にノイズとして扱った検証ではない。初期化検証の変更条件、参照と限界はレポートに記載した。

[全条件・再現コマンド・ソースと環境・生データ](https://github.com/AtelierArith/mvmc-rs/tree/main/benchmark/gpu_physcal_l128)、[PR #627](https://github.com/AtelierArith/mvmc-rs/pull/627)。Rust の最終実装・プローブは `e760ad79c08efb9e8342409a6d12b2f67935bc69`、Julia は `22bc829d3607e4aff860d5b0d1244932fac585fe`、Julia 1.13.1。Rust の NVRTC 12.8 と Julia の CUDA runtime 13.4.0 など、CUDA ライブラリ構成も分けて記録している。これらの RTX 3060 の結果で、別 Issue の A100 における統合ステージ受入条件を完了したとは扱わない。

### 対象と条件（2026-11-02 の記録）

半充填 Hubbard 鎖 L=128、通常実数軌道、固定パラメータ PhysCal（`NVMCCalMode=1`、`NLanczosMode=0`）の公開実行経路を測定。定義ファイルと固定パラメータファイルは全実行で共通。`NVMCSample=320`、`NDataQtySmp=1`、`NVMCWarmUp=1`、`NVMCInterval=1`、seed 79、8 QP 面、BLAS 1 スレッド。ウォームアップ 1 回、計測 3 回を逐次実行し、表は中央値。固定ファイルの SHA-256 は `9130219b4af78438bee2f30171833e7a8f86a01ff11e23276af439652230fd90`（[保存ファイル](PhysCal-L128-fixed-parameters-20261102)）。このファイルは Rust の同入力 Opt を 2 ステップ・出力窓 2 で実行して作成した。

Linux x86_64、Xeon E5-2699 v3、NVIDIA GeForce RTX 3060 12 GiB（物理 GPU 1）、NVIDIA driver 580.178.04、Rust 1.99.0、Julia 1.13.1、Julia BLAS `libopenblas64_`、CPU の C は mVMC 1.3.0。Rust main `5f5a490e3f4a4b77149b147f684ed2bbae252d77`、Julia `22bc829d3607e4aff860d5b0d1244932fac585fe`、C `d73d06bd529d3b2573f38eb5817c4a5f52971006`。

**計時の範囲**：C は Docker 起動・`mpirun`・PhysCal・終了を含む wall time、Rust CPU/GPU は CLI 起動から終了までの wall time、Julia CPU/GPU は同一プロセス内の公開 API 呼び出しで初回 JIT と事前 `GC.gc()` を除外。Julia GPU は呼び出し前後に CUDA 同期を行う。Rust GPU の内部 `All` タイマーの中央値は 2.547 秒。GPU API は配列を返し、CPU はファイルを出力する。タイミング範囲も異なるため、表の比を同一処理の厳密な加速率とは扱わない。

**サンプリング**：C・Julia CPU・Rust CPU/GPU は SFMT による単一連鎖から 320 サンプルを保持し、設定から導かれる提案回数は `(1+320)×128=41,088`。Julia GPU は XORWOW の 320 独立 walker、それぞれウォームアップ 128 回と間隔 128 回で `320×(128+128)=81,920` 提案。これは設定に基づく回数であり、有効な移動数・受理数や有効サンプル数ではない。乱数・経路・提案回数が異なるため、Julia GPU と CPU の軌跡は一致しない。

**出力確認**：各スレッドの CPU 各実装と Rust GPU の本計測 1 回目について、Rust CPU 1 スレッドを基準にエネルギー、分散、1 体・2 体 Green の 4 ファイル、各 11,544 数値の形状と有限性を確認。最大絶対差は C `3.64e-12`、Julia CPU `4.24e-14`、Rust GPU `3.64e-12`。全出力・全反復の厳密検証ではない。Julia GPU のエネルギーは `116.29136644085115`、CPU 1 スレッドの Rust は `116.54573126779692`（差約 `0.25436`）。GPU 側の Green 値の有限性は確認したが、異なるサンプリング経路のため CPU との軌跡・数値の一致は検証していない。この差の最初の分岐を特定した比較でもない。

**スレッド観測**：16 スレッド指定時に、C は約 1491%、Rust は約 813% の CPU 使用率を `ps` で観測。Julia の 4 スレッド指定では約 127% を観測した。いずれも一時点の値で、全区間の平均ではない。

### 再現コマンド

以下は Linux と Docker、`uv`、Juliaup の Julia 1.13.1、RTX 3060 と CUDA 対応環境を前提とする。Julia GPU project は `extern/Julia-mVMC/test/gpu` の lock を使う。`IMAGE` を手元の Dev Container イメージ名に合わせる。`CUDA_VISIBLE_DEVICES=1`、CUDA ライブラリと Julia artifact のパスは測定機の値であるため、別環境では次の Python ドライバーの該当箇所を調整する。出力先 `target/bench/physcal-common-rtx3060-20261102` と `/tmp/mvmc-576-c-reference` は新規に用意する。長時間の他ジョブと並行させない。

```bash
git clone https://github.com/AtelierArith/mvmc-rs.git
cd mvmc-rs
git checkout 5f5a490e3f4a4b77149b147f684ed2bbae252d77
git submodule update --init --recursive extern/Julia-mVMC extern/mVMC-1.3.0
cargo build --release --locked -p mvmc-cli
cargo build --release --locked --manifest-path gpu/mvmc-gpu-cuda/Cargo.toml --bin mvmc-cuda
julia +1.13.1 --startup-file=no --project=extern/Julia-mVMC -e 'using Pkg; Pkg.instantiate(); Pkg.build("PfaPack"); Pkg.build("SFMT")'
julia +1.13.1 --startup-file=no --project=extern/Julia-mVMC/test/gpu -e 'using Pkg; Pkg.instantiate(); Pkg.build("PfaPack"); Pkg.build("SFMT")'
export IMAGE=vsc-mvmc-rs-741feed754ed4827a429135e5fcc0e7623f1f847d228698b066da094a8819e32-uid:latest
docker run --rm --entrypoint bash -v "$PWD:/workspace/mvmc-rs" -v /tmp:/host-tmp \
  -w /workspace/mvmc-rs "$IMAGE" -lc \
  'test ! -e /host-tmp/mvmc-576-c-reference && bash c_toolbox/physcal_native/build.sh /host-tmp/mvmc-576-c-reference'
export MVMC_BENCH_IMAGE="$IMAGE"
B=target/bench/physcal-common-rtx3060-20261102
test ! -e "$B"
mkdir -p "$B/input"
cp -a benchmark/hubbard_chain/inputs/hubbard_chain_L128/. "$B/input/"
cp benchmark/host_gpu_comparison/results/L128-opt-20261012/{modpara.def,namelist.def} "$B/input/"
sed -i -E 's/^NVMCCalMode[[:space:]]+.*/NVMCCalMode 1/; s/^NLanczosMode[[:space:]]+.*/NLanczosMode 0/; s/^NVMCSample[[:space:]]+.*/NVMCSample 320/; s/^NDataQtySmp[[:space:]]+.*/NDataQtySmp 1/' "$B/input/modpara.def"
curl -fsSL https://raw.githubusercontent.com/wiki/AtelierArith/mvmc-rs/PhysCal-L128-fixed-parameters-20261102.md \
  | awk '/^```base64$/{f=1;next} /^```$/{f=0} f{print}' | base64 -d | gzip -d > "$B/input/zqp_opt.dat"
printf '%s  %s\n' 9130219b4af78438bee2f30171833e7a8f86a01ff11e23276af439652230fd90 "$B/input/zqp_opt.dat" | sha256sum -c -
cat > "$B/julia-runner.jl" <<'JULIA'
using MVMCOptimizers, LinearAlgebra, Statistics, SHA
const CPU=MVMCOptimizers
BLAS.set_num_threads(1)
mode,input,output=ARGS
mkpath(output)
namelist=joinpath(input,"namelist.def"); checkpoint=joinpath(input,"zqp_opt.dat")
println("mode=",mode," Julia=",VERSION," threads=",Threads.nthreads()," BLAS=",BLAS.get_config()," parameter_sha256=",bytes2hex(sha256(read(checkpoint))))
if mode == "gpu"
    @eval using CUDA
    CUDA.device!(0); CUDA.allowscalar(false)
    println("GPU=",CUDA.name(CUDA.device()))
end
for rep in 0:3
    GC.gc()
    mode == "gpu" && CUDA.synchronize()
    start=time_ns()
    if mode == "cpu"
        dest=joinpath(output,"julia-$(rep)"); @assert !ispath(dest); mkpath(dest)
        result=CPU.run_phys_cal_from_namelist(namelist;opt_para=checkpoint,mode=:real,seed=79,output_dir=dest)
        seconds=(time_ns()-start)/1e9
        @assert result.status == 0
        energy=parse(Float64,first(split(read(joinpath(dest,"zvo_out_001.dat"),String))))
    else
        result=CPU.run_gpu_phys_cal_from_namelist(namelist;opt_para=checkpoint,nsamples=1,walkers=320,device=0,seed=79,warmup=128,interval=128)
        CUDA.synchronize()
        seconds=(time_ns()-start)/1e9
        @assert result.status == 0 && all(isfinite,result.green_one) && all(isfinite,result.green_two) && all(isfinite,result.green_two_ex)
        energy=result.energy
    end
    @assert isfinite(energy)
    println("BENCH rep=",rep," seconds=",seconds," energy=",energy); flush(stdout)
end
JULIA
cat > "$B/benchmark.py" <<'PY'
from pathlib import Path
import hashlib, json, os, shutil, statistics, subprocess, time
root=Path.cwd(); base=root/'target/bench/physcal-common-rtx3060-20261102'; inp=base/'input'; result=base/'results'; result.mkdir(exist_ok=True)
image=os.environ.get('MVMC_BENCH_IMAGE','vsc-mvmc-rs-741feed754ed4827a429135e5fcc0e7623f1f847d228698b066da094a8819e32-uid:latest')
c_ref=Path(os.environ.get('MVMC_BENCH_C_REF','/tmp/mvmc-576-c-reference')).resolve()
cp=inp/'zqp_opt.dat'; expected=hashlib.sha256(cp.read_bytes()).hexdigest(); print('checkpoint_sha256',expected,flush=True)
assert expected == '9130219b4af78438bee2f30171833e7a8f86a01ff11e23276af439652230fd90'
env=dict(os.environ,OPENBLAS_NUM_THREADS='1',OMP_NUM_THREADS='1',MKL_NUM_THREADS='1',BLIS_NUM_THREADS='1',MVMC_C_TIMER='1',MVMC_RS_SR_BACKEND='c-order',MVMC_RS_MEASURE_PF_BACKEND='c-order')
rows=[]
def save(): (result/'timings.json').write_text(json.dumps(rows,indent=2)+'\n')
def cli(kind,n,rep):
    dest=result/f'{kind}-{n}-{rep}'; dest.mkdir()
    if kind=='c':
        work=dest/'input'; shutil.copytree(inp,work)
        cmd=['docker','run','--rm','-u',f'{os.getuid()}:{os.getgid()}','-e',f'OMP_NUM_THREADS={n}','-e','OPENBLAS_NUM_THREADS=1','-e','MVMC_C_TIMER=1','-v',f'{work}:/work','-v',f'{c_ref}:/c:ro',image,'bash','-lc','cd /work && /opt/mpich/bin/mpirun -np 1 /c/build/src/mVMC/vmc.out namelist.def zqp_opt.dat']
        output=work/'output'
        runenv=env
    else:
        output=dest/'output'; binary=root/('gpu/mvmc-gpu-cuda/target/release/mvmc-cuda' if kind=='rust-gpu' else 'target/release/mvmc')
        cmd=[str(binary),str(inp/'namelist.def'),'--physcal',str(cp),'--out-dir',str(output)]
        runenv=dict(env,MVMC_RS_INNER_THREADS=str(n))
        if kind=='rust-gpu':
            runenv.update(CUDA_VISIBLE_DEVICES='1',MVMC_RS_SAMPLER_BACKEND='cuda',MVMC_RS_MEASURE_BACKEND='cuda',MVMC_RS_MEASURE_PF_BACKEND='cuda',MVMC_RS_SR_BACKEND='cuda')
            runenv['LD_LIBRARY_PATH']='/home/terasaki/.julia/artifacts/369f5472daa95aec77a8de76aa620f1b8f13293f/lib:/home/terasaki/.julia/artifacts/6b0fef1d16bb8733a19f60c6efec768f99e5f90d/lib:'+runenv.get('LD_LIBRARY_PATH','')
    start=time.perf_counter()
    with (dest/'run.log').open('w') as log: subprocess.run(cmd,env=runenv,stdout=log,stderr=subprocess.STDOUT,check=True)
    elapsed=time.perf_counter()-start
    if not list(output.glob('zvo_out*.dat')): raise RuntimeError(f'{kind} did not write PhysCal output: {dest}')
    if hashlib.sha256(cp.read_bytes()).hexdigest()!=expected: raise RuntimeError('checkpoint changed')
    rows.append(dict(kind=kind,threads=n,rep=rep,seconds=elapsed)); save()
    print(kind,'threads',n,'rep',rep,'seconds',elapsed,flush=True)
def julia(kind,n):
    dest=result/f'julia-{kind}-{n}'; dest.mkdir()
    e=dict(env,JULIA_NUM_THREADS=str(n),JULIA_NUM_GC_THREADS='1',JULIA_MVMC_INNER_THREADS='1',JULIA_MVMC_PFAPACK_THREADS='1')
    project=root/'extern/Julia-mVMC'
    if kind=='gpu':
        project=project/'test/gpu'; e['CUDA_VISIBLE_DEVICES']='1'
        e['LD_LIBRARY_PATH']='/home/terasaki/.julia/artifacts/369f5472daa95aec77a8de76aa620f1b8f13293f/lib:/home/terasaki/.julia/artifacts/6b0fef1d16bb8733a19f60c6efec768f99e5f90d/lib:'+e.get('LD_LIBRARY_PATH','')
    cmd=['julia','+1.13.1',f'--project={project}','--startup-file=no',f'--threads={n}',str(base/'julia-runner.jl'),kind,str(inp),str(dest)]
    print('starting julia',kind,n,flush=True)
    with (dest/'run.log').open('w') as log: subprocess.run(cmd,env=e,stdout=log,stderr=subprocess.STDOUT,check=True)
    print('finished julia',kind,n,flush=True)
for n in (1,4,8,16):
    for rep in range(4):
        for kind in (('rust','c') if rep%2==0 else ('c','rust')): cli(kind,n,rep)
    julia('cpu',n)
for rep in range(4): cli('rust-gpu',1,rep)
julia('gpu',1)
print('DONE',flush=True)
PY
uv run --no-project python "$B/benchmark.py" 2>&1 | tee "$B/benchmark.log"
```

`results/timings.json` に C・Rust の各反復、`results/julia-*/run.log` に Julia の各反復と固定パラメータハッシュ、各出力ディレクトリに観測量と C 互換タイマーが残る。`rep=0` はウォームアップで中央値には含めない。

### 本計測の生値と識別子

各セルはウォームアップ後の 3 回を秒で列挙する。

| 実装 | スレッド | 1 回目 | 2 回目 | 3 回目 |
|---|---:|---:|---:|---:|
| C CPU | 1 | 6.195456 秒 | 6.264043 秒 | 6.219267 秒 |
| Julia CPU | 1 | 4.277520 秒 | 4.288420 秒 | 4.267324 秒 |
| Rust CPU | 1 | 4.678763 秒 | 4.734885 秒 | 4.554323 秒 |
| C CPU | 4 | 2.351837 秒 | 2.390945 秒 | 2.320901 秒 |
| Julia CPU | 4 | 4.669992 秒 | 4.711344 秒 | 4.775352 秒 |
| Rust CPU | 4 | 3.999055 秒 | 4.091640 秒 | 3.985245 秒 |
| C CPU | 8 | 1.639015 秒 | 1.694496 秒 | 1.630202 秒 |
| Julia CPU | 8 | 3.714463 秒 | 3.728875 秒 | 3.709122 秒 |
| Rust CPU | 8 | 3.272624 秒 | 3.322435 秒 | 3.144327 秒 |
| C CPU | 16 | 1.648810 秒 | 1.718434 秒 | 1.622732 秒 |
| Julia CPU | 16 | 3.775740 秒 | 3.834693 秒 | 3.890001 秒 |
| Rust CPU | 16 | 2.965612 秒 | 2.852701 秒 | 3.016029 秒 |
| Julia GPU | ホスト 1 | 0.731257 秒 | 0.728749 秒 | 0.733099 秒 |
| Rust GPU | ホスト 1 | 5.772491 秒 | 5.808846 秒 | 5.978731 秒 |

`namelist.def` SHA-256 `8c12fb80972128ac0921a15f957a7bc00b38ac9cc6cf0d3e0e0dd6d9efdbab00`、`modpara.def` SHA-256 `ff23a26a37a173d664216e4b21ff1b57ceb3a0ccfe1288ecbae28d958b086782`。測定バイナリ SHA-256 は Rust CPU `678bb461881be5f8ca6c4067fa67bab02a6d9c2151d10b32248732c57799e3ac`、Rust CUDA `015173766e2f71defc945aa26de2c9e1f6d8cc56b1cdd0d8427f9096ff167936`、C `b3b19c0cd4cb8cb591e033fddff8960bbb207ad6b77c2159d705100f7a14c6c8`。バイナリのハッシュはビルド環境に依存する。

<a id="cpu-scaling-l128-20261103"></a>

## CPU 並列性能の再測定と改善（2026-11-03、#586）

この節は #586 の履歴。続く [#629 の新しい C/Rust 交互測定](#cpu-scaling-l128-issue629)では、8・16 スレッドの最適化・PhysCal 全 4 条件で C/Rust ≥ 1.1 を満たした。

Hubbard L=128 の共通入力を使い、Opt は 20 SR ステップ、PhysCal は固定パラメータ 1 窓（Lanczos なし）を測定した。各条件はウォームアップ 1 回＋本計測 3 回。以下はプロセス起動・終了を含む wall time の中央値。C は `mpirun -np 1` を含むが、今回の表では C・Rust とも Docker 起動を除外した。過去の表とは計時範囲が異なる。

明示的な `MVMC_RS_MEASURE_PF_BACKEND=c-order` 経路で、独立した sample/QP 面の Pfaffian と行列の準備を並列化した。既定の `calc-m-all` は以前から QP 並列化されており、以下の改善率を Rust の全経路に適用することはできない。

### L=128 最適化：明示的 c-order 経路

| CPU スレッド数 | C | Rust 改善前 | Rust 改善後 |
|---:|---:|---:|---:|
| 1 | 93.232 秒 | 78.911 秒 | 79.786 秒 |
| 4 | 29.637 秒 | 57.129 秒 | 29.226 秒 |
| 8 | 19.491 秒 | 48.049 秒 | 21.645 秒 |
| 16 | 21.424 秒 | 49.168 秒 | 22.667 秒 |

### L=128 PhysCal：明示的 c-order 経路

| CPU スレッド数 | C | Rust 改善前 | Rust 改善後 |
|---:|---:|---:|---:|
| 1 | 5.833 秒 | 4.275 秒 | 4.446 秒 |
| 4 | 1.909 秒 | 3.544 秒 | 2.930 秒 |
| 8 | 1.265 秒 | 3.690 秒 | 2.281 秒 |
| 16 | 1.278 秒 | 2.799 秒 | 1.792 秒 |

8 スレッドでは最適化が約 2.22 倍、PhysCal が約 1.62 倍高速化した。一方、1 スレッドの中央値は最適化で約 1.1%、PhysCal で約 4.0%悪化した。周波数固定・ホスト占有はしておらず、この差を特定の命令の因果効果とは断定しない。C は複数の条件で依然速く、特に PhysCal の差が残る。16 スレッドが必ず 8 スレッドより速いわけでもない。

C 列は途中段階の C/Rust 交互計測に含まれる対照結果を再利用した。最終 Rust と C を同時期に再度ペア計測した表ではない。Julia の新規計測はしていないため、上の旧表の Julia 値を今回の結果として再掲していない。

### 既定 calc-m-all 経路の別測定

| CPU スレッド数 | Rust 最適化・変更前 | Rust 最適化・途中段階 | Rust PhysCal・変更前 | Rust PhysCal・途中段階 |
|---:|---:|---:|---:|---:|
| 1 | 77.615 秒 | 77.885 秒 | 4.221 秒 | 4.222 秒 |
| 4 | 28.410 秒 | 29.240 秒 | 2.936 秒 | 2.889 秒 |
| 8 | 19.610 秒 | 19.772 秒 | 2.185 秒 | 2.229 秒 |
| 16 | 22.949 秒 | 22.632 秒 | 1.347 秒 | 1.372 秒 |

この別表の途中段階は `8b861f21`。最終ソースの既定経路を再計測した表ではない。過去の最適化記録では継承されたバックエンド環境変数が記録されておらず、過去の約 48 秒という結果だけから既定経路の遅さを断定できない。過去の PhysCal コマンドは明示的に `c-order` を指定していた。

### 原因・検証・再現

変更前の診断では、8 スレッドのバッチ Pfaffian 部分が約 32.4 秒を占めた。並列化後には行列準備などの直列部分が残り、その準備も並列化した。PhysCal では Green 関数評価が引き続き主要部分に含まれる。ただし、診断用の計測には追加の観測コストがあり、上の性能表には使用していない。CPU 使用率は有用な演算量と同義ではなく、スピン待ちも含みうる。

Xeon E5-2699 v3（18 物理コア・36 論理 CPU）、Linux x86_64。各条件は先頭 N 個の物理コア CPU 0..N−1 に固定し、SMT の兄弟コアは使わない。BLAS は 1 スレッド、C OpenMP と Rust の内部並列数を各 N に設定した。

Rust 変更前 `cf17b0be51e991209875e54b18f86fccb9d078c4`、最終実装 `4ce6a23c378e86544ab76218ec21fa906d1bdc62`、C `d73d06bd529d3b2573f38eb5817c4a5f52971006`。固定パラメータ SHA-256 は旧 PhysCal 表と同じ `9130219b4af78438bee2f30171833e7a8f86a01ff11e23276af439652230fd90`。

全体テスト 1,643 件、CUDA 関連の正当性テスト 6 件が成功。Rust の変更前後・1/4/8/16 スレッド・繰り返しで SFMT 状態、消費語数、採否判断、保存配置が一致し、記録した数値の最大差も 0 だった。既存の独立 C 参照テストは維持した。新しい全状態比較は Rust 同士の比較であり、L=128 の C 全プロセス RNG 状態を新規取得したという意味ではない。

[詳細・再現コマンド・入力・全計測値と生データ](https://github.com/AtelierArith/mvmc-rs/tree/main/benchmark/cpu_scaling_l128)、[改善 PR #625](https://github.com/AtelierArith/mvmc-rs/pull/625)。GPU PhysCal の問題は [#587](https://github.com/AtelierArith/mvmc-rs/issues/587) で別途対応中。

再現時に新しい Docker named volume を使う場合は、レポートの `cargo build` の前に所有者を設定する。`bench_target` と `bench_image` はレポートの再現コマンドで定義した値を使う。Dev Container イメージの実行ユーザーは `vscode` で、新規ボリュームは初期状態では root 所有になる。この初期化は新規ボリュームで書き込み可能になることまで確認した。

```bash
docker run --rm --user root -v "$bench_target:/target" "$bench_image" \
  chown vscode:vscode /target
```

<a id="cpu-scaling-l128-issue629"></a>

## CPU：C より 1.1 倍以上高速化（2026-11-03、#629）

上の #586 に続く改善。Hubbard L=128 の **20 SR ステップ最適化**と、**固定パラメータ PhysCal・1 窓・Lanczos なし**を対象に、C と Rust を新たに交互計測した。各条件はウォームアップ 1 回＋本計測 3 回の中央値。Julia は今回計測していない。

**最適化**

| CPU スレッド数 | C | Rust | C/Rust |
|---:|---:|---:|---:|
| 8 | 19.565 秒 | 17.660 秒 | 1.108 倍 |
| 16 | 21.817 秒 | 16.417 秒 | 1.329 倍 |

**PhysCal（Lanczos なし）**

| CPU スレッド数 | C | Rust | C/Rust |
|---:|---:|---:|---:|
| 8 | 1.261 秒 | 1.026 秒 | 1.229 倍 |
| 16 | 1.291 秒 | 0.961 秒 | 1.343 倍 |

4 条件すべてで **C/Rust ≥ 1.1** を満たした。C 列は今回の Rust と同じコホートで得た対照値で、#586 の過去値を再利用していない。比は速度比であり、「実行時間を 10% 削減」とは異なる。8 スレッド最適化の余裕は小さい。周波数固定・ホスト占有はしておらず、3 回の中央値から他の環境や全バックエンドでの性能を保証するものではない。

### 何を変えたか・計測条件

ワーカーの維持、Green 演算の負荷分散、Pfaffian 作業バッファの再利用・既存バッファ内での因子分解、独立 QP 面の逆行列の並列書き込みにより、並列処理の管理・割り当て・コピーを削減した。通常の単一プロセス reducer だけがスレッド安全な参照を提供し、MPI 等の reducer の呼び出し契約は維持する。乱数、各行列の演算順序、符号、ソルバー、数値比較の許容誤差は変更していない。

半充填 Hubbard 鎖 L=128、実数通常軌道、seed 79、8 QP 面、320 サンプル、`NVMCWarmUp=1`、`NVMCInterval=1`。C と Rust で定義と固定パラメータを共通化した。固定パラメータ SHA-256 は `9130219b4af78438bee2f30171833e7a8f86a01ff11e23276af439652230fd90`。

Linux x86_64、Xeon E5-2699 v3、Rust 1.99.0、GCC 13.3.0、MPICH 4.2.0、OpenBLAS 0.3.26。CPU 0..N−1 の物理コアに固定し、SMT の兄弟は使わない。BLAS は 1 スレッド。C OpenMP と Rust 内部並列は N。C・Rust とも同一の永続コンテナ内のプロセス wall time を測り、Docker 起動・exec 起動時間は表から除外した。C は `mpirun -np 1` を含む。

今回も明示的な `MVMC_RS_MEASURE_PF_BACKEND=c-order`、SR `c-order` 経路を対象とした。既定の `calc-m-all` は変更していない。この表は既定経路を含む全経路の性能測定ではない。8 QP 面・8/16 スレッドでは CPU C-order の自動バッチ幅が 2 となり、計測時にバッチ幅を上書きしていない。GPU 等の既定値は維持している。

測定した Rust 実装は `f26458230647f9cf3242a22030ada75f3ba76676`。レポート追加後の PR #633 と実装コードに差はない。C は mVMC 1.3.0 `d73d06bd529d3b2573f38eb5817c4a5f52971006` の変更していない実行ファイル。**1・4 スレッド、Julia、GPU、Lanczos はこの追加測定の対象ではない**。

### 正当性・再現

変更前のハッシュ検証済み Rust 参照に対し、Opt・PhysCal それぞれ 1/4/8/16 スレッドと 16 スレッドの再実行を比較した。SFMT 全状態・消費語数・提案と採否・保存配置は完全一致。約 73 万個ずつの数値項目も既存の絶対・相対 `1e-11` 境界を満たし、観測された最大差は 0。これは浮動小数点の bitwise 比較ではなく、C 全プロセスの RNG 状態を新規に取得した比較でもない。

今回の C/Rust 全反復（ウォームアップ含む）の出力 56 ファイル対でも、エネルギー・モーメント・パラメータ・Green 関数を同じ境界で照合した。Green の整数インデックスは完全一致。最大絶対差は大きいスケールの最適化モーメントで約 `6.87e-9`、全項目での誤差／許容境界の最大比は 0.188。既存の Opt 出力名の差は対応する出力種類を明示的に対応付けた。タイマーと SR 診断値はこの比較に含めない。

ローカル全体テスト 1,645 件、Clippy・整形・ドキュメント検査、CUDA 全ターゲットのコンパイル確認に成功。Linux/macOS の通常・MPI/SIMD を含む CI の最終状態は [PR #633](https://github.com/AtelierArith/mvmc-rs/pull/633) を参照。

[再現コマンド・全反復・ソースと環境・生データ・検証ログ](https://github.com/AtelierArith/mvmc-rs/blob/c7c003db/benchmark/cpu_scaling_l128/results/20261103-issue629/report.md)、[Issue #629](https://github.com/AtelierArith/mvmc-rs/issues/629)。以下は上記レポートの環境準備と C ビルド後に使う計測コマンド。`bench_image`、`bench_c` はレポートに従って設定する。別のビルドやベンチマークとは同時実行しない。

```bash
git clone https://github.com/AtelierArith/mvmc-rs /tmp/mvmc-629-wiki-repro
cd /tmp/mvmc-629-wiki-repro
git checkout --detach c7c003db
git submodule update --init extern/Julia-mVMC
bench_target=/tmp/mvmc-629-wiki-target
CARGO_TARGET_DIR="$bench_target" cargo build --locked --release \
  -p mvmc-cli -p mvmc-core --bin mvmc --example cpu_scaling_contract_586
# bench_image=手元でビルドした開発コンテナイメージ
# bench_c=レポートの build-c-reference.sh で構築した C のディレクトリ
uv run --no-project python benchmark/cpu_scaling_l128/measure.py \
  --repo "$PWD" --image "$bench_image" --target-volume mvmc-629-unused-target \
  --rust-binary "$bench_target/release/mvmc" --c-dir "$bench_c" \
  --opt-input benchmark/cpu_scaling_l128/inputs/opt \
  --phys-input benchmark/cpu_scaling_l128/inputs/phys \
  --threads 8 16 --reps 3 --container-name mvmc-629-wiki-repro \
  --output /tmp/mvmc-629-wiki-results
uv run --no-project python benchmark/cpu_scaling_l128/summarize.py /tmp/mvmc-629-wiki-results
uv run --no-project python benchmark/cpu_scaling_l128/verify_target.py /tmp/mvmc-629-wiki-results
```

`verify_target.py` は全群の反復数、出力照合、4 条件の C/Rust ≥ 1.1 を検査する。性能条件は実行環境によって未達になることがある。保存済みの `paired.tar.gz` を展開して同じ検査を再現する方法、乱数・全状態比較の実行手順もレポートに記載した。
