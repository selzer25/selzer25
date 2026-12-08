<p align="center">
  <img src="assets/sm121.svg" width="100%" alt="A full sm_120 die, 170 SMs, whose cores spell MAX in white and SELZER in green, beside one DGX Spark sm_121a SM with CUDA cores and tensor cores firing. sm_121a = Selzer, Max, Alexander">
</p>

<p align="center">
  <a href="https://maxselzer.com"><b>maxselzer.com</b></a> ·
  <a href="https://github.com/PcificLtd"><b>@PcificLtd</b></a> ·
  <a href="https://github.com/PcificLtd/perence"><b>perence</b></a>
</p>

```text
$ selzer-smi
+-----------------------------------------------------------------------------+
| SELZER-SMI 121.0a        Driver: caffeine            Arch: sm_121a          |
|-------------------------------+----------------------+----------------------|
| GPU  Name        Persistence  | Bus-Id               | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage    |         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  GB10 SPARK-0      On     | RoCE v2 200G x2      |    0 bugs (allegedly)|
| MAX  HOT   P0    yelling      |   121GiB unified     |    100%   PREFILL    |
|-------------------------------+----------------------+----------------------|
|   1  GB10 SPARK-1      On     | RoCE v2 200G x2      |    0 bugs (allegedly)|
| MAX  HOT   P0    yelling      |   121GiB unified     |    100%   DECODE     |
+-------------------------------+----------------------+----------------------+
| Processes:                                                                  |
|  GPU   PID   Type   Process name                                            |
|    0   0001  C      perence --role prefill   Qwen4-35B-A3B  NVFP4           |
|    1   0002  C      perence --role decode    DFlash2 draft + verify         |
|    *   0003  G      claude, codex            (being yelled at)              |
+-----------------------------------------------------------------------------+
```

## perence

Native Rust + CUDA inference engine for `Qwen4-35B-A3B` across two DGX Sparks. One Spark prefills the prompt, the other decodes, and the KV cache streams between them layer by layer over RDMA, so decode starts before prefill has finished.

<p align="center">
  <img src="assets/perence-1p1d.svg" width="100%" alt="Perence 1P1D: Spark 0 prefills, KV and SSM pages stream over two RoCE links, Spark 1 decodes with DFlash2">
</p>

```text
$ cargo test --workspace
   Compiling qwen4-core, qwen4-weights, qwen4-kernels, qwen4-cache,
             qwen4-rdma, qwen4-model, qwen4-server
     Running fused_rmsnorm_hc_mix ........................... ok
     Running fused_swiglu_nvfp4_gemv ........................ ok
     Running fused_linear_attn_step ......................... ok
     Running fused_partial_rope_kv_scatter .................. ok
     Running qsa_sparse_attention ........................... ok

test result: ok. 141 passed; 0 failed; 1 ignored
```

**stack** `Rust` `CUDA` `PTX` `cuBLASLt` `libibverbs` `NVFP4` `FP8` `BF16` `TypeScript`
