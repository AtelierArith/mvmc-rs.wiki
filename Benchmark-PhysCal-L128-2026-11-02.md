# CPU・RTX 3060 共通入力 PhysCal ベンチマーク（2026-11-02）

## 対象と条件

半充填 Hubbard 鎖 L=128、通常実数軌道、固定パラメータ PhysCal（`NVMCCalMode=1`、`NLanczosMode=0`）の公開実行経路を測定。定義ファイルと固定パラメータファイルは全実行で共通。`NVMCSample=320`、`NDataQtySmp=1`、`NVMCWarmUp=1`、`NVMCInterval=1`、seed 79、8 QP 面、BLAS 1 スレッド。ウォームアップ 1 回、計測 3 回を逐次実行し、表は中央値。固定ファイルの SHA-256 は `9130219b4af78438bee2f30171833e7a8f86a01ff11e23276af439652230fd90`（[保存ファイル](PhysCal-L128-fixed-parameters-20261102)）。このファイルは Rust の同入力 Opt を 2 ステップ・出力窓 2 で実行して作成した。

Linux x86_64、Xeon E5-2699 v3、NVIDIA GeForce RTX 3060 12 GiB（物理 GPU 1）、NVIDIA driver 580.178.04、Rust 1.99.0、Julia 1.13.1、Julia BLAS `libopenblas64_`、CPU の C は mVMC 1.3.0。Rust main `5f5a490e3f4a4b77149b147f684ed2bbae252d77`、Julia `22bc829d3607e4aff860d5b0d1244932fac585fe`、C `d73d06bd529d3b2573f38eb5817c4a5f52971006`。

| CPU スレッド | C | Julia | Rust |
|---:|---:|---:|---:|
| 1 | 6.219 秒 | 4.278 秒 | 4.679 秒 |
| 4 | 2.352 秒 | 4.711 秒 | 3.999 秒 |
| 8 | 1.639 秒 | 3.714 秒 | 3.273 秒 |
| 16 | 1.649 秒 | 3.835 秒 | 2.966 秒 |

| RTX 3060 実装 | 中央値 | 対象と計時範囲 |
|---|---:|---|
| C | — | 使用した C 実行ファイルは CPU 版 |
| Julia GPU | 0.731 秒 | JIT 後の同期済み公開 API 呼び出し |
| Rust GPU | 5.809 秒 | CLI プロセス起動・CUDA 初期化から終了まで。内部 `All` 中央値は 2.547 秒 |

**計時の範囲**：C は Docker 起動・`mpirun`・PhysCal・終了を含む wall time、Rust CPU/GPU は CLI 起動から終了までの wall time、Julia CPU/GPU は同一プロセス内の公開 API 呼び出しで初回 JIT と事前 `GC.gc()` を除外。Julia GPU は呼び出し前後に CUDA 同期を行う。GPU API は配列を返し、CPU はファイルを出力する。タイミング範囲も異なるため、表の比を同一処理の厳密な加速率とは扱わない。

**サンプリング**：C・Julia CPU・Rust CPU/GPU は SFMT による単一連鎖から 320 サンプルを保持し、設定から導かれる提案回数は `(1+320)×128=41,088`。Julia GPU は XORWOW の 320 独立 walker、それぞれウォームアップ 128 回と間隔 128 回で `320×(128+128)=81,920` 提案。これは設定に基づく回数であり、有効な移動数・受理数や有効サンプル数ではない。乱数・経路・提案回数が異なるため、Julia GPU と CPU の軌跡は一致しない。

**出力確認**：各スレッドの CPU 各実装と Rust GPU の本計測 1 回目について、Rust CPU 1 スレッドを基準にエネルギー、分散、1 体・2 体 Green の 4 ファイル、各 11,544 数値の形状と有限性を確認。最大絶対差は C `3.64e-12`、Julia CPU `4.24e-14`、Rust GPU `3.64e-12`。全出力・全反復の厳密検証ではない。Julia GPU のエネルギーは `116.29136644085115`、CPU 1 スレッドの Rust は `116.54573126779692`（差約 `0.25436`）。GPU 側の Green 値の有限性は確認したが、異なるサンプリング経路のため CPU との軌跡・数値の一致は検証していない。この差の最初の分岐を特定した比較でもない。

**スレッド観測**：16 スレッド指定時に、C は約 1491%、Rust は約 813% の CPU 使用率を `ps` で観測。Julia の 4 スレッド指定では約 127% を観測した。いずれも一時点の値で、全区間の平均ではない。

## 再現コマンド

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

## 本計測の生値と識別子

各セルはウォームアップ後の 3 回を秒で列挙する。

| 実装 | スレッド | 3 回の測定時間（秒） |
|---|---:|---|
| C CPU | 1 | 6.195456, 6.264043, 6.219267 |
| Julia CPU | 1 | 4.277520, 4.288420, 4.267324 |
| Rust CPU | 1 | 4.678763, 4.734885, 4.554323 |
| C CPU | 4 | 2.351837, 2.390945, 2.320901 |
| Julia CPU | 4 | 4.669992, 4.711344, 4.775352 |
| Rust CPU | 4 | 3.999055, 4.091640, 3.985245 |
| C CPU | 8 | 1.639015, 1.694496, 1.630202 |
| Julia CPU | 8 | 3.714463, 3.728875, 3.709122 |
| Rust CPU | 8 | 3.272624, 3.322435, 3.144327 |
| C CPU | 16 | 1.648810, 1.718434, 1.622732 |
| Julia CPU | 16 | 3.775740, 3.834693, 3.890001 |
| Rust CPU | 16 | 2.965612, 2.852701, 3.016029 |
| Julia GPU | ホスト 1 | 0.731257, 0.728749, 0.733099 |
| Rust GPU | ホスト 1 | 5.772491, 5.808846, 5.978731 |

`namelist.def` SHA-256 `8c12fb80972128ac0921a15f957a7bc00b38ac9cc6cf0d3e0e0dd6d9efdbab00`、`modpara.def` SHA-256 `ff23a26a37a173d664216e4b21ff1b57ceb3a0ccfe1288ecbae28d958b086782`。測定バイナリ SHA-256 は Rust CPU `678bb461881be5f8ca6c4067fa67bab02a6d9c2151d10b32248732c57799e3ac`、Rust CUDA `015173766e2f71defc945aa26de2c9e1f6d8cc56b1cdd0d8427f9096ff167936`、C `b3b19c0cd4cb8cb591e033fddff8960bbb207ad6b77c2159d705100f7a14c6c8`。バイナリのハッシュはビルド環境に依存する。
