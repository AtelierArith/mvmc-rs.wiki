# ベンチマーク（2026-11-01、計測中）

対象の Rust main は `5f5a490e3f4a4b77149b147f684ed2bbae252d77`、Julia-mVMC は `22bc829d3607e4aff860d5b0d1244932fac585fe`、C は mVMC 1.3.0 `d73d06bd529d3b2573f38eb5817c4a5f52971006`。ホストは Linux x86_64、Xeon E5-2699 v3、Rust 1.99.0、Julia 1.13.1。計測の詳細と CPU 結果は完了後に追記する。

## CPU：Lanczos PhysCal

6 サイト Hubbard 鎖の固定パラメータ PhysCal を対象とする。従来の `phys_lanczos`（Lanczos モード 1）と、スピン保存 `InterAll` を追加したモード 1・2 を計測する。各試行は `NVMCSample=20000`、`NDataQtySmp=20`、乱数 seed 1。実装ごとに計算スレッドを 1・4・8・16 とし、BLAS は 1 スレッドに固定する。ウォームアップ 1 回、計測 3 回。Rust／C は交互に計測し、Julia は同じ入力を別途実行する。各言語のタイマーの範囲は結果とともに示す。

| 対象 | スレッド | C 中央値 | Julia 中央値 | Rust 中央値 |
|---|---:|---:|---:|---:|
| 従来 Lanczos 1 | 1 | 37.432 秒 | 454.257 秒 | 33.685 秒 |
| InterAll Lanczos 1 | 1 | 55.444 秒 | 746.082 秒 | 60.255 秒 |
| InterAll Lanczos 2 | 1 | 79.207 秒 | 1117.092 秒 | 83.125 秒 |
| 従来 Lanczos 1 | 4 | 59.024 秒 | 431.957 秒 | 35.046 秒 |
| InterAll Lanczos 1 | 4 | 76.488 秒 | 750.092 秒 | 64.460 秒 |
| InterAll Lanczos 2 | 4 | 110.051 秒 | 1076.365 秒 | 87.910 秒 |
| 従来 Lanczos 1 | 8 | 80.723 秒 | 450.145 秒 | 35.124 秒 |
| InterAll Lanczos 1 | 8 | 103.218 秒 | 744.511 秒 | 64.136 秒 |
| InterAll Lanczos 2 | 8 | 136.745 秒 | 1098.661 秒 | 88.165 秒 |
| 従来 Lanczos 1 | 16 | 121.756 秒 | 452.813 秒 | 35.159 秒 |
| InterAll Lanczos 1 | 16 | 149.027 秒 | 742.480 秒 | 63.990 秒 |
| InterAll Lanczos 2 | 16 | 217.174 秒 | 待機中 | 87.427 秒 |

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

## CPU ベンチマークの再現方法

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

### 途中のスレッド動作観測

4 スレッドを指定した `phys_lanczos` と `phys_interall_lanczos1` では、Rust プロセスに 5 本（呼び出し側とワーカー）の OS スレッドが存在したが、観測時のプロセス CPU 使用率はおよそ 100% だった。この小さな入力では設定だけでは 4 コアの並列実行を確認できていない。C の対応する実行は 5 本の OS スレッド、約 395～398% の CPU 使用率を観測した。これは実行中の `ps` の時点観測で、全時間帯の詳細なプロファイルではない。8・16 スレッドと Julia は計測待ち。

### CPU 出力の途中確認

1 スレッドの最初の実測について、20 出力単位分の `zvo_ls_*` を C と Rust で読み取り、ファイル数・行数・列数と有限性を確認した。最大絶対差は従来 Lanczos モード 1 が `1.18e-12`、`InterAll` モード 1・2 がそれぞれ `1.99e-13`。比較した出力値の桁・スケールに依存する観測値であり、全試行・全スレッドの検証を意味しない。

8 スレッド指定の従来入力のウォームアップでも、C は OS スレッド 9 本・CPU 使用率約 795%、Rust は OS スレッド 9 本・約 101% を観測した。観測時点に限った結果であり、全カーネルの実行状況を示すものではない。

## CPU・GPU 共通入力：Hubbard L=128 最適化

上記 GPU 計測と同じ定義ファイルを使い、半充填 Hubbard 鎖 L=128、seed 79、20 最適化ステップ、各ステップ 320 サンプルの CPU 計測を追加する。C・Julia・Rust を各 1・4・8・16 スレッド、ウォームアップ 1 回と計測 3 回で順次測定した。

| 実行先・実装 | スレッド | 暫定値 | 状況 |
|---|---:|---:|---|
| CPU C | 1 | 92.316 秒 | 3 回の中央値 |
| CPU Rust | 1 | 81.596 秒 | 3 回の中央値 |
| CPU Julia | 1 | 75.519 秒 | 3 回の中央値 |
| CPU Julia | 4 | 62.933 秒 | 3 回の中央値 |
| CPU Julia | 8 | 59.006 秒 | 3 回の中央値 |
| CPU Julia | 16 | 62.500 秒 | 3 回の中央値 |
| CPU C | 4 | 30.196 秒 | 3 回の中央値 |
| CPU Rust | 4 | 54.937 秒 | 3 回の中央値 |
| CPU C | 8 | 19.537 秒 | 3 回の中央値 |
| CPU Rust | 8 | 48.010 秒 | 3 回の中央値 |
| CPU C | 16 | 21.485 秒 | 3 回の中央値 |
| CPU Rust | 16 | 48.652 秒 | 3 回の中央値 |
| RTX 3060 C | — | — | この C 実行ファイルには GPU Opt 経路がない |
| RTX 3060 Julia | 1（ホスト） | 5.1455 秒 | ウォーム実行 5 回の中央値 |
| RTX 3060 Rust | 1（ホスト） | 4.8731 秒 | ウォーム実行 5 回の中央値 |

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

16 スレッド指定の従来 Lanczos 入力では、C プロセスの実行中に約 1,594% の CPU 使用率、Rust の実行中に約 100% を観測した。いずれも `ps` の一時点の観測であり、全区間の平均やすべてのカーネルの並列性を表すものではない。
