# Guide: Vulkan build of llama.cpp + running it under llama-swap

Two guides in one file:

- Part A: build the Vulkan backend (instead of ROCm/HIP)
- Part B: deploy it and run it next to the current HIP build under llama-swap,
  with startup scripts for both options (HIP direct, Vulkan direct, llama-swap)

Machine: Ryzen AI Max+ 395, Radeon 8060S (gfx1151), 121 GiB unified, Mesa RADV 26.2.4
(Vulkan 1.4.354, device 0; llvmpipe is device 1).

Paths:

- worktree (fork master + 4 perf commits): /home/tolstikov/orca/workspaces/llama.cpp/logperch
- HIP build dir:    <worktree>/build-hip        (deployed to /opt/llama.cpp/hip/bin)
- Vulkan build dir: <worktree>/build-vulkan     (deployed to /opt/llama.cpp/vulkan/bin)
- llama-swap:       /opt/llama-swap/llama-swap v286, config ~/.config/llama-swap/config.yaml,
                    management API :8080, model port :5807
- scripts:          ~/.config/llama-swap/scripts/

---

## Part A: build the Vulkan version

### A.1 Prerequisites

Already present on this machine (verify only):

```sh
# Vulkan loader + headers (runtime side)
ls /usr/lib/x86_64-linux-gnu/libvulkan.so.1     # loader
vulkaninfo --summary | grep -A4 GPU0            # expect: AMD Radeon 8060S (RADV STRIX_HALO)

# build side
cmake --version | awk '{print $3}'              # >= 3.22 (shaderc requirement)
python3 --version
cmake --version; pkg-config --modversion vulkan 2>/dev/null || echo "vulkan.pc missing (headers ok without it)"
```

Notes:

- The backend builds Shaderc from source at configure time; no GPU_TARGETS,
  no ROCm, no rocm-local toolchain needed.
- Shaders are compiled into libggml-vulkan.so at build time; no runtime glslc.
- ccache is picked up automatically if on PATH.

### A.2 Configure

From the worktree (preferred: it carries f3968abcc "common: auto-detect the MTP
speculative type", which survives on any backend; the other 3 perf commits are
CUDA-only and inert here):

```sh
cd /home/tolstikov/orca/workspaces/llama.cpp/logperch

cmake -B build-vulkan \
  -DCMAKE_BUILD_TYPE=Release \
  -DGGML_VULKAN=ON -DGGML_HIP=OFF \
  -DGGML_NATIVE=ON \
  -DBUILD_SHARED_LIBS=ON \
  -DGGML_CPU_REPACK=ON -DGGML_LLAMAFILE=ON \
  -DCMAKE_C_COMPILER=/usr/bin/gcc -DCMAKE_CXX_COMPILER=/usr/bin/g++ \
  -DCMAKE_GENERATOR="Unix Makefiles"
```

Difference vs the HIP configure: no GPU_TARGETS, no CMAKE_HIP_*, no
CMAKE_PREFIX_PATH/rocm-local hints. Everything else matches build-hip.

Expected: exit 0, shaderc + glslang + SPIRV-Tools built, "Vulkan" backend listed
in the backend summary.

### A.3 Build

```sh
cmake --build build-vulkan -j 32
```

Expected: build-vulkan/bin gets llama-server, llama-cli, llama-bench and the
libggml*/libllama* .so files, same flat layout as build-hip/bin.

### A.4 Sanity check (before deploying)

```sh
cd /home/tolstikov/orca/workspaces/llama.cpp/logperch

# links against the system Vulkan loader, not ROCm
ldd build-vulkan/bin/llama-server | grep -e vulkan -e ggml

# quick GPU check with any small model (or skip to B and use the real one)
./build-vulkan/bin/llama-cli -m /mnt/data/gguf/<small-model>.gguf -ngl 99 -p "hi" -n 8
```

Startup log must show the Vulkan device, e.g. a line mentioning
`Vulkan0` / `AMD Radeon 8060S`. If it falls back to CPU, check that device 0 is
RADV and not llvmpipe (see A.1) and set GGML_VULKAN_DEVICE=0.

Optional first-run validation (slow, one time): reconfigure with
-DGGML_VULKAN_CHECK_RESULTS=ON and run llama-bench -m <model> -ngl 99; it
compares shader results against CPU.

---

## Part B: deploy and run under llama-swap

### B.1 Deploy

```sh
mkdir -p /opt/llama.cpp/vulkan
rsync -a /home/tolstikov/orca/workspaces/llama.cpp/logperch/build-vulkan/bin/ \
         /opt/llama.cpp/vulkan/bin/
```

-a preserves the .so symlink chains. /opt/llama.cpp/hip/bin stays untouched, so
the HIP deployment and its rollback are independent.

### B.2 Add the Vulkan model entry to llama-swap

Edit ~/.config/llama-swap/config.yaml and add a second entry next to the existing
qwen4-uncens-q4 (llama-swap watches the file, no restart needed for config edits;
a running model only needs /restart/<key> after a cmd path change):

```yaml
  qwen4-uncens-q4-vulkan:
    # no ROCm env needed; pin the RADV device (llvmpipe is device 1)
    env:
      - GGML_VULKAN_DEVICE=0
    cmd: |
      /opt/llama.cpp/vulkan/bin/llama-server
        --model /mnt/data/gguf/Qwen4-35B-A3B-Uncensored-AD-Q4_K_M-00001-of-00002.gguf
        -ngl 99
        -c 524288
        -ub 4096
        -t 6
        -fa on
        --jinja
        --cache-reuse 256
        -ctk q8_0 -ctv q8_0
        --host 0.0.0.0
        --port ${PORT}
        --metrics
        --alias local-model
    ttl: 600
```

Both entries can be loaded at the same time (each gets its own port). Memory note:
two 35B models + 512k q8_0 KV is roughly 2x (36 GiB + ~6 GiB) on 121 GiB unified -
fine for A/B, ttl 600 unloads idle ones.

### B.3 Startup scripts

Directory: ~/.config/llama-swap/scripts/ (chmod +x all three).

#### start-llama-swap.sh - (re)start llama-swap itself

llama-swap is currently run manually from a terminal (no systemd unit). This
script reproduces that and is safe to re-run:

```sh
#!/usr/bin/env bash
set -euo pipefail

CONFIG="${1:-$HOME/.config/llama-swap/config.yaml}"
LOG="${LLAMA_SWAP_LOG:-$HOME/.config/llama-swap/llama-swap.log}"

if pid=$(pgrep -x llama-swap | head -1); then
    echo "llama-swap already running (pid $pid), config reloaded via -watch-config"
    exit 0
fi

nohup /opt/llama-swap/llama-swap -config "$CONFIG" -watch-config >>"$LOG" 2>&1 &
echo "llama-swap started (pid $!), log: $LOG"
```

#### run-server-hip.sh - current HIP build, direct (bypasses llama-swap)

```sh
#!/usr/bin/env bash
set -euo pipefail

PORT="${1:-5807}"

exec env \
  LD_LIBRARY_PATH=/home/tolstikov/rocm-local/usr/lib/x86_64-linux-gnu \
  /opt/llama.cpp/hip/bin/llama-server \
    --model /mnt/data/gguf/Qwen4-35B-A3B-Uncensored-AD-Q4_K_M-00001-of-00002.gguf \
    -ngl 99 \
    -c 524288 \
    -ub 4096 \
    -t 6 \
    --jinja \
    -fa on \
    --cache-reuse 256 \
    -ctk q8_0 -ctv q8_0 \
    --host 0.0.0.0 \
    --port "$PORT" \
    --metrics \
    --alias local-model
```

#### run-server-vulkan.sh - new Vulkan build, direct (bypasses llama-swap)

```sh
#!/usr/bin/env bash
set -euo pipefail

PORT="${1:-5808}"

exec env \
  GGML_VULKAN_DEVICE=0 \
  /opt/llama.cpp/vulkan/bin/llama-server \
    --model /mnt/data/gguf/Qwen4-35B-A3B-Uncensored-AD-Q4_K_M-00001-of-00002.gguf \
    -ngl 99 \
    -c 524288 \
    -ub 4096 \
    -t 6 \
    --jinja \
    -fa on \
    --cache-reuse 256 \
    -ctk q8_0 -ctv q8_0 \
    --host 0.0.0.0 \
    --port "$PORT" \
    --metrics \
    --alias local-model
```

The only differences from the HIP script: no LD_LIBRARY_PATH (Vulkan loader is a
system lib), GGML_VULKAN_DEVICE=0 pin, different bin dir and default port.

### B.4 Running the two options

Option 1 - direct A/B (simplest, no llama-swap involved):

```sh
~/.config/llama-swap/scripts/run-server-hip.sh 5807 &     # current
~/.config/llama-swap/scripts/run-server-vulkan.sh 5808 &   # new

watch -n5 'curl -s http://127.0.0.1:5807/health; curl -s http://127.0.0.1:5808/health'
```

Option 2 - through llama-swap (production path):

```sh
~/.config/llama-swap/scripts/start-llama-swap.sh

# trigger loads on demand (llama-swap spawns them on first request):
curl -s http://127.0.0.1:8080/models | jq '.models[].name'   # list keys/ports
# then just send a request to each model's port; or restart a running one:
curl -X POST http://127.0.0.1:8080/restart/qwen4-uncens-q4-vulkan
```

Fallback if the API misbehaves: `pkill -f llama-server`, then any request to the
port makes llama-swap respawn it.

### B.5 Verify

```sh
# both ready
curl -s http://127.0.0.1:5807/health
curl -s http://127.0.0.1:5808/health

# backend actually used + template tool support
curl -s http://127.0.0.1:5808/props | jq '{build: .build_info, tool_use: .chat_template_tool_use}'
curl -s http://127.0.0.1:5808/props | jq -r '.build_info.build'   # expect vulkan in backend list
```

Check items:

- Startup log (llama-swap log or llama-dash :8080): Vulkan device line for the
  Vulkan entry; `auto-detected speculative type 'mtp'` for the worktree build.
- Perf: fixed completion request against both ports, or:

```sh
/opt/llama.cpp/hip/bin/llama-bench \
  -m /mnt/data/gguf/Qwen4-35B-A3B-Uncensored-AD-Q4_K_M-00001-of-00002.gguf -ngl 99 -fa 1
/opt/llama.cpp/vulkan/bin/llama-bench \
  -m /mnt/data/gguf/Qwen4-35B-A3B-Uncensored-AD-Q4_K_M-00001-of-00002.gguf -ngl 99 -fa 1
```

### B.6 Rollback / switching back

- Vulkan entry only: delete or comment the qwen4-uncens-q4-vulkan block; the HIP
  entry is untouched. Config reload is automatic (-watch-config).
- Deployed tree: /opt/llama.cpp/vulkan is additive; nothing overwrites /opt/llama.cpp/hip.
- Direct scripts: they never touch llama-swap state.

---

## Known differences HIP vs Vulkan (for interpreting results)

1. Perf commits c9874708d (decode graph capture), b7fc9aa4b (HC down fusion),
   e8669b4c3 (MTP draft rows on device) are CUDA-backend code - inactive on
   Vulkan. Only f3968abcc (MTP auto-detect, common/) carries over.
2. q8_0 KV cache on AMD Vulkan goes through the dequant-to-f16 scratch path
   (direct quantized-KV shaders are Intel Xe2 only). Works, with dequant traffic
   as the cost; scratch is per-batch, so 512k ctx memory is unchanged.
3. QSA sparse attention with quant KV breaks even around 16x on RDNA3/4 (code
   comment); top_k 2048 over 512k is 256x, still fine.
4. Op coverage: SSM_CONV/SCAN, GATED_DELTA_NET, DSV4_HC_*, LIGHTNING_INDEXER,
   TOP_K(_MASK), GET/SET_ROWS, FLASH_ATTN_EXT, MUL_MAT(_ID), ARGSORT all exist in
   the Vulkan dispatch - no CPU fallback ops expected.